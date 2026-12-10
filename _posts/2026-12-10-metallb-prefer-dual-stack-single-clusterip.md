---
layout: post
title: "Added on one pass, cleared on the next: PreferDualStack Services in MetalLB"
date: 2026-12-10
project: MetalLB
pr: https://github.com/metallb/metallb/pull/3161
status: merged
selected: "PreferDualStack addresses no longer flap"
tags: [infrastructure, go, networking]
---

In MetalLB, a Service with `ipFamilyPolicy: PreferDualStack` and a single ClusterIP, served from an address pool that holds both IPv4 and IPv6, did not settle. In a probe that feeds each reconcile's result into the next, its load balancer status alternated between one address and two, changing on every pass. I sent the fix ([PR #3161](https://github.com/metallb/metallb/pull/3161), merged 2026-11-20). It adds the address of the other family only when the Service has more than one ClusterIP, and adds two rows to the controller's table test. The PR links no issue.

## When it happens

`PreferDualStack` asks Kubernetes for ClusterIPs of both families, and [falls back to single-stack](https://kubernetes.io/docs/concepts/services-networking/dual-stack/) when dual-stack is not enabled or supported. A manifest written to run on either kind of cluster can set it and get one ClusterIP. If MetalLB then serves the Service from a pool with both families and a free address of the second family, the controller's `convergeBalancer` (`controller/service.go`) goes through three relevant steps on each reconcile (a "pass" below), in this order. Each acts only when its condition holds. Line numbers are from the commit before the fix; the other files are the same at both commits:

1. If the family of the current load balancer IPs differs from the ClusterIP family, clear the assignment (lines 113-118).
2. If the Service has one load balancer IP and the policy is `PreferDualStack`, add an address of the other family from the same pool (lines 159-173).
3. If it has no load balancer IP, allocate one (lines 175-188). For a single ClusterIP, the allocator returns one address of the ClusterIP's family (`internal/allocator/allocation.go:61-67`).

Step 2 checked only the count and the policy:

```go
// If svc currently has 1 ip and policy PreferDualStack, try assigning ip from the missing family and same pool
if len(lbIPs) == 1 && familyPolicy == v1.IPFamilyPolicyPreferDualStack {
```

Step 1 accepts a family difference in one case only (`serviceFamilyChanged`, lines 240-246):

```go
// In case of PreferDualStack policy, difference is accepted.
if clusterIPsIPFamily == ipfamily.DualStack && familyPolicy == v1.IPFamilyPolicyPreferDualStack {
	return false
}

// otherwise, it's a family change.
return true
```

So with one IPv4 ClusterIP, the first pass allocates one IPv4 address. The second pass adds an IPv6 address. The third pass sees a dual-stack status on a single-stack ClusterIP, clears the assignment, and allocates the IPv4 address again. The fourth pass is the second one over again.

## The measured result

The controller's table test checks one pass from a fixed input, so it never feeds one pass's result into the next. I wrote a probe that feeds each result of `SetBalancer`, the controller's per-Service entry point, into the next call, as successive reconciles would see it. It uses the controller package's fake Kubernetes client and a pool with `1.2.3.0/31` and `1000::/127`, and runs six passes at the commit that landed the PR and at its parent, with only `controller/service.go` different. Three runs of each gave the same output:

| Pass | Status before the fix | Status after the fix |
|---|---|---|
| 1 | `1.2.3.0` | `1.2.3.0` |
| 2 | `1.2.3.0`, `1000::` | `1.2.3.0` |
| 3 | `1.2.3.0` | `1.2.3.0` |
| 4 | `1.2.3.0`, `1000::` | `1.2.3.0` |
| 5 | `1.2.3.0` | `1.2.3.0` |
| 6 | `1.2.3.0`, `1000::` | `1.2.3.0` |

Before the fix every pass also emitted an `IPAllocated` event, "Assigned IP" and "Assigned additional IP" in turn, starting with "Assigned IP". After it, only the first pass did. A control Service with two ClusterIPs, `1.2.3.4` and `3000::1`, got `1.2.3.0` and `1000::` on the first pass and kept them in both versions.

In a cluster the passes should follow each other without waiting for a resync. The controller writes the status whenever it changes (`controller/main.go:116-131`), and it watches Services with no event filter (`internal/k8s/controllers/service_controller.go:141-144`), so each write should queue the Service again. The speaker announces the addresses in the status (`speaker/main.go:427-466`), so the IPv6 address would be announced and withdrawn in turn. On each clear (`clearServiceState`, which calls `c.ips.Unassign`), the IPv6 address also goes back to the pool, where another Service could take it. I did not run this in a cluster; the alternation comes from the unit-level probe, as the PR says.

## Why the gap existed

Each of the three steps is right for the case it was written for. [#2587](https://github.com/metallb/metallb/pull/2587) added `PreferDualStack` support in 2024: step 2 and the exception in step 1. Later, [#2726](https://github.com/metallb/metallb/pull/2726), in 2025, made the first allocation follow the ClusterIP family when there is only one ClusterIP. Its commit message says: "There is no point in adding a dual stack loadbalancer ip if the cluster ip is single family." That change covered step 3, but step 2, which runs on the next pass, kept its old condition. Both changes have shipped together since v0.15.0; the probe above ran the source, not a release build.

## The fix

Step 2 now also requires more than one ClusterIP:

```go
// If svc currently has 1 ip, policy PreferDualStack and dual stack clusterips,
// try assigning ip from the missing family and same pool. A single clusterip keeps
// the lb ip of its own family: serviceFamilyChanged would clear the extra one.
if len(lbIPs) == 1 && familyPolicy == v1.IPFamilyPolicyPreferDualStack && len(svc.Spec.ClusterIPs) > 1 {
```

The other way out was to make step 1 accept a dual-stack status on a single ClusterIP. That would have gone against #2726, which decided that such a Service should have one address. With the fix, all three steps agree that a single ClusterIP gets one load balancer IP of its own family. A Service with two ClusterIPs and one load balancer IP still gets the missing family, which is the case step 2 was written for.

A Service whose status holds both addresses when the fixed controller starts loses its IPv6 address once, through step 1, and then stays at one address. I checked that with a variant of the probe that starts from a status of `1.2.3.0` and `1000::`. Step 1 clears the whole assignment, so the IPv4 address is allocated again; in the probe's otherwise empty pool it stayed `1.2.3.0`. I did not test a pool shared with other Services.

## The test

`TestControllerMutation` gains two rows (`controller/controller_test.go:880-937`, after the fix). "keep the single IP ... and single stack clusterip" starts from a status of `1.2.3.0` with ClusterIP `1.2.3.4` and expects the status to stay `1.2.3.0`. With the pre-fix `service.go`, it fails: the diff shows an added `{IP: "1000::"}`. "add the other family ... and dual stack clusterips" starts from the same status with ClusterIPs `1.2.3.4` and `3000::1` and expects `1.2.3.0` and `1000::`. It passes before and after, and keeps step 2 working for the case it was written for. The table test runs every row 100 times, and after the fix both rows pass all 100 runs.

## What review changed

Nothing in the code. @fedepaol, who wrote #2726, merged main into the branch, replied "LGTM" on 2026-10-26, and merged the PR on 2026-11-20.

## The lesson

- When a change narrows what one step produces, check the steps that run on later passes. They can add back what the change removed.
- A reconcile loop should reach a fixed point. Feed its output back in as input and check that the next passes change nothing; a test of one pass from a fixed input cannot show an alternation.
- When two checks decide the same question, here which families a Service should have, give them the same rule.

If you run MetalLB with pools that hold both families and have `PreferDualStack` Services that get a single ClusterIP, reply on [X](https://x.com/spicysharkco) with what you see.
