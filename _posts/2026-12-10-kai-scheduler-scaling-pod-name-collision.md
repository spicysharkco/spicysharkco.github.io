---
layout: post
title: "A hyphen joined two names: scaling Pod collisions in KAI Scheduler"
date: 2026-12-10
project: KAI Scheduler
pr: https://github.com/kai-scheduler/KAI-Scheduler/pull/2439
status: merged
selected: "GPU-sharing scaling Pod names no longer collide"
tags: [infrastructure, go, autoscaling]
---

In KAI Scheduler's node scale adjuster, two pending GPU-sharing Pods could map to one scaling Pod name. `team/train-worker` and `team-train/worker` both became `team-train-worker`, and one of the two Pods got no scaling Pod of its own. I sent the fix ([PR #2439](https://github.com/kai-scheduler/KAI-Scheduler/pull/2439), merged 2026-11-19). It names new scaling Pods `scaling.<namespace>.<pod>`, still accepts a Pod under the old name when its labels match, adds two test entries, and updates the existing tests for the new name. The PR links no issue.

## When it happens

With GPU sharing, a Pod asks for a fraction of a GPU in an annotation, not in its resource requests, so a cluster autoscaler cannot see the request. The node scale adjuster fills that gap: for a pending GPU-sharing Pod it launches a scaling Pod that requests whole GPUs, and the autoscaler acts on that Pod (`docs/gpu-sharing/autoscaling/README.md`, lines 6-8). The adjuster is off by default; `global.clusterAutoscaling=true` turns it on.

On each reconcile pass outside the cooldown, `createNewScalingPods` adds up what the pending Pods need, rounded up to whole GPUs (`calculator.go:49-70`). Then it walks the Pods, and for each one first asks whether a scaling Pod already exists. Before the fix, that check was a name lookup:

```go
func (s *Scaler) IsScalingPodExistsForUnschedulablePod(unschedulablePod *corev1.Pod) bool {
	podName := scalingPodName(unschedulablePod.Namespace, unschedulablePod.Name)
	key := types.NamespacedName{Namespace: s.namespace, Name: podName}
	pod := &corev1.Pod{}
	err := s.client.Get(context.TODO(), key, pod)
	return err == nil
}
```

`scalingPodName` returned `<namespace>-<pod>`. When the lookup found a Pod, the loop skipped to the next pending Pod before it compared any device counts.

Take two pending Pods: `team/train-worker` asks for 0.7 of one GPU, and `team-train/worker` asks for 0.7 of each of two GPUs. The adjuster adds 0.7 + 2 × 0.7 = 2.1 and rounds up to three whole GPUs. Then it walks the pending Pods in list order. If it reaches `team/train-worker` first, that Pod gets a one-GPU scaling Pod named `team-train-worker`, and the lookup for `team-train/worker` finds the same name and skips it. In the other order (not run), `team-train/worker` takes the name and `team/train-worker` is skipped. Either way one Pod has no scaling Pod.

## The measured result

I ran three adjuster passes with those two Pods pending, against the repository's fake Kubernetes client, at the commit that landed the PR and at its parent. The fake client lists `team/train-worker` first. Every pass gave the same result:

| Code | Scaling Pods after each pass | Whole GPUs requested |
|---|---|---|
| Before the fix | `team-train-worker` (1 GPU, for `team/train-worker`) | 1 |
| After the fix | `scaling.team.train-worker` (1 GPU), `scaling.team-train.worker` (2 GPUs) | 3 |

Before the fix the adjuster asked for one whole GPU while the pending Pods needed three, and no scaling Pod asked for two GPUs on one node, which `team-train/worker` needs. The skipped Pod would wait until the first scaling Pod was no longer needed. Once its source Pod is scheduled or gone, the adjuster deletes that scaling Pod and starts a 60-second cooldown. Only after the cooldown could the skipped Pod get a scaling Pod under the freed name. I traced this path in the code and did not run it.

How much this delays a real scale-up depends on the node shapes. A new node with eight GPUs would fit both Pods anyway. I did not run it with an autoscaler, and the PR says no production incident was verified. The PR says an exact collision should be uncommon. It needs a namespace that extends another, such as `team` and `team-train`, and Pod names that split the same way, such as `train-worker` and `worker`. The PR also says overlapping namespace prefixes are plausible in multi-tenant clusters.

## Why the gap existed

Namespaces and Pod names may both contain hyphens, so `<namespace>-<pod>` can be split in more than one way. The scaling Pod carried the real source in two labels, and the cleanup path already read them, but the existence check read only the name. The helper came in with the node scale adjuster itself, in [PR #119](https://github.com/kai-scheduler/KAI-Scheduler/pull/119), and the PR notes that the `v0.16` and `v0.20` release branches carry the same naming.

## The fix

New scaling Pods get a name with a separator that one side cannot contain (`scaling_pod.go:18-21`):

```go
func scalingPodName(unschedulablePodNamespace string, unschedulablePodName string) string {
	// Namespaces cannot contain dots; the prefix also avoids names created with the old hyphen separator.
	return fmt.Sprintf("scaling.%s.%s", unschedulablePodNamespace, unschedulablePodName)
}
```

A namespace cannot contain a dot, so the first two dots split the name one way only. A legacy name starts with a namespace, so it can never start with `scaling.`.

The lookup now returns an error as well as a result. It tries the new name, then the legacy one, and accepts a Pod only when both source labels match (`scaler.go:91-103`):

```go
err := s.client.Get(context.TODO(), key, pod)
if errors.IsNotFound(err) {
	key.Name = legacyScalingPodName(unschedulablePod.Namespace, unschedulablePod.Name)
	err = s.client.Get(context.TODO(), key, pod)
}
if errors.IsNotFound(err) {
	return false, nil
}
if err != nil {
	return false, err
}
return pod.Labels[consts.SharedGpuPodName] == unschedulablePod.Name &&
	pod.Labels[consts.SharedGpuPodNamespace] == unschedulablePod.Namespace, nil
```

After an upgrade, a legacy `team-train-worker` made for `team/train-worker` still counts for that Pod, so the adjuster does not make a second one. It no longer counts for `team-train/worker`. The new name is needed too: with the old name and a label check alone, creating the second Pod would fail with `AlreadyExists`.

Lookup errors changed as well. Before, any failed `Get` counted as "no scaling Pod", and the loop went on to the device checks. Now an error other than not-found is logged, that Pod is skipped for this pass, and the loop goes on with the others (`scale_adjuster.go:116-124`).

The PR names one rollout edge. Leader election is off by default, so during a rolling update the old and new adjusters can run side by side for a short time, and a scaling Pod requested in that window can be created under both names. Both are deleted once the source Pod is scheduled.

## The test

`scale_adjuster_test.go` gains two entries. "pods with colliding names - create the missing scaling pod" starts with both Pods pending and a legacy `team-train-worker` scaling Pod for `team/train-worker`, as an older adjuster would have left it. After one pass it expects four Pods: the two pending Pods, the legacy scaling Pod, and `scaling.team-train.worker` with two GPUs. I ran it against the parent's adjuster and scaler code: it fails at the length check, `Expected ... to have length 4`, with 0 passed and 1 failed. At the commit that landed the PR it passes.

"legacy scaling pod lookup fails - continue with other pods" makes the first lookup of `team-train-worker` return an error and expects the same four Pods, so a failed lookup skips only that Pod, not the rest of the pass. The existing entries now use the new name format.

## What review changed

@blacksoxx reviewed the first version. They reproduced the failing entry on main and pointed out a behaviour change: `createNewScalingPods` in that version returned on the first lookup error, so "a transient `Get` failure for one pod skips the remaining pods until the next reconcile, where before they were still attempted." The second commit makes the loop log the error and continue with the other Pods; the lookup-failure entry checks that.

@gshaibi wrote that "the collision is real and the fix looks right to me" and asked to move the legacy format into a `legacyScalingPodName()` helper next to `scalingPodName()`, so both formats live in one place. That is the third commit. They also asked that future contributions start with an issue. @gshaibi approved on 2026-11-16, and @SiorMeir approved and merged the PR on 2026-11-19.

## The lesson

- A name made by joining two fields with a separator identifies the pair when the separator cannot appear in the first field. Pick a separator that one side cannot contain.
- When a name format changes, look up objects under the old name too, and check what they belong to before you treat them as yours.
- In a loop over independent items, one item's lookup error should skip that item, not the rest of the pass.

If you run KAI Scheduler with GPU sharing and a cluster autoscaler, reply on [X](https://x.com/spicysharkco).
