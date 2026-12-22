---
title: "FlexDriver: A Network Driver for Your Accelerator"
collection: publications
permalink: /publications/2026-flexdriver
excerpt: ''
date: 2026-08-13
venue: "ACM Transactions on Computer Systems, Vol. 44, Issue 3, Article 19"
paperurl: 'https://dl.acm.org/doi/full/10.1145/3822399'
authors: Haggai Eran, Dimitris Syrivelis, Maxim Fudim, Gabi Malka, Gal Shalom, Noam Cohen, Amit Hermony, Dotan Levi, Liran Liss, Paraskevas Bakopoulos, Elad Mentovich, Mark Silberstein
---

This is the journal version of our [ASPLOS 2022 paper](/publications/2022-flexdriver).

FlexDriver enables hardware accelerators such as FPGAs to drive commodity NICs directly,
using offloads such as RDMA and virtualization without CPU mediation. Its
hardware driver reduces NIC control structure storage by 5×, while
reaching near line-rate throughput. The journal version presents
FPGA prototypes on NVIDIA Innova-2 and an IBM OpenCAPI FPGA with ConnectX-6 Dx, and
extends the evaluation to fine-grained memory disaggregation alongside
networking acceleration use cases.
