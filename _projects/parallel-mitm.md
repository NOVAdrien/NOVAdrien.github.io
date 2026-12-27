---
layout: page
title: "Parallel meet-in-the-middle search"
description: Hybrid MPI/OpenMP search, 129× faster on 50 nodes.
importance: 1
category: engineering
stack: [C, MPI, OpenMP]
github: https://github.com/NOVAdrien/HPC-Project
---

_High-Performance Computing, Polytech Sorbonne, December 2025 to January 2026_

**Problem.** A meet-in-the-middle key search needs a very large hash table, so both memory and communication limit how far it scales.

**What we did**

- Co-developed a hybrid MPI/OpenMP implementation that shards the hash table across MPI ranks and validates candidates in parallel with OpenMP.
- Limited peak memory by processing the key space in fixed-size blocks and probing each batch right after it is exchanged.

**Result.** On 50 Grid'5000 nodes, we measured a **129× speedup** over the sequential baseline at n = 28, and solved an n = 38 instance in 439 seconds.

**Links:** [code on GitHub](https://github.com/NOVAdrien/HPC-Project)
