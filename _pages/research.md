---
layout: page
permalink: /research/
title: Research
description: Distributed runtimes that manage state and memory for AI and HPC workloads.
nav: true
nav_order: 1
---

**Large-scale AI and HPC applications are memory-constrained: they produce more state than their accelerators can hold.** State here means everything an application produces as it runs, intermediate or final (optimizer state and checkpoints, key-value (KV) caches, agent memory, simulation snapshots), as distinct from its input data. The result is the memory walls and I/O bottlenecks that now limit how large a model a cluster can train, how many users it can serve and how often a simulation can checkpoint. Managing this state means deciding where each piece lives, when it moves and in what form.

**Our work closes a loop of knowledge, decisions, and feedback across applications, runtimes, and the memory and storage hierarchy.** Applications know when state will change and when it will be read again. Hardware knows which links are saturated and where memory is spare. The runtime takes the first as hints and the second as feedback, and turns both into I/O decisions, so applications run on the memory and storage a cluster already has.

{% include research/stack.liquid %}

These runtimes live inside production frameworks (DeepSpeed, PyTorch and vLLM), are evaluated on leadership-class machines and are released as open source.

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

**One NVMe drive serves every KV-cache retrieval while the parallel file system sits idle, which allows retrieval at their combined bandwidth.** KVStream keeps each chunk of a reused prefix on every tier and lets each tier claim the next unread chunks once it is free. It gives up to 1.49× higher offline throughput than LMCache and up to 6.1× lower mean time to first token under bursty arrivals (arXiv preprint).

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

## Software

- **DataStates-LLM**: [code](https://github.com/DataStates/datastates-llm), [DeepSpeed pull request #7166](https://github.com/deepspeedai/DeepSpeed/pull/7166) and [DeepSpeed tutorial](https://www.deepspeed.ai/tutorials/datastates-async-checkpointing/).
- **MLP-Offload**: [code](https://github.com/DataStates/artifacts/tree/main/MLP-Offload).
- **Deep Optimizer States**: [code](https://github.com/DataStates/artifacts/tree/main/deep-optimizer-states).
- **VELOC, GPU version**: built on the open-source [VELOC](https://github.com/ECP-VeloC/Veloc) library. The GPU version has gated access because of funding mandates.

## Projects

- **Dispatchable Data Centers** (DOE Genesis Mission, selected July 2026). I work on the malleability research direction.
- **Scientific Data Management and Visualization to Advance AI for Science** (DOE ASCR, Argonne). I lead the design, architecture, and development of the caching and asynchronous I/O pipelines for memory that AI agents share and reuse.
- **Multi-GPU Memory Management for Collaborative Data Caching** (Argonne JLSE testbed). Project lead; runtimes that let GPUs pool spare memory, evaluated on NVIDIA, AMD and Intel GPUs.
