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

On December 24, 2026, at 04:15 Vietnam time, we took [Rebit Play](https://rebit.cc) offline. Three minutes and seven seconds later it was back up, and Laravel PHP was no longer serving requests.

Rebit Play lets you play retro games in the browser and on your phone, alone or with friends. The backend handles libraries, saves, rooms, replays, payments, and an admin panel. It started as a normal Laravel PHP app with Inertia, and now it runs on [CrabPHP](https://github.com/crabphp/framework), a PHP framework I started in May.

Here's the short version, from the same server on the same night:

| | Laravel, last hour | CrabPHP, first full hour |
| --- | ---: | ---: |
| Requests | 23,131 | 24,521 |
| Median | 102 ms | 18 ms |
| p95, without saves and replays | 526 ms | 60 ms |
| CPU in use | 29% | 15% |

This is the full story, including what went wrong. It's not a "Laravel is bad" post, since Laravel got us this far.

## Part 1: One Laravel app for everything

The first commit was on October 3, 2025: Laravel 12, Inertia 2, React 19, Tailwind 4.

For a new product, I'd choose the same stack again. A controller returns a page and its props, login is just a session, and you don't have to design an API, store tokens, or maintain a second repository. When we needed an admin panel, Filament gave us one with very little work. I made more than 800 commits in the first three months, mostly on product features instead of plumbing.

By July 2026 the frontend inside that repository was 289 files and about 70,000 lines. Then I wanted Rebit as a real app on phones, and what made Inertia convenient became the problem.

An Inertia page doesn't exist without its server. Laravel controls the props, the routes, and the version check. A phone app needs the opposite:

- it ships its own HTML and JavaScript and starts without a server
- it can be weeks older than the backend
- it keeps working on a train and sends the saves later
- it signs in with a token instead of a cookie from another domain

You can point a WebView at your website and call it an app, but I didn't want to do that.

## Part 2: The API, and a merge that lived for 100 minutes

So in July we split it into a new repository with one React client that builds for the web, the PWA, and the phone apps. Laravel stayed as the backend and served JSON under `/api/v1`, described by an OpenAPI file that the client generates its types from.

The first try went badly. On July 21 at 20:19 we merged the big API branch into the live app, and at 21:59 we reverted it: 772 files and 152,936 lines right back out.

The branch changed the API and the database at the same time, carrying 25 migrations while the old app was still live on the same tables. Within an hour and a half we were patching things like "preserve legacy credential storage", so we stopped and pulled the whole thing out.

At 23:38 the same night, a second version went in with one rule: the new API couldn't change the database.

Zero migrations. The API just used the same tables as the old app, so the old app didn't notice it and the merge stayed. After that:

- **July 22:** switched to bearer tokens instead of cookies
- **July 26:** redirected the old URLs to the new client
- **August 1:** deleted the Inertia app, 460 files and 105,069 lines

## Part 3: What Laravel was still doing

After the split, Laravel was in an odd spot. It wasn't handling player sessions, Blade, or Inertia anymore; it just read a token, ran a few queries, sometimes talked to object storage, and returned JSON.

It handled that well enough, but look at our traffic:

- **Heartbeats:** every open game keeps pinging to say it's still playing. This is our most called endpoint.
- **Saves:** a save state and its picture go to object storage, which takes one or two seconds of waiting.
- **Replays:** the same thing, uploaded in chunks while people play.
- **Small reads:** library, settings, and notifications.

With PHP-FPM, a request owns a worker from start to finish, and we had 20 workers. A worker waiting two seconds for storage does nothing during that time, but it stays occupied. Meanwhile, a heartbeat that only needs a few small queries has to boot the framework, open a new MySQL connection, and queue behind the uploads.

MySQL's own statistics showed what that costs. Laravel sends two statements on every new connection, `USE` and `SET NAMES`, and together they took about 31% of all statement time.

### Why not just Octane?

It's a fair question, and I want to be honest about it.

Octane removes the boot on every request and can keep connections open. If your only problem is boot time, use Octane and don't rewrite your app. It would have been much cheaper than what we did.

It wouldn't have changed the waiting by itself, though. A normal Laravel request waiting for storage still holds its worker. We could have worked around that too, with a separate FPM pool for uploads, or by sending saves straight from the client to storage as we already do with game files. Those are real options, and cheaper ones. There was also a non-technical reason: I was building CrabPHP, and I wanted it to run a real product with real users instead of another hello world benchmark. If the framework has problems, I want to be the one who finds out.

When we looked at it before starting, the first conclusion was "speed alone does not justify this yet". I decided to do it anyway. I made that call as a founder rather than for pure engineering reasons, and you should know that before you copy it.

## Part 4: What CrabPHP does differently

It's plain PHP 8.4, without Swoole.

The app boots once: the server process loads config and routes, then forks its workers, so a request only pays for its own work.

Every request runs in a fiber. When one waits on MySQL or HTTP, the worker switches to another request, so two HTTP workers on our four slow cores handle what 20 FPM workers used to do. PDO can't do this, because it blocks the whole process even inside a fiber, so CrabPHP has its own MySQL client that speaks the protocol over non-blocking sockets.

Each worker also keeps a small pool of open connections. New MySQL connections dropped from 2.7 per second to 0.17.

Because waiting is cheap, doing things at the same time is just normal code:

```php
$this->async->all([
    'save' => fn() => $this->media->write($path, $save, $type),
    'picture' => fn() => $this->media->write($picturePath, $picture, 'image/png'),
]);
```

There are real tradeoffs too. Memory isn't cleaned after each request, so a service that remembers the last user is a security bug. One blocking call stops everyone on that worker, which means unzipping a game or drawing a picture has to go to a queue worker. PHP-FPM forgives all of this.

## Part 5: How do you prove that a rewrite is the same?

Rebit has more than 180 API and webhook routes, about 100 page templates, and an admin panel of 124 Filament files. The apps on people's phones can't be updated all at once, so the new backend had to return the exact same responses.

The tool that made this possible is simple: it starts both backends on one copy of the database, sends both the same request, and compares status, headers, and body:

```text
ask Laravel   GET /api/v1/library?sort=alphabetical   as player
ask Crab      GET /api/v1/library?sort=alphabetical   as player
different?    print the first place where they differ
```

We ran it as a guest, a banned player, and an admin acting for someone else, with wrong, empty, and oversized input. For writes, it also compared what was left in the tables. In the end it checked 2,308 responses and 40,297 values in the admin, with 0 differences.

It also found bugs in Laravel, which really means bugs of ours. Sorting a library from A to Z dropped games after the first page; one test account only got 128 of its 301 games.

### "0 different" was not true

"0 different" looks like you're done. Then I gave the code to another AI for a hostile review, and it found 53 problems, 23 of them serious. A comparison only checks what you thought of asking.

Some of them:

- a player who had paid in two shops could be shown as free
- an invalid request could still schedule an account for deletion
- a picture with the same file name as a save could overwrite that save (Laravel had this one too)

We fixed them and ran it again. The rounds went 53, 50, 35, and then nothing serious. The worst bug came from the comparison after we made it stricter: the CORS headers were missing. Every test was green, and after the switch the app wouldn't have loaded for anyone.

## Part 6: Yes, AI wrote most of this

I [wrote before](/posts/i-dont-code-anymore-i-maanged-ai-chaos) that I manage AI more than I type. This is what that looks like on serious work.

The first message about this rewrite was on December 22 at 11:42, and the switch was on December 24 at 04:18: 40 hours and 144 commits. Claude wrote most of the code, Codex did most of the reviews, and I made the decisions and said no a lot.

It didn't work because of a clever prompt. It worked because the old app could answer "is this right?" thousands of times without me. If you don't have a judge like that, 40 hours of AI code is just 40 hours of code nobody has read.

The result isn't magically small either. Our own code went from about 43,000 lines to about 44,000, while everything around it shrank: 153 production packages became 22, and `vendor` went from 336 MB to 63 MB.

Some of that work had to go into the framework first: a cache that serves the old value while building the new one, uploads bound to one file's checksum, and a reload that works under Supervisor. We also needed an admin, so there is now [Deck](https://github.com/crabphp/deck): you describe screens in PHP, like Filament, and it renders them with a prebuilt React app.

## Part 7: The switch

My first plan was the one everybody recommends: move the routes group by group, with both backends live for weeks.

The reviews killed that plan. Several of the worst bugs could *only* happen with two backends writing at once: a library made private in one stayed public in the other's cache, and a cleanup job in one could delete a game file that the other had just stored again. To keep them in sync, I would have had to change Laravel everywhere too.

So we did one switch, all at once, with a way back:

1. Have nginx return 503. The apps keep new saves on the device and send them later.
2. Stop Laravel's queue and scheduler.
3. Back up the database.
4. Start the new queue and scheduler, and test before opening traffic.
5. Point nginx at the new backend.

Both backends use the same tables and the same bucket, so going back would take two minutes and lose nothing. This is the rule from July again: we only added tables and didn't change any that Laravel was using.

The site was down from 21:15:14 to 21:18:21 UTC, which was still December 23 there. More than 100 people were playing when it came back up. Afterwards we checked the database against the bucket, and found no game and no save without its file.

## Part 8: The numbers

One warning first: before the switch I also gave MySQL 1 GB of memory instead of 128 MB. That's an embarrassing default to find on a live server, and it helps any framework. Comparing this week with last week would give CrabPHP credit for a MySQL setting.

So this table covers one night on the same server, with the MySQL change already active on both sides. It compares Laravel's last hour against the new backend's first full hour, in milliseconds, measured by nginx:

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

What I take from this:

- The tail matters more than the median. Nobody feels 86 ms against 8 ms when the network takes 150, but people do feel the half second when something is stuck behind an upload.
- Saves got twice as fast, mostly because the save and its picture now go to storage at the same time over connections that are already open, not because PHP itself is faster.
- Replay chunks barely changed. That's one file and one wait, and no framework makes object storage faster. If most of your time is spent there, a rewrite gives you nothing.

## What broke afterwards

I don't trust migration posts without this part.

- The first visitor to Discover waited 14 seconds because nothing was in the cache yet.
- Room reports sometimes hit a deadlock. Laravel only added the players that were missing, while I added all of them again and let MySQL ignore the duplicates, which locks the end of the table. When two rooms reported at the same time, one of them lost.
- Storage sometimes doesn't answer at all. Small requests used to wait the full 60 seconds; now they give up after 10 and try again.
- The admin signed me out after 12 hours instead of Laravel's 180 days. Nobody compared that because nobody asked.

In the first eight hours or so there were three 5xx responses in about 258,000 requests, and two of them were that deadlock.

One bug had been in both backends the whole time: the button that resets your controller layout didn't work. We found it because we were finally looking at the logs.

## Should you do this?

Probably not.

If you're starting a product, use Laravel. If your pages are slow, check your queries and MySQL memory first, like I should have, and if boot time hurts, use Octane. Only rewrite after you've tried the cheap fixes.

If you do have to move something big, these are the rules I'd keep, whatever you move to:

1. Don't change the database and the code in the same step. Keeping the schema compatible is what let us move forward and gave us a clean way back.
2. Make the old system the judge. Ask both, compare everything, and run it on every change.
3. Don't trust that judge alone. Have someone hostile read the code, since "0 different" was still hiding 53 problems.
4. Only let one system write at a time. Two backends writing at once create a whole new set of bugs you have to fix.
5. Practice rolling back, not just switching over.

Laravel took Rebit from the first commit to people playing together every night. I'm leaving it installed on the server for another week or two, turned off, just in case.
