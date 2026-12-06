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

Setup:
- at the beginning of each round nodes send messages
- At the end, nodes receive messages sent at the beginning

**Signature chain**
- $k$-signature chain denoted by $(v,[sigs])$
	- $k$ distinct signatures
	- All valid
	- First signed is leader

$$(v, \sigma_{S_{1}}(v),\sigma_{S_{2}}(\sigma_{S_{1}}(v)),\dots)$$

Protocol operates in $f+1$ rounds
Each round nodes broadcast messages
Restrict what are “valid” messages to broadcast
Round $t$ can only broadcast messages with $t$ distinct signatures

