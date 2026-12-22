---
title: "Exposing RDMA Read Reordering on x86: An Empirical Litmus Test"
collection: publications
permalink: /publications/2026-rdma-read-reordering
excerpt: ''
date: 2026-07-12
venue: "ICTON 2026: 26th International Conference on Transparent Optical Networks"
paperurl: 'https://ieeexplore.ieee.org/abstract/document/11705358/'
authors: Alla Lenchner, Haggai Eran, J.J. Vegas Olmos, Stefan Schmid
---

RDMA memory ordering depends on interactions between network adapters, PCIe,
and the host memory system, so while specifications allow certain operation reorderings
they do not always manifest in practice.
This paper demonstrates read-after-read reordering on real x86 hardware
through an empirical litmus test, confirming an outcome predicted by formal
RDMA models. The experiments identify hardware conditions that make this
behavior observable and help connect [formal semantics](/publications/2024-rdma-tso) with practical
correctness concerns for RDMA applications.
