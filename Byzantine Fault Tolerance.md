---
tags:
type:
author:
description:
aliases:
date created: Sunday, December 6th 2026, 2:39:26 am
date modified: Sunday, December 6th 2026, 2:39:30 am
---
**Network settings**
- Synchronous: shared global clock and bounded delay
- Asynchronous: no clock, arbitrary delay, but all eventually delivers
- Partially synchronous: async phase followed by sync.
### Byzantine Generals Problem

- Commanders say **attack** or **retreat**
- Generals can be loyal or not

Goals:
- All loyal generals decide the same plan
- If the commander is loyal, then all loyal generals should obey the commander

Network of $n$ nodes $S_{1},\dots,S_{n}$ where $S_1$ is the leader. Maximum $f$ Byzantine nodes.

**Properties**
- Every honest node halts with some output
- Agreement: they halt the **same** output
- If the leader is honest -> common output of honest nodes is the command of the leader

**Idea:** sign every message with public and private key infrastructure
- Sender can send different messages to different people

**Idea:** followers cross check with everybody
- Works with $f=1$
- Fails with $f\geq2$
	- On top of leader, dishonest node can send wrong cross checks and lead to different conclusions

### Dolev-Strong protocol

A $k$-signature is a value and a sequence of signatures:
$$(v,\sigma_{S_{1}}(v), \sigma_{S_{2}}(\sigma_{S_{1}(v)}),\dots)$$
- First signer should be the leader

Operate in $f+1$ rounds for a max of $f$ dishonest nodes.
At round $t$, $t$ distinct signatures are required to send a message

$\text{set}_{i}$ is the set of values accepted by node $i$.
**Round 1**
- Initialize $\text{set}_{i}=\{  \}$
- Leader broadcasts $(v, [S_{1}])$, outputs $v$
**Round $2,\dots,f+1$**
- For each $(v, [\text{sigs}])$ received in round $t-1$
	- if $v \notin \text{set}_{i}$ and $[\text{sigs}]$ is a $(t-1)$-signature chain not already signed by $S_{i}$
		- Add $v$ to $\text{set}_{i}$
		- Append $S_{i}$’s signature to chain
		- Broadcast message

At the end of protocol:
- Do the same as in previous rounds, but don’t broadcast

If $|\text{set}_{i}|=1$ then $S_{i}$ outputs $v$, otherwise output default $\bot$

**Any $f<n$ works for Dolev-Strong, as long as $f+1$ rounds**

Requires: synchronous communication, PKI, $O(n^2f^2)$, optimized $O(n^2f)$

___
With no PKI, for $f\geq \frac{n}{3}$, there is no Byzantine broadcast protocol that satisfies termination, agreement, and validity.

Why? Indistinguishability

___
For asynchronous networks, for every $n\geq 2$ with $f=1$, no deterministic protocol for the Byzantine agreement satisfies termination, agreement, and validity.
___
For partially synchronous, if and only if $f<\frac{n}{3}$.
___
# PBFT

# Paxos under Byzantine Faults

