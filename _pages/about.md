---
layout: about
title: About
permalink: /
subtitle: Postdoctoral Appointee, <a href="https://www.anl.gov/mcs">Mathematics and Computer Science Division</a>, Argonne National Laboratory

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Argonne National Laboratory</p>
    <p>9700 S Cass Avenue</p>
    <p>Lemont, IL 60439, USA</p>

# Set to false to hide the job-market note at the top of the page.
on_job_market: true

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 6 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false # turn on once the first blog post is published
  scrollable: true
  limit: 3
---

{% if page.on_job_market %}

<div class="market-note" markdown="1">
**On the academic and industry job market for 2027.** Read about [my research]({{ '/research/' | relative_url }}).
</div>
{% endif %}

I build **systems for AI and HPC**. Large-scale training, inference, agents and scientific simulations are memory-constrained: they produce more _state_ than their accelerators can hold, from optimizer state and checkpoints to key-value (KV) caches, agent memory and simulation snapshots. I design distributed runtimes that manage this state across GPU memory, host DRAM, CXL memory, NVMe and parallel file systems, deciding when each piece moves, where it lives, in what form and which processor computes on it.

Our systems are evaluated at scale on leadership computing facilities, and our checkpointing engine is [merged into DeepSpeed](https://www.deepspeed.ai/tutorials/datastates-async-checkpointing/). They break the GPU memory wall for training, inference, and checkpointing of large transformer models, using throughput- and latency-aware scheduling and adaptive multi-level offloading. I am particularly interested in asynchronous, cache-aware scheduling and data movement that make hybrid CPU-GPU execution efficient for models with hundreds of billions of parameters. More broadly, my work covers I/O performance for HPC and AI workloads, including GPU-accelerated multi-level checkpoint caching and prefetching for scientific simulations, parallelism strategies for distributed training, and data compression pipelines. Our recent work extends these ideas to memory for long-running AI agents.

I received my PhD from the [Rochester Institute of Technology](https://www.rit.edu/computing/) in 2024, advised by [M. Mustafa Rafique](https://cs.rit.edu/~mrafique/) and [Bogdan Nicolae](https://www.bnicolae.net/) (Argonne). This research has been recognized with the Argonne Outstanding Postdoctoral Performance Award, an ACM SIGHPC Doctoral Dissertation Award Honorable Mention, and best paper awards at HPDC and HiPC.

<div class="thrusts">
  <a class="thrust" href="{{ '/research/' | relative_url }}#training"><b>Training</b><span>Checkpoint and offload the state of models that do not fit in GPU memory.</span></a>
  <a class="thrust" href="{{ '/research/' | relative_url }}#inference"><b>Inference serving</b><span>Store, move and schedule KV caches across many concurrent requests.</span></a>
  <a class="thrust" href="{{ '/research/' | relative_url }}#agents"><b>Agents</b><span>Give long-running agents memory that persists and can be shared.</span></a>
  <a class="thrust" href="{{ '/research/' | relative_url }}#hpc"><b>HPC simulations</b><span>Cache, prefetch and compress state that simulations save every few milliseconds.</span></a>
</div>

## Honors

<ul class="honors-list">
  <li><span class="yr">2026</span><span>Argonne Outstanding Postdoctoral Performance Award</span></li>
  <li><span class="yr">2026</span><span>IEEE eScience Best Student Paper Award</span></li>
  <li><span class="yr">2025</span><span>ACM SIGHPC Doctoral Dissertation Award, Honorable Mention</span></li>
  <li><span class="yr">2025</span><span>Best Paper Runner-Up, HPAI4S Workshop at IEEE IPDPS</span></li>
  <li><span class="yr">2024</span><span>ACM HPDC Best Paper Award</span></li>
  <li><span class="yr">2024</span><span>Outstanding Graduate Student Award, RIT</span></li>
  <li><span class="yr">2023</span><span>ACM HPDC Best Poster Award</span></li>
  <li><span class="yr">2022</span><span>IEEE/ACM HiPC Best Paper Award</span></li>
</ul>
