---
layout: post
title: "Why urllib3 kept returning the same gzip member"
description: "In urllib3 2.6.0 to 2.8.0, bounded streaming reads could return a gzip member twice and exhaust memory (CVE-2026-141413). The cause, the fix and the test."
date: 2026-12-15
project: urllib3
pr: https://github.com/urllib3/urllib3/pull/5315
status: merged
selected: "gzip reads no longer repeat data (CVE-2026-141413)"
tags: [observability-data, python, http, security]
---

I put two gzip members in a `BytesIO` buffer. With urllib3's `HTTPResponse.read(1024)`, I got the first member, then the second, then the second again. The read that should have returned `b""` gave me another 1024 `y` bytes.

If the client kept reading, even a tiny response could exhaust its memory. I sent the fix ([PR #5315](https://github.com/urllib3/urllib3/pull/5315), merged 2026-11-11).

## When it happens

A gzip response can contain several compressed streams. Each is called a member. The advisory flags urllib3 2.6.0 through 2.8.0 when all three conditions hold.

1. The client repeatedly reads an untrusted response with a positive size limit. It uses `HTTPResponse.read(amt)`, `read1(amt)`, `stream(amt)` or `read_chunked(amt)`.
2. urllib3 decodes gzip on those reads (`decode_content=True`).
3. A gzip member ends exactly at the read's output limit. More compressed data is already in the buffer.

The default request with `preload_content=True` avoids this path. So does an initial `read()` without a size limit.

I took the two members from my test and stopped after three reads.

```python
import gzip
from io import BytesIO

from urllib3.response import HTTPResponse

data = gzip.compress(b"x" * 1024) + gzip.compress(b"y" * 1024)
r = HTTPResponse(
    BytesIO(data), headers={"content-encoding": "gzip"}, preload_content=False
)
for _ in range(3):
    chunk = r.read(1024)
    print(len(chunk), chunk[:1])
```

The first two lines are `1024 b'x'` and `1024 b'y'` either way. Without the fix the third line is `1024 b'y'` again. With it the third line is `0 b''`.

## Why the member repeated

At the end of the first member, `GzipDecoder.decompress()` saved the compressed bytes of the second in `_unconsumed_tail`. It had produced exactly `max_length` bytes, so it broke out of the loop. The check for the end of a member came after that break.

On the next read, urllib3 fed the saved bytes to the same decompressor. It had already finished the first member. zlib appended those bytes to `unused_data` a second time. That left another copy of the second member to decode on the next read.

## The fix

I moved the end-of-member check ahead of the size check. If there are bytes left and zlib has reached the end of the member, I give the next read a fresh decompressor.

```python
if data and self._obj.eof:
    self._state = GzipDecoderState.OTHER_MEMBERS
    self._obj = zlib.decompressobj(16 + zlib.MAX_WBITS)

if max_length > 0 and len(ret) >= max_length:
    break
```

## The test

I added `test_decode_gzip_multi_member_with_max_length`. It runs with `read` and with `read1`. It checks all 1024 `x` bytes and all 1024 `y` bytes. Then it calls the same method without a size limit and checks for `b""`.

On the parent of [fdbc9b7](https://github.com/urllib3/urllib3/commit/fdbc9b7007b69458439df1d374839cd96308568a), both cases failed at that last assertion. A test that stopped after the `y` bytes would have passed. Both cases passed at the merge commit and in urllib3 2.8.1.

## The advisory

On 2026-12-15, urllib3 published [GHSA-8qhf-47q9-4g2j](https://github.com/urllib3/urllib3/security/advisories/GHSA-8qhf-47q9-4g2j) and released [2.8.1](https://github.com/urllib3/urllib3/releases/tag/2.8.1). The advisory rates CVE-2026-141413 high (CVSS v4 score 8.2) and lists `fdbc9b7` as the fix. Another researcher reported the issue. The advisory credits me as the remediation developer.

## What to do

Upgrade to urllib3 2.8.1 or later. If you can't upgrade yet, pass `decode_content=False` on every response read or reject gzip responses before reading the body. If you decompress the data later, use a safe decoder.

Removing gzip from `Accept-Encoding` alone won't help if the server ignores that header. A socket read timeout won't stop the decoder either. The bytes are already in memory.
