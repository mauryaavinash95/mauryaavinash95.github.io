---
layout: page
permalink: /research/
title: Research
description: Distributed runtimes that manage state and memory for AI and HPC workloads.
nav: true
nav_order: 1
---

**Large-scale AI and HPC workloads are increasingly limited by their state, not by their compute.** Accelerator compute has outgrown the memory beside it and the links that feed it. State is what an application holds and produces as it runs: the data structures of its runtime (the parameters and optimizer state of a model in training), the intermediate data it produces and later consumes (the key-value (KV) caches of inference, the snapshots of an adjoint computation), and the data it persists (checkpoints, the memory of an agent). This state outgrows accelerator memory or must outlive it, so it moves across memory, interconnects and storage. When the application and the system do not manage it together, the job slows and the hardware idles: training that offloads optimizer state to an SSD can run 170× slower (SC'25), and the standard PyTorch checkpoint path uses about a tenth of its node's write bandwidth (TPDS'26).

**We build runtimes that manage this state through co-design between the application and the machine.** The knowledge needed to manage state is split in two. The application and its framework know the _execution pattern_: when each piece of state is needed and on which device, when it is immutable, in what order it returns, and what is cheaper to recompute than to keep. The runtime knows the _machine_: which tiers have spare capacity, which links are saturated and which processors are idle. The application passes its pattern as hints, or the runtime observes and predicts it. The runtime then decides online **when** state moves, **where** it lives, **in what form** and **what computes on it**, and tells the framework's scheduler what the tiers can sustain, so that it orders, batches and admits work accordingly.

{% include research/stack.liquid %}

These runtimes extend production software (DeepSpeed, PyTorch, vLLM, LMCache and VELOC), are evaluated on leadership-class machines and are released as open source.

## Memory topology

**The machine is a graph of tiers, not a single hierarchy, and every movement of state is a flow over it.** Each tier has a capacity, a durability and sometimes a processor. Each link has a bandwidth, shared with whatever else is using it. Each flow has a source, a sink and a deadline, and these depend on the workload: a checkpoint leaves the GPU for durable storage, a cached prefix returns from storage to the GPU, and offloaded optimizer state makes the round trip in every iteration.

{% include research/topology.liquid %}

A flow is limited by the narrowest link on its path, unless it is split across paths. Our runtimes therefore lend a full GPU the spare memory of its peers, on a schedule cast as a minimum-cost flow problem (MASCOTS'21). They split offloaded state between local NVMe and the parallel file system in proportion to the bandwidth of each (SC'25), and they read a reused KV cache from every tier at once, at the combined bandwidth of all of them (SIGMETRICS'27).

## Research areas

<h3 id="training"><span class="swatch training"></span>Training: memory-efficient and resilient</h3>

**Tensors are immutable during parts of each iteration, which allows checkpoints without stalls.** DataStates-LLM copies state in the background while training continues, giving up to 48× faster checkpointing and 2.2× faster end-to-end training (HPDC'24, Best Paper). It is [merged into DeepSpeed](https://www.deepspeed.ai/tutorials/datastates-async-checkpointing/). We also study the 3D heterogeneity of checkpoint state (sizes, serialization and residency) and handle it with composable state providers, which accelerates checkpointing further (TPDS'26).

**GPU memory use fluctuates across the phases of an iteration, which allows hybrid CPU-GPU updates.** Deep Optimizer States schedules each optimizer update on the CPU or the GPU so that transfers overlap with computation, giving 2.5× faster iterations (Middleware'24).

**Parallel file system bandwidth sits idle beside local NVMe, which allows faster training when a model exceeds memory.** MLP-Offload offloads optimizer state along several paths at once, giving 2.5× faster iterations for models of up to 280 billion parameters (SC'25).

**Data-parallel replicas are redundant, which lets a run shrink through failures.** ReCoVer redistributes work across the surviving GPUs and reaches 2.23× higher effective throughput than checkpoint-and-restart, on up to 512 GPUs (NeurIPS'26).

<div class="brief-papers">
{% bibliography --query @*[area=training] --template brief --group_by none %}
</div>

<h3 id="inference"><span class="swatch inference"></span>Inference serving: state-aware</h3>

**The KV-cache memory a request will need can be predicted, which allows scheduling that avoids overflow.** PKAS admits requests by their predicted KV-cache memory, reaching up to 7.34× higher throughput and 8× lower latency than state-of-the-art scheduling (HPDC'26).

**One NVMe drive serves every KV-cache retrieval while the parallel file system sits idle, which allows retrieval at their combined bandwidth.** KVStream keeps each chunk of a reused prefix on every tier and lets each tier claim the next unread chunks once it is free. It gives up to 1.49× higher offline throughput than LMCache and up to 6.1× lower mean time to first token under bursty arrivals (SIGMETRICS'27).

**The parallelism strategy decides how much GPU memory is stranded.** Across models from 8 to 671 billion parameters, data parallelism fragments the KV cache and throttles throughput early, and tensor parallelism recovers the stranded memory (ISCA'26, Industry Track). An earlier study characterizes KV caching under concurrent requests (IPDPS'25).

<div class="brief-papers">
{% bibliography --query @*[area=inference] --template brief --group_by none %}
</div>

<h3 id="agents"><span class="swatch agents"></span>Agents: memory that persists</h3>

**Agent state outlives a session and comes in kinds that behave differently, which calls for one substrate to manage them.** We characterize the I/O behavior of KV caches, tool outputs and reasoning chains (SC-W'26) and are building runtimes to efficiently manage them.

**A reasoning search needs different behavior at different stages, so one fixed strategy wastes a limited token budget.** We show that fixed exploration and fixed pruning strategies fail in opposite ways as the budget changes (HPDC-W'26). PACE first drives toward a complete answer and then broadens the search, improving accuracy by about 56% over the strongest tree-search baseline at a 3k-token budget (EMNLP'26).

<div class="brief-papers">
{% bibliography --query @*[area=agents] --template brief --group_by none %}
</div>

<h3 id="hpc"><span class="swatch hpc"></span>HPC simulations: multi-tier memory and I/O management</h3>

**Adjoint computations save intermediate states as checkpoints and read them back in reverse order, which allows caching and prefetching.** Our GPU version of the [VELOC](https://github.com/ECP-VeloC/Veloc) checkpointing library takes the restore order as hints to decide what to cache, prefetch and evict across tiers, giving up to 74× higher checkpoint and restore throughput (HPDC'23).

**Checkpoints come at intervals of milliseconds, so each one has to be cheap.** Delaying host-memory pinning cuts initialization cost (HiPC'22, Best Paper), accumulating snapshots before compressing them raises compression throughput (HiPC'23), and GPUs on a dense node share their spare memory (MASCOTS'21).

<div class="brief-papers">
{% bibliography --query @*[area=hpc] --template brief --group_by none %}
</div>

## Looking ahead

Each system above manages one kind of state for one kind of workload. The goal is a generalized and extensible state runtime: workloads declare the semantics of their state once, and the runtime manages it on a graph of tiers that extends from one node to a facility.

- **One object model for application state.** Each piece of state declares when it is immutable, how long it lives and how often it is reused, whether it can be recomputed and at what cost, and what its copies must preserve. A scheduler then arbitrates bandwidth and capacity among checkpoints, offloaded state, KV caches and agent memory, and chooses between keeping state and recomputing it.
- **Scaling the graph out.** GPUs now read and write storage directly, exchange data with remote GPUs and share pooled memory over CXL. Placement extends from one node to the cluster: a GPU short of memory borrows from a peer on another node, and chunk sizes and paths are chosen online from measured models of the links.
- **Resilience, elasticity and power as properties of the runtime.** When state is managed, a job can shrink, pause, move and recover without restarting. This includes recovery without rollback, in which only state that cannot be regenerated is persisted, and training and serving that adapt to power caps.

## Software

- **DataStates-LLM**: [code](https://github.com/DataStates/datastates-llm), [DeepSpeed pull request #7166](https://github.com/deepspeedai/DeepSpeed/pull/7166) and [DeepSpeed tutorial](https://www.deepspeed.ai/tutorials/datastates-async-checkpointing/).
- **MLP-Offload**: [code](https://github.com/DataStates/artifacts/tree/main/MLP-Offload).
- **Deep Optimizer States**: [code](https://github.com/DataStates/artifacts/tree/main/deep-optimizer-states).
- **VELOC, GPU version**: built on the open-source [VELOC](https://github.com/ECP-VeloC/Veloc) library. The GPU version has gated access because of funding mandates.

## Projects

- **Dispatchable Data Centers** (DOE Genesis Mission, selected July 2026). I work on the research direction on I/O management and malleability.
- **Scientific Data Management and Visualization to Advance AI for Science** (DOE ASCR, Argonne). I lead the design, architecture, and development of the caching and asynchronous I/O pipelines for memory that AI agents share and reuse.
- **Multi-GPU Memory Management for Collaborative Data Caching** (Argonne JLSE testbed). Project lead; runtimes that let GPUs pool spare memory, evaluated on NVIDIA, AMD and Intel GPUs.
