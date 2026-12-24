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

In January 2025 I wrote about [our 1,000 Laravel websites](/posts/how-we-handle-1000-laravel-websites-on-single-server), and there was this line: *"Rewrite it in Rust (just kidding 😂). We'll stay with Laravel for sure."*

That was about our stores. For Rebit Play, my other project, I changed my mind xD

On December 24, 2026, at 04:15 Vietnam time, we took [Rebit Play](https://rebit.cc) offline. It came back 3 minutes and 7 seconds later, and it wasn't running on Laravel PHP anymore.

Rebit Play lets you play retro games in the browser and on your phone, alone or with friends. The backend takes care of libraries, saves, rooms, replays, payments, and the admin. It started as a normal Laravel app with Inertia, and now it runs on [CrabPHP](https://github.com/crabphp/framework), a PHP framework I started in May (yes, I know, another PHP framework 🫠).

If you only came for the numbers, here they are. Same server, same night:

| | Laravel, last hour | CrabPHP, first full hour |
| --- | ---: | ---: |
| Requests | 23,131 | 24,521 |
| Median | 102 ms | 18 ms |
| p95, without saves and replays | 526 ms | 60 ms |
| CPU in use | 29% | 15% |

*Disclaimer: this post is not about convincing you to give up Laravel. Actually, most of you shouldn't do this at all. I'll get to that at the end.*

## It started with Laravel and Inertia

The first commit was on October 3, 2025: Laravel 12, Inertia 2, React 19, Tailwind 4.

For a new product I'd pick the same thing again. The controller returns a page with its props, login is just a session, and you don't have to design an API or take care of a second repo. When we needed an admin, we installed Filament and that was it. I made more than 800 commits in the first three months, and most of them were real features.

By July 2026 the frontend inside that repo was 289 files and about 70,000 lines. Then I wanted Rebit as a real app on phones, and that's where the problem started.

An Inertia page can't live without its server. The props, the routes, even the version check, everything comes from Laravel. But a phone app:

- ships its own HTML and JavaScript, and has to start without a server
- can be weeks older than your backend, because people don't update
- should still work when you have no internet, and send your saves later
- signs in with a token, not a cookie

Of course you can put your website in a WebView and call it an app. I didn't want that.

## Moving to an API (and rolling back after 100 minutes 😂)

So in July we split it: a new repo with one React client that builds for the web, the PWA, and the phone apps. Laravel stayed as the backend and just returned JSON under `/api/v1`. There's also an OpenAPI file, and the client generates its types from it.

The first try was a disaster. We merged the big API branch on July 21 at 20:19, and at 21:59 we reverted all of it, 772 files and 152,936 lines.

What went wrong? That branch changed the API and the database at the same time. It had 25 migrations, and the old app was still live on the same tables. I was already patching things like "preserve legacy credential storage", and at some point you have to admit it's not going to work.

At 23:38, the same night, the second version went in. This time there was only one rule: **don't touch the database**. Zero migrations. The new API used the same tables as the old app, so the old app didn't even notice.

After that it was smooth:

- July 22: bearer tokens instead of cookies
- July 26: old URLs redirect to the new client
- August 1: the Inertia app was deleted, 460 files and 105,069 lines

## So what was Laravel still doing?

For the app itself, not much, honestly. The marketing pages and the admin were still there, but a player's request just read a token, ran a few queries, sometimes talked to object storage, and got some JSON back.

It did that fine. But look at our traffic:

- **Heartbeats:** every open game pings the server to say "I'm still playing". This is our most called endpoint.
- **Saves:** a save state and its screenshot go to object storage. That's one or two seconds of just waiting.
- **Replays:** the same thing, in chunks, while people are playing.
- **Small reads:** library, settings, notifications.

With PHP-FPM, one request keeps one worker busy from start to finish, and we had 20 workers. So when a worker waits two seconds for storage, it does nothing for two seconds, and nobody else can use it. Meanwhile a tiny heartbeat has to wait in line behind the uploads, then boot the whole framework and open a new MySQL connection.

And that connection isn't free. Laravel sends two statements every time it opens one: `USE`, and a `SET NAMES` that also sets the SQL mode. I checked MySQL's own statistics, and those two took about 31% of all statement time. You read that right, 31%, before doing anything useful 😅

### Why not just use Octane?

Fair question. If your only problem is boot time, use Octane. Seriously, don't rewrite your app. It's much cheaper than what we did.

Octane alone wouldn't fix the waiting though. Each worker still handles one request at a time, so a request that waits for storage still holds its worker. We could work around that without a rewrite too: stay on FPM and give the uploads their own pool, or let the client send saves straight to storage, like we already do with game files. Those are real options, and also cheaper.

So why the rewrite? Because I was building CrabPHP, and I wanted it to run a real product with real users, not another hello world benchmark. If my framework is broken, I want to be the first one who suffers from it 😂

I have to say, when I asked Claude to look into it, the first answer was "speed alone doesn't justify this yet". I read that, and I did it anyway. So please don't copy this decision without thinking.

## What's different in CrabPHP

It's plain PHP 8.4, no Swoole.

The app boots once. The server process loads the config and the routes, then forks the workers, so a request only pays for its own work.

Every request runs in a fiber. When one is waiting for MySQL or an HTTP call, the worker goes on with another one. Now two HTTP workers do the job of those 20 FPM workers, on the same 4 slow cores.

If you know fibers, you're probably thinking "but PDO blocks!". Correct, it blocks the whole process, even inside a fiber. So CrabPHP has its own MySQL client, which speaks the MySQL protocol over non-blocking sockets. Each worker keeps a few connections open, and we went from 2.7 new connections per second to 0.17.

And because waiting is cheap now, doing two things at once is just normal code:

```php
$this->async->all([
    'save' => fn() => $this->media->write($path, $save, $type),
    'picture' => fn() => $this->media->write($picturePath, $picture, 'image/png'),
]);
```

Of course it's not free. With PHP-FPM everything is thrown away after each request, and here it isn't. If a shared service keeps the current user in a property, it can leak into the next request, or even into another one that is running at the same time. That's a security bug. And anything that blocks or eats the CPU stops everyone on that worker, so unzipping a game or drawing an image has to go to a queue worker.

## How do you know the new one is the same?

Rebit has more than 180 API and webhook routes, about 100 templates for the marketing pages, and 124 Filament files for the admin. And we can't force everyone to update the app on their phone, so the new backend had to answer exactly like the old one.

The tool for this is really simple. It starts both backends on one copy of the database, asks both the same question, and compares the status, headers, and body:

```text
ask Laravel   GET /api/v1/library?sort=alphabetical   as player
ask Crab      GET /api/v1/library?sort=alphabetical   as player
different?    print the first place where they differ
```

We asked as a guest, as a banned player, as an admin who is logged in as someone else, with wrong input, empty input, and way too much input. For writes it also compares what's left in the tables. In the end: 2,308 answers and 40,297 values in the admin, 0 different.

It even found bugs in the old one (which is my code, not Laravel's fault xD). If you sorted your library from A to Z, some games disappeared after the first page. One test account got 128 of its 301 games.

### "0 different" was a lie

I mean, it wasn't wrong. But a comparison only checks the questions you thought of.

So I gave the code to another AI and asked for a mean review. It found **53 problems, and 23 of them were serious**. For example:

- a player who paid in two shops could be shown as a free user
- an invalid request could still schedule an account for deletion
- a screenshot with the same file name as a save could overwrite that save (the Laravel version had this one too 🫠)

We fixed them and reviewed again. It went 53, 50, 35, and then finally nothing serious.

The scariest one was found by the comparison tool, after we taught it to ask like a browser on another domain does: the CORS headers were missing. All tests were green, but if we had switched like that, the app wouldn't have loaded for anyone.

## Yes, AI wrote most of it

I already told you that [I don't code anymore](/posts/i-dont-code-anymore-i-maanged-ai-chaos). That post was half a joke. This time it was a production backend.

The first message about this rewrite was on December 22 at 11:42, and the switch was on December 24 at 04:18. That's 40 hours and 144 commits. Claude wrote most of the code, Codex did most of the reviews, and I made the decisions and said no a lot.

It only worked because we could ask the old app "is this correct?" thousands of times, and then let the mean reviews find what that missed. Without something like that, you just have 40 hours of AI code that nobody has checked.

The code didn't get smaller either: ours went from about 43,000 lines to about 44,000. But everything around it did. We went from 153 production packages to 22, and `vendor` from 336 MB to 63 MB.

We also had to add some things to the framework first: a cache that serves the old value while it makes the new one, upload links that accept only one exact file (by its hash), and a reload that works under Supervisor. And there was no Filament on our side, so now there is [Deck](https://github.com/crabphp/deck). You write the screens in PHP, like Filament, and it renders them with React. You don't need to touch any JavaScript (you know I don't like it).

## The switch

The plan was the one everybody recommends: move a few routes at a time, and keep both backends running for weeks.

Then the reviews killed it. Some of the worst bugs could *only* happen when two backends write at the same time. You make your library private in one, and it's still public in the other one's cache. Or a cleanup job in one deletes a game file that the other one just saved again. To fix that, I'd have to change Laravel everywhere too, and I was trying to leave it.

So we did it all at once, with a way back:

1. nginx returns 503. The apps keep new saves on the device and send them later.
2. Stop the queue and the scheduler of Laravel.
3. Back up the database.
4. Start the new queue and scheduler, and test while the door is still closed.
5. Point nginx to the new backend.

Both use the same tables and the same bucket, so going back would take about two minutes and lose nothing. We practiced that on a copy first, there and back. It's a softer version of the rule from July: we added new tables, but didn't touch any that Laravel was using.

It was down from 21:15:14 to 21:18:21 UTC (still December 23 over there). More than 100 people were playing when it came back. Afterwards we checked the database against the bucket, and every game and every save still had its file.

## The numbers

I need to be honest about one thing first. Before the switch I also changed MySQL's `innodb_buffer_pool_size` from 128 MB to 1 GB (yes, it was still the default, on a production server 🤦).

That helps any framework, so if I compared this week with last week, CrabPHP would get the credit for a MySQL setting. That's cheating. So in this table **both sides already have the 1 GB**: Laravel's last hour against the first full hour of the new backend, in milliseconds, measured by nginx.

| Endpoint | Laravel p50 | p95 | CrabPHP p50 | p95 |
| --- | ---: | ---: | ---: | ---: |
| Heartbeat | 80 | 613 | 21 | 62 |
| Who am I | 44 | 314 | 6 | 22 |
| Library | 86 | 489 | 8 | 28 |
| List of saves | 150 | 546 | 14 | 42 |
| One game | 114 | 446 | 12 | 37 |
| Upload a save | 2,342 | 3,722 | 1,130 | 2,044 |
| Upload a replay chunk | 1,638 | 2,699 | 1,524 | 2,294 |

And the server:

| | Laravel | CrabPHP |
| --- | ---: | ---: |
| CPU in use, the same two hours | 29% | 15% |
| New MySQL connections per second | 2.7 | 0.17 |
| Memory of the queue workers alone | about 720 MB | |
| Memory of the whole app, queue included | | 155 MB |

As you can see, small requests are 4 to 10 times faster at the median. But honestly, you won't feel 86 ms against 8 ms when your network already takes 150. What you do feel is that half a second when your request got stuck behind someone's upload, and that's mostly gone now.

Saves are twice as fast, but that's not because PHP got faster. The save and its screenshot now go to storage at the same time, over connections that are already open.

And look at the replay chunks: almost nothing changed. It's one file and one wait, and no framework can make object storage faster. If your app spends most of its time there, a rewrite gives you nothing.

## What broke after that

Of course something broke:

- The first visitor of the Discover page waited 14 seconds, because the cache was empty. Sorry, whoever you are.
- Room reports got a deadlock sometimes. Laravel only inserted the missing players. The new code inserted all of them again and let MySQL ignore the duplicates, which looks harmless, but InnoDB then locks the gap at the end of the index. When two rooms reported at the same moment, one of them lost.
- Sometimes object storage just doesn't answer, and even a small request to it would hang for 60 seconds. Now it gives up after 10 and tries again.
- The admin kicked me out after 12 hours. In Laravel it was 180 days. The tool never compared that, because nobody told it to.

In the first eight hours or so we had three 5xx errors in about 258,000 requests, and two of them were that deadlock. I can live with that.

We also found a bug that was in both backends: the button that resets your controller layout didn't work. We only found it because we were staring at the logs that day.

## Should you do this?

Probably not 😂

If you're starting something new, use Laravel. If your site is slow, check your queries and your MySQL buffer pool first (please, just go and check it now). A rewrite comes after all the cheap things.

But if you really have to move something big, don't change the database and the code at the same time. We did that in July and paid for it the same night. Compare the new system with the old one on everything, then let someone mean read the code anyway. Let only one of them write. And practice going back before you need it.

I still think Laravel is excellent, and Rebit wouldn't be here without it. It's still installed on the server for another week or two, turned off, just in case.

Thank you for reading this far. If you like retro games, come and play on [Rebit](https://rebit.cc), and if something is broken, now you know who to blame xD
