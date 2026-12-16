---
layout: post
title: "A savings counter that counted text the model never saw"
date: 2026-12-16
tags: [field-notes, agents, measurement]
description: "How to check a token savings claim against the command output a coding agent would have seen, and when to read the raw output."
---

In October I added up the savings reports from 10 of my machines, running an older release of a tool that shortens command output before my coding agents read it. The reports covered between one day and about three months per machine. Over 832,663 calls it claimed to have saved 13,488.3M tokens.

My estimate is a ceiling of about 100.9M tokens, under 1% of the claim. It counts each output once. It ignores two effects I did not measure: a short output that makes the agent run a second command, and output that stays in context and is read again on every later turn.

## 1. The shell had already cut the output

**What happened.** The tool took credit for the difference between what a command printed and the short version it handed back. Nearly all of the text it counted as saved would never have reached the model.

**Why.** The command can print as much as it likes. The agent's shell tool has its own limit on how much of that output it will send to the model. It cuts long replies even when I have the shortener turned off.

Say a build already prints more than the shell tool will pass on. With the shortener off, the model gets the shell tool's cut-off reply. With it on, the model gets a short summary. The counter credits the shortener with everything the build printed minus the summary. If I turn on verbose logging, the build prints more, the summary stays the same size and the counter goes up. What the model reads does not change. I could have made the tool look better just by making the build noisier.

**The fix.** I capped the saving on each call at what the shell tool would have passed on. Even if the shortener threw away the entire log, the most it could save me was the length of that reply. Adding up the capped figures gave me the 100.9M estimate.

## 2. File reads topped the list

**What happened.** Reading files accounted for the largest share of the claimed saving.

**Why.** After the cap, file reads still held the largest share of the saving. On three direct probes, the largest 172 KB, the tool returned the whole file, so I could not reproduce the figure. The cap tells me how much a file read could have saved. It cannot tell me whether the tool shortened that file at all. A later major release changed the tool's headline figure to leave out oversized outputs, so I did not re-run this comparison on it.

**The fix.** Next time I would treat a tool's own savings report as a claim to check. I would start with the biggest item. For a file read, I would run the same command on the same file through the agent's usual shell tool, with the shortener on and off. I would count the tokens in the replies and read them side by side. If I asked for the value of a setting near the end of the file, would I get it?

## 3. A pass count I want to read myself

**What happened.** A note I keep says pass counts can read wrong in the shortened output. I have not isolated why.

**Why.** If I am looking for the cause of a failure, a few lines around an error can save me a long read. If I am deciding whether a change passed its tests, I need to know what the runner actually ran and how it finished. A short account of the errors answers a different question.

**The fix.** If I need a pass or fail, I bypass the shortener before I start the tests. I keep the exit status and read the test runner's raw output. If the shell tool would cut the log, I save it to a file and read the runner's own summary there.

## The common thread

The counter told me how much shorter the tool made a log. I wanted to know how much shorter it made the model's input. On my machines the shell tool accounted for nearly the whole gap between the claim and what the model would have read. Now I leave everything else in place, switch off just the tool I am measuring and look at what reaches the model.
