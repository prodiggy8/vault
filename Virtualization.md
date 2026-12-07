---
tags:
type:
author:
description:
aliases:
date created: Sunday, December 6th 2026, 6:49:12 pm
date modified: Sunday, December 6th 2026, 6:49:14 pm
---
**Hardware birtualization**
- A virtual computer
- Virtual machines and hypervisors

A hypervisor, also called virtual machine monitor, implements virtual hardware and manages access to physical machine.

**OS virtualization**
- Isolated application environments sharing kernel
- Containers

Namespaces
- Isolates resource views for instance process IDs, user IDs, networking, etc.
Cgroups
- Control group collects processes so their resource can be managed together like CPU usage, memory, I/O bandwidth
Layered filesystems
- A read-only lower layer containing original files
- A private writable upper-layer containing container’s changes
- Container sees as a single file system

**Application virtualization**
- Execution environment for compiled application code
- JVM, WASM

**Microservices:** independent deployment, but more management; independent scaling, but more coordination; separate components, but must have APIs everywhere; distribution across machines, but network latency and partial failures.

**Kubernetes:** managed containerized workloads
- Orchestration system rather than a virtualization mechanism
- Pod -> one or more containers deployed together
- Node -> worker machine that runs pods
- Cluster -> set of nodes
- Service -> stable way to access a set of pods providing a function

Provides: node balancing, automated rollouts and rollbacks, self-healing, horizontal scaling.

**WebAssembly:** portable bytecode format. Designed for the web.

WASM component describes exports (functionality it provides) and imports (functionality it requires). “Pluggable monolith”