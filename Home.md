## BullFrog: Online Schema Evolution via Lazy Evaluation

> This repository contains an experimental prototype of the system, which is not suitable for use in production.

## Overview

**BullFrog** is a system that performs immediate schema migration in a single step, without advanced warning or time to prepare, including backwards-incompatible migrations. It implements *concurrency control algorithms* and *data structures* to enable concurrent processing of schema migration operations with post-migration transactions, while ensuring *exactly-once* migration of all old data into the physical layout required by the new schema. 

BullFrog is an open source extension to PostgreSQL. Experiments using this prototype over a TPC-C based workload (supplemented to include schema migrations) show that BullFrog can achieve *zero-downtime* migration to non-trivial new schemas with *near-invisible* impact on transaction throughput and latency.
  
## Quick Start

- [Table Split Migration](https://github.com/DSLAM-UMD/BullFrog/wiki/1.-Table-Split-Migration)
- [Aggregate Migration](https://github.com/DSLAM-UMD/BullFrog/wiki/2.-Aggregate-Migration)
- [Join Migration](https://github.com/DSLAM-UMD/BullFrog/wiki/3.-Join-Migration)

## Baseline 

We experimentally evaluate the lazy migration algorithms of bullfrog and compare their performance under various configurations against two baselines. 

- [Eager Migration](https://github.com/DSLAM-UMD/BullFrog/wiki/6.-Eager-Migration)
- [Multi-step Migration](https://github.com/DSLAM-UMD/BullFrog/wiki/7.-Multi-Step-Migration)