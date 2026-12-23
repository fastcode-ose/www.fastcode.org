---
sidebar: toc
title: Decades of Hand Tuning, Hours of Agentic Algorithm Engineering
author: Christian Schulz (Heidelberg)
tagline: Tuesday, Jan 12, 2027 11AM ET
zoomreg: https://mit.zoom.us/meeting/register/-rKNU00KRhyvbPNU3OFRMQ
date: 2027-01-12
eleventyComputed:
  eleventyNavigation:
    parent: Fastcode Seminar
    key: Christian Schulz on Agentic Algorithm Engineering
    order: 85
tags:
  seminar
---

## Abstract

The fastest codes for fundamental problems are the product of
years of manual algorithm engineering. We present agentic algorithm
engineering (AAE), in which an autonomous LLM agent runs the algorithm
engineering cycle on an existing code base: it forms falsifiable
hypotheses, implements them, benchmarks them under correctness
assertions, and keeps or discards each change. Our AAE skill delivers a
report with one patch per accepted change, so that each can be reviewed
and merged individually. At 32 threads, the agent makes our parallel
minimum cut solver VieCut 21x faster than the original at the same
thread count; Hochbaum's pseudoflow maximum flow code becomes 3.7x
faster (geometric means). On state-of-the-art codes for problems from
sorting to graph partitioning, mean speedups range from 1.2 to 3.6. The
skill is easy to use and available on GitHub, so performance
improvements to your own code are (almost) free.

## Bio

Christian Schulz is a full professor of computer science at
Heidelberg University and an Amazon Scholar; from April 2027, he will
hold the chair of Parallel Computing & Scalable Algorithm Engineering at
TU Wien. He received his Ph.D. from Karlsruhe Institute of Technology in
2013 and his habilitation from the University of Vienna in 2019. His
research focuses on engineering scalable graph algorithms and
high-performance solvers for NP-hard problems, released as open-source
software such as KaHIP, KaMIS, and VieCut. His work has received the
Heinz Billing Prize and best paper awards at IPDPS, IEEE CLUSTER, and SEA.