---
layout: post
title: "Six places my coding agents spent more than I expected"
date: 2026-12-16
tags: [field-notes, agents, cost]
description: "What I found when I measured the context my agents carry, the tests they run, the backups they keep and the questions they send me."
---

I run a fleet of coding agents on machines I own. I can look up what a model call cost me. I have to look elsewhere to find out how long a test kept a machine busy, how much disk an old backup still holds, or how often my agents tried to ask me a question.

Here are six places I spent more than I expected and what I changed.

## 1. Eight agents for a lookup

**What happened.** I had 8 agents work on a question that three shell commands answered. Between them they read about 26M tokens from cache.

**Why.** Each agent had to read enough to make sense of the question. A cache hit made that read cheaper. I still paid for each agent to read its way to the same starting point.

**The fix.** For a lookup I run one to five commands directly. I split up a real audit, where I can give each agent a different part of the system to check.

Separately, I compared a small model with a mid-sized one on two tasks: a search, and a writing task where I supplied the facts. The small model gave the same correct answers at about 1/15 the list price. Two tasks is a small sample, so I use it for searches and digests only.

## 2. Agents that carried their whole history

**What happened.** I kept resuming 13 agents on one machine, giving each a new task when it finished the last one. Over a day they averaged about 220k tokens of context per call. The peak was about 366k.

**Why.** Finishing a task left the conversation in place. An agent checking whether a build had finished could carry the discussion of an earlier fix, the files it had read and the output of its tests into that call.

Waiting made it worse. In sessions with a short-lived cache, a nine-minute wait meant writing about 155k tokens back into the cache when the agent returned. On one machine I counted 316 rewrites a day, about 54M tokens.

**The fix.** I start a fresh agent for each task and give it a brief. What needs doing, where to look and how to check the result usually fit in a short paragraph. I also cap waits below the lifetime of the session's cache.

In a 72-hour window that included the change, I counted about 980 cold cache writes by subagents before the fix and 43 after. Most followed a long wait. The periods were different lengths, so I cannot compare the counts as daily rates.

In a separate pilot on one machine, I had the agents compact their history sooner, replacing older messages with a summary. Context per call went from 153k tokens to 97k, down 37%. A longer read across 33 days showed a smaller drop, from 109k to 95k. I did not measure the effect of starting fresh in isolation.

## 3. A review with no stopping rule

**What happened.** One feature reached round 55 of independent review.

**Why.** A reviewer finds something worth fixing. An agent fixes it and sends the whole feature back for review. The next reviewer gets a fresh look at everything and finds something else worth fixing. I had a rule for starting the next round and none for deciding when a finding could wait.

**The fix.** Before I send a change back for review I check the round count. I allow at most six rounds. Then I file what is left as one follow-up. If a finding is serious enough to hold up the change, I keep the change out until it is fixed. I have not measured what the cap saves.

## 4. Tests that ran on every change

**What happened.** My infrastructure repo picked up 1,657 tests in under 12 hours, bringing the total to 36,314. In a day, failed test jobs took 736 of 1,672 runner minutes in my main CI workflow, or 44%. A commit that changed only documentation ran 947 tests in its pre-commit hook.

**Why.** Adding a test was cheap for the agent that wrote it. Every change after that paid to run it. A broken link is worth catching before I commit a page. Running tests for unrelated scripts makes me wait longer to hear about the link.

**The fix.** The pre-commit check and the pull request job both use the list of changed files to select the tests. I run the full suite on the main branch or on a schedule.

With selection on, a docs-only change ran 14 tests before commit. A docs-only pull request passed 17 tests in 2.9 seconds. A pull request that changed a single script still ran 1,991 tests in a 58-second job.

In one week, 42 of 43 pull request runs ran only selected tests. I then compared every test that failed on main with what its pull request ran. I found no confirmed misses, two possible misses and eleven cases I could not settle.

## 5. Backups I kept too long

**What happened.** My backup defaults kept snapshots for 7 to 30 days. Old snapshots in one set held 1,503 GB, including a one-off snapshot from July and 61 replication markers that no job pruned.

**Why.** A snapshot of a large file takes very little extra space while the file stays the same. Replace the file and the snapshot keeps the old contents on disk. How much a day of backups costs depends on how much I change in a day.

**The fix.** I keep two copies per class of backup and cap the large classes at two days. A check in my infrastructure repo fails any backup writer that keeps more than that. A setting that exists on many machines now changes on all of them the same day. I learned this when a memory-limit fix I applied one machine at a time reached the last machine 18 days late.

That set of snapshots came down to 179 GB. Across the whole backup cleanup, which also retired redundant copies, about 6 TB was freed.

## 6. Questions the agent could answer

**What happened.** My agents asked me 302 questions in a week, about 43 a day. Of those, 117 (39%) were unneeded under my own rule: 90 had a recommended answer for a reversible step, and 27 were check-ins such as whether to end the session.

**Why.** If there are several reasonable places to put a test, the agent already has the surrounding code open. To give it an answer I have to put my work down, open the same files and read them too.

**The fix.** I put a check in the tool agents use to ask me questions. It blocks a question that comes with a recommended answer unless its header says it involves spending money, posting in public, a product, taste or legal call, or something I have to do by hand. A blocked agent acts on its recommendation when the step is reversible and inside its task.

After the check went in, agents asked about 23 questions a day over six days, 47% fewer than before. That count includes blocked questions: over the first eight days 116 of 253 were blocked, and 45 of those came back within three minutes under a different heading.

## The common thread

The call that asks whether a build has finished looks cheap until I see how much history came with it and how often the agent asked. The same thing happens with a test that runs on every commit and a snapshot that stays on disk through every backup.

When I look for cost now I start with the size of the context and the number of times I paid to carry it. I can read through the calls one at a time and miss the expensive part entirely.
