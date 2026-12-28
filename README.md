# OpenMP Performance Analysis

> Four parallel programs in C that explore how OpenMP code scales and what limits it.

## Results

| Program | 1 thread (s) | 32 threads (s) | Speedup |
|---|---|---|---|
| Estimating π | 9.802 | 0.3109 | 31.5× |
| Numerical integration | 6.304 | 0.2017 | 31.3× |
| Matrix multiplication | 0.4864 | 0.01666 | 29.2× |

Giving each thread its own histogram removed false sharing and cut the time on 8 threads from 2.149 s to 0.0675 s, about **32× faster**.

Scaling is close to linear up to 32 threads, then levels off. The full analysis is in the [report](a1_12.pdf).

## Overview

Each program looks at a different part of shared-memory parallelism: independent work, reductions, cache contention and memory access patterns.

## Features

- **`pi`:** Monte Carlo estimate of π
- **`integral`:** Monte Carlo integration
- **`sharing`:** histogram that avoids false sharing by using a local copy per thread
- **`rmm`:** Reducing Matrix Multiplication with loop tiling and unrolling

## Tech Stack

C, OpenMP, Make, Slurm

## How to Run

You need GCC with OpenMP support. On macOS, use GCC from Homebrew, because Apple's default compiler doesn't include OpenMP.

```bash
git clone https://github.com/nehachak1/OpenMP-Parallel-Computing-Performance-Analysis.git
cd OpenMP-Parallel-Computing-Performance-Analysis
make clean
make all

./pi 4 10000000                 # threads, samples
./integral 4 10000000 5 9       # threads, samples, interval
./sharing 4 10000000 32         # threads, samples, buckets
./rmm 4 1024 1024 1024 0        # threads, M, N, K, debug
```

`execute.sh` is the Slurm script used on the EPFL cluster.

## Project Structure

```text
├── pi.c
├── integral.c, function.c
├── sharing.c
├── rmm.c
├── utility.h
├── Makefile
├── execute.sh      Slurm job script
└── a1_12.pdf       report
```

## Team

- Neha Chakraborty
- Guillaume Marie Lepin

## Course Context

Built for **CS-302 Parallelism and Concurrency** at EPFL.
