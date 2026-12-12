---
layout: post
title: "How a YAML comment made SOPS edit the wrong list item"
date: 2026-12-12
project: SOPS
pr: https://github.com/getsops/sops/pull/2344
status: merged
selected: "YAML list indices now skip comments"
tags: [tools, go, yaml]
---

I asked SOPS to remove the second item from an encrypted YAML list. The command succeeded. When I decrypted the file, the second item was the only one left.

Here is the entire input before encryption.

```yaml
items:
  # primary
  - first
  - second
```

SOPS uses zero-based indices, so the path to `second` is `["items"][1]`. I tried reading that path before changing anything.

```sh
sops decrypt --extract '["items"][1]' input.enc.yaml
```

It printed `first`. Index `[2]` printed `second`, even though the list has only two items. Index `[0]` gave away what was happening.

```yaml
value: ' primary'
inline: false
```

## Where the extra position came from

SOPS preserves comments when it rewrites a file. Its [YAML reader](https://github.com/getsops/sops/blob/b8a32254fd4f7f806a449c9c499ba3e5d7e1eca4/stores/yaml/store.go#L82-L103) puts comments in the same Go slice as the sequence values. The slice for this example has three entries.

| Position in storage | Entry | YAML list index |
|---|---|---|
| 0 | Comment containing ` primary` | None |
| 1 | `first` | 0 |
| 2 | `second` | 1 |

Extraction used the number in the path directly as a position in that slice. So did `set` and `unset`. A script could write a replacement, read it back at the same path, and see the expected value even though it had changed the wrong item.

## Checking the whole list

I ran each command on a fresh copy of the same encrypted file, then decrypted the whole file after each edit. These are the list values in order. The comment stayed in the file.

| Operation on `["items"][1]` | Before the fix | With the fix |
|---|---|---|
| `decrypt --extract` | `first` | `second` |
| `set` to `"replacement"` | `[replacement, second]` | `[first, replacement]` |
| `unset` | `[second]` | `[first]` |

The [fix](https://github.com/getsops/sops/pull/2344) merged on December 11, 2026. All three operations now call [`indexInSlice`](https://github.com/getsops/sops/blob/b8a32254fd4f7f806a449c9c499ba3e5d7e1eca4/sops.go#L202-L216). It walks the slice, skips each `Comment` and counts the values until it reaches the requested index. It returns the storage position of that value, so an edit can leave the surrounding comments in place.

If the walk runs out of values, the helper returns the length of the slice. That lets each caller apply its own rule. On the example above, extracting or removing item `[2]` now reports an out-of-bounds error. Setting `[2]` to `"third"` appends it and leaves `second` intact.

The [regression test](https://github.com/getsops/sops/blob/b8a32254fd4f7f806a449c9c499ba3e5d7e1eca4/sops_test.go#L899-L934) puts two comments before the first value, an inline comment between values and a trailing comment after a nested list. It checks the entire tree after each edit, including the comments. I ran it at the merge commit and again with only `sops.go` restored from the parent. It passed on the merge and failed on the parent implementation.
