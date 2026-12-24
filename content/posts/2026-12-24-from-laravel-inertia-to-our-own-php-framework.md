---
title: "We rewrote Rebit Play from Laravel PHP to CrabPHP"
layout: post
description: How we rewrote Rebit Play's backend from Laravel PHP to CrabPHP, by way of Inertia and a JSON API, with production numbers, the bugs we hit, and when you should not do this.
tags:
    - laravel
    - php
    - crabphp
    - performance
---

On December 24, 2026, at 04:15 in the morning in Vietnam, we closed [Rebit Play](https://rebit.cc). Three minutes and seven seconds later it was open again, and Laravel PHP was no longer answering.

Rebit Play lets you play retro games in the browser and on your phone, alone or with friends. The backend keeps libraries, saves, rooms, replays, payments and an admin panel. It started as a normal Laravel PHP app with Inertia. Now it runs on [CrabPHP](https://github.com/crabphp/framework), a PHP framework I started in May.

The short version, for the same server on the same night:

| | Laravel, last hour | CrabPHP, first full hour |
| --- | ---: | ---: |
| Requests | 23,131 | 24,521 |
| Median | 102 ms | 18 ms |
| p95, without saves and replays | 526 ms | 60 ms |
| CPU in use | 29% | 15% |

This is the long version, including what went wrong. It is also not a "Laravel is bad" post. Laravel got us here.

## Part 1: One Laravel app for everything

The first commit is from October 3, 2025: Laravel 12, Inertia 2, React 19, Tailwind 4.

For a new product, I would choose it again. A controller returns a page and its props. There is no API to design, no token to store, no second repository. Login is a session. When we needed an admin, Filament gave us one with very little work. I made more than 800 commits in the first three months, and most of them were product, not plumbing.

By July 2026 the frontend inside that repository was 289 files and about 70,000 lines. Then I wanted Rebit as a real app on phones, and the nice part of Inertia became the problem.

An Inertia page does not exist without its server. The props come from the controller, the routes come from Laravel, the version check comes from Laravel. A phone app needs the opposite:

- it ships its own HTML and JavaScript and starts without a server
- it can be older than the backend by weeks
- it keeps working on a train, and sends the saves later
- it signs in with a token, not with a cookie of another domain

You can point a WebView at your website and call it an app. I did not want that.

## Part 2: The API, and a merge that lived for 100 minutes

So in July we split it. A new repository with one React client that builds for the web, the PWA and the phone apps. Laravel stays the backend and speaks JSON under `/api/v1`, described by an OpenAPI file that the client generates its types from.

The first try went badly. On July 21 at 20:19 we merged the big API branch into the live app. At 21:59 it was reverted: 772 files, 152,936 lines out again.

The branch changed the API *and* the database underneath at the same time. It carried 25 migrations, while the old app was still live on the same tables. Within an hour we were patching things like "preserve legacy credential storage", and then we stopped and took it all out.

At 23:38 the same night, a second version went in with one rule:

**The new API may not change the database.**

Zero migrations. The API was only another door to the same rooms. That one stayed, because the old app did not notice it. After that:

- **July 22:** bearer tokens instead of cookies
- **July 26:** the old URLs send people to the new client
- **August 1:** the Inertia app is deleted, 460 files and 105,069 lines

Remember that rule. It comes back in December.

## Part 3: What Laravel was still doing

After the split, Laravel had an odd job. No sessions for players, no Blade for the app, no Inertia. It read a token, ran a few queries, sometimes talked to object storage, and returned JSON.

It did that well enough. But look at what our traffic is:

- **Heartbeats.** Every open game says "still playing" again and again. This is our most called endpoint.
- **Saves.** A save state and its picture go to object storage. That is one or two seconds of waiting.
- **Replays.** The same, in chunks, while people play.
- **Small reads.** Library, settings, notifications.

With PHP-FPM, a request owns a worker from start to end. We had 20 workers. A worker that waits two seconds for storage does nothing for two seconds, but it is taken. Meanwhile, a heartbeat that needs a few small queries boots the framework, opens a new MySQL connection, and queues behind the uploads.

On the server, about 31% of MySQL's query time went to setting up connections. Not to queries. To saying hello.

### Why not just Octane?

This is the right question, and I want to be honest about it.

Octane removes the boot on every request, and it can keep connections open. If your only problem is boot time, **use Octane. Do not rewrite your app.** It would have been much cheaper than what we did.

It would not have changed the waiting. A normal Laravel request that waits for storage still holds its worker. And there was a second reason, which is not technical: I was building CrabPHP, and I wanted it to run a real product with real users, not another hello world benchmark. If the framework is wrong, I want to be the one who finds out.

When we looked at it before starting, the first conclusion was even "speed alone does not justify this yet". I decided to do it anyway. That is a founder's decision, not an engineering one, and you should know that before you copy it.

## Part 4: What CrabPHP does differently

It is plain PHP 8.4, without Swoole. Three things matter here.

**The app boots once.** The server process loads config and routes, then forks its workers. A request pays for its own work only.

**Every request runs in a fiber.** When it waits for MySQL or for HTTP, the worker continues with another request. So two HTTP workers on our four slow cores handle what 20 FPM workers did.

**Connections stay open.** Each worker has a small pool. New MySQL connections went from 2.7 per second to 0.17.

Because waiting is cheap, doing things at the same time is just normal code:

```php
$this->async->all([
    'save' => fn() => $this->media->write($path, $save, $type),
    'picture' => fn() => $this->media->write($picturePath, $picture, 'image/png'),
]);
```

The price is real too. Memory is not cleaned after each request, so a service that remembers the last user is a security bug. One blocking call stops everyone on that worker. Unzipping a game or drawing a picture has to go to a queue worker. PHP-FPM forgives all of this.

## Part 5: How do you prove that a rewrite is the same?

Rebit has more than 180 API and webhook routes, about 100 page templates and an admin panel of 124 Filament files. The clients in people's phones cannot be updated all at once. So the new backend had to give the same answers, not better ones.

The tool that made this possible is boring. It starts both backends on one copy of the database, asks both the same question, and compares status, headers and body:

```text
ask Laravel   GET /api/v1/library?sort=alphabetical   as player
ask Crab      GET /api/v1/library?sort=alphabetical   as player
different?    print the first place where they differ
```

As a guest, as a banned player, as an admin acting for someone else. With wrong input, empty input, too much input. For writes, it also compares what is left in the tables. In the end it was 2,308 answers and 40,297 values in the admin, with 0 different.

It also found bugs in Laravel, which means bugs of ours. Sorting a library from A to Z lost games after the first page: one test account got 128 of its 301 games.

### "0 different" was not true

Here is the part I would underline.

"0 different" looks like finished. Then I gave the code to another AI for a hostile review. It found **53 problems, 23 of them serious**. A comparison only checks what you thought of asking.

Some of them:

- a player who had paid in two shops could be shown as free
- an invalid request could still schedule an account for deletion
- a picture with the same file name as a save could overwrite that save (Laravel had this one too)

We fixed them and did it again. The rounds went 53, 50, 35, and then nothing serious. The worst one was found by the comparison, after we made it stricter: the CORS headers were missing. Every test was green, and after the switch **the app would not have loaded for anyone**.

## Part 6: Yes, AI wrote most of this

I [wrote before](/posts/i-dont-code-anymore-i-maanged-ai-chaos) that I manage AI more than I type. This is what that looks like when it is serious work.

The first message about this rewrite was on December 22 at 11:42 in the morning. The switch was on December 24 at 04:18. That is 40 hours and 144 commits. Claude wrote most of the code and Codex did most of the reviews. I made the decisions, and I said no a lot.

What made it work was not a clever prompt. It was that the old application could answer the question "is this right?" thousands of times, without me. If you do not have a judge like that, 40 hours of AI code is just 40 hours of code nobody has read.

The result is also not magically small. Our own code went from about 43,000 lines to about 44,000. What became smaller is everything around it: 153 production packages became 22, and `vendor` went from 336 MB to 63 MB.

Some of that work had to go into the framework first: a cache that serves the old value while it makes the new one, uploads bound to one file's checksum, a reload that works under Supervisor. And we needed an admin, so there is now [Deck](https://github.com/crabphp/deck): you describe screens in PHP, like Filament, and it draws them with a React app that is already built.

## Part 7: The switch

My first plan was the one everybody recommends: move the routes group by group, with both backends live for weeks.

The reviews killed it. Several of the worst bugs could *only* happen with two backends writing at once. A library made private in one was still public in the other's cache. A cleanup job in one could delete a game file that the other had just stored again. To make them agree, I would have had to change Laravel too, everywhere.

So it was one switch, all at once, with a way back:

1. nginx answers 503. The apps keep new saves on the device and send them later.
2. Stop Laravel's queue and scheduler.
3. Back up the database.
4. Start the new queue and scheduler, test behind the closed door.
5. Point nginx at the new backend.

Both use the same tables and the same bucket, so going back would take two minutes and lose nothing. This is the rule from July again: we only added tables, and changed none that Laravel was using.

It was closed from 21:15:14 to 21:18:21 UTC. More than 100 people were playing when it opened again, and no game was lost.

## Part 8: The numbers

One warning first. Before the switch I also gave MySQL 1 GB of memory instead of 128 MB. That is an embarrassing default to find on a live server, and it helps any framework. If I compared this week with last week, I would give CrabPHP credit for a MySQL setting.

So this table is one night, one server, with the MySQL change **already active on both sides**. Laravel's last hour against the new backend's first full hour, in milliseconds, measured by nginx:

| Endpoint | Laravel p50 | p95 | CrabPHP p50 | p95 |
| --- | ---: | ---: | ---: | ---: |
| Heartbeat | 80 | 613 | 21 | 62 |
| Who am I | 44 | 314 | 6 | 22 |
| Library | 86 | 489 | 8 | 28 |
| List of saves | 150 | 546 | 14 | 42 |
| One game | 114 | 446 | 12 | 37 |
| Upload a save | 2,342 | 3,722 | 1,130 | 2,044 |
| Upload a replay chunk | 1,638 | 2,699 | 1,524 | 2,294 |

And what it costs:

| | Laravel | CrabPHP |
| --- | ---: | ---: |
| CPU in use, the same two hours | 29% | 15% |
| New MySQL connections per second | 2.7 | 0.17 |
| Memory of the queue workers alone | about 720 MB | |
| Memory of the whole app, queue included | | 155 MB |

What I read in this:

**The tail matters more than the median.** Nobody feels 86 ms against 8 ms when the network takes 150. People do feel the half second when something was stuck behind an upload.

**Saves got twice as fast, but not because PHP is faster.** The save and its picture now go to storage at the same time, over connections that are already open.

**Replay chunks barely changed.** That is one file and one wait. No framework makes object storage faster. If most of your time is spent there, a rewrite gives you nothing.

## What broke afterwards

I do not trust migration posts without this part.

- **The first visitor of Discover waited 14 seconds,** because nothing was in the cache yet.
- **Room reports sometimes hit a deadlock.** Laravel added only the players that were missing. I added all of them again and let MySQL ignore the duplicates, which locks the end of the table. Two rooms at the same moment, and one of them lost.
- **Storage sometimes does not answer at all.** Small requests waited the full 60 seconds. Now they give up after 10 and try again.
- **The admin signed me out after 12 hours.** Laravel was set to 180 days. Nobody compared that, because nobody asked.

In the first eight hours or so there were three 5xx answers in about 258,000 requests. Two of them were that deadlock.

And one bug was in both backends the whole time: the button that resets your controller layout did not work. We found it because we were finally looking at the log.

## Should you do this?

Probably not.

If you are starting a product, use Laravel. If your pages are slow, look at your queries and your MySQL memory first, like I should have. If boot time hurts, use Octane. A rewrite is what is left after the cheap things.

But if you do have to move something big, these are the rules I would keep, whatever you move to:

1. **Do not change the database and the code in the same step.** This is what let us go forward, and what would have let us go back.
2. **Make the old system the judge.** Ask both, compare everything, and let it run on every change.
3. **Then distrust that judge.** Let someone hostile read the code. "0 different" was hiding 53 problems.
4. **Only one system writes.** Two that write at once are a third system, and you have to build that one too.
5. **Practice the way back,** not only the way forward.

Laravel took Rebit from the first commit to people playing together every night. It stays installed on the server for another week or two, asleep.

Just in case.
