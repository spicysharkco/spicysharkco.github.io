---
layout: post
title: "My coding agents processed over 462 billion tokens. My first count said 649 billion."
date: 2026-12-16
tags: [field-notes, agents, measurement]
description: "A count of the tokens my coding agents logged between March 22 and December 15, 2026: why the plain sum was 40% too high, and why 96% of the total was the model rereading text it had already seen."
---
Between March 22 and December 15, 2026, my coding agents processed at least 462.98 billion tokens. The figure comes from the usage logs on nine of my machines. Those logs cover 218 of the 269 days in that range, and the earlier months have gaps, so the real total is higher.

In the 30 days to December 15 alone, the count was 186.6 billion.

The first time I added the logs up, I got 649.19 billion. The extra 186.22 billion was the same work counted more than once. This post shows where it came from. It also covers the second surprise: 96% of the total was the model reading text it had already read.

## Where the extra 186 billion came from

I use two coding-agent tools. They log usage in different ways, and each way has its own trap.

The first tool can write several log lines for one request, and each line repeats that request's usage. In five recent session files I counted 2,850 usage lines for 1,414 request IDs, about two per request. Adding every line counts a typical request about twice. Grouping the lines by request ID across all machines and keeping one per request took this tool from 364.37 billion to 185.97 billion.

The second tool keeps a running total for each session and logs a new reading after each request. Adding the readings counts every early request again on each later line. My collector already counted only the increase between readings. A second check matched each reading by session and running total, then by timestamp and counters, across all machines. It removed another 7.82 billion.

| Tool | Plain sum (billion) | Counted once (billion) | Removed (billion) |
|---|---:|---:|---:|
| First tool | 364.37 | 185.97 | 178.40 |
| Second tool | 284.82 | 277.01 | 7.82 |
| Both | 649.19 | 462.98 | 186.22 |

The second tool's plain sum already uses increases, not running totals. Adding its raw readings would have given a larger number. The columns are rounded separately.

Two checks on the result:

- Sometimes the rows for one request disagreed. I kept the largest complete row. Keeping the smallest instead gave 462.86 billion, 0.12 billion less.
- A separately written script recounted the same extracted logs and got the same total. That checks the arithmetic and the grouping. It cannot find logs that were never kept.

## 96% was rereading

| Kind | Billion tokens | Share |
|---|---:|---:|
| Cached input reads | 444.95 | 96.1% |
| New input | 8.77 | 1.9% |
| Cache writes | 6.62 | 1.4% |
| Output | 2.63 | 0.6% |
| Total | 462.98 | 100% |

Rows are rounded separately, so they add up to 462.97.

An agent sends its whole conversation with every request: the instructions, the files it opened, and every command output so far. The service keeps the unchanged front part in a [cache](https://spicyshark.co/learn/what-is-prompt-caching/), so it does not process that part from scratch each time. The model still reads it, and the logs count it on every turn. A session that runs for hours reads its first hour again on each new request.

So the headline number mostly measures how long my sessions ran and how much they carried. Without cache reads, the count is 18.02 billion. The agents wrote 2.63 billion tokens of output.

The last 30 days look the same: 178.9 of the 186.6 billion were cache reads, which leaves 7.73 billion.

| Period | Billion tokens |
|---|---:|
| March to September | 91.3 |
| October | 123.8 |
| November | 134.0 |
| December 1 to 15 | 113.9 |

March to September has logs on 142 of its 193 days, so compare October onward. The first 15 days of December reached 85% of November's total.

## What this number does not tell you

- It is a count of tokens processed, nothing more.
- It does not measure finished work. An agent that reads the same failing test output for an hour adds tokens and fixes nothing.
- It is a lower bound. Deleted logs, machines I did not scan, tools I did not count and rows that failed consistency checks are all missing.
- It is not a ranking. I know of no public data that would place it against other people's use.

## Checks for your own count

1. Find the ID of each request. Keep one row per ID.
2. If a log keeps a running total, add the increases, not the readings.
3. Report cache reads apart from the rest.
4. When the rows for one request disagree, total it with the largest row and with the smallest. Report the gap.
5. Recount with a second script that does not share code with the first.
6. Give the date range, and say which days have no logs.

The new lesson [How many tokens did the model actually process?](https://spicyshark.co/learn/how-to-count-tokens-once/) shows the same trap on a small scale. Three jobs leave five records. Adding every row gives 4,200, adding the running totals gives 9,000, and the right answer is 2,400. Move the number of copies and see which method stays right.

Earlier today I wrote about [a savings counter that counted text the model never saw](https://spicyshark.co/2026/12/16/a-savings-counter-that-counted-text-the-model-never-saw.html). For why long sessions carry so much, see [the lesson on long agent sessions](https://spicyshark.co/learn/why-long-agent-sessions-cost-more/).
