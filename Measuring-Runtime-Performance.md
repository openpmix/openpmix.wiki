This page describes a methodology for benchmarking PMIx launch performance. It will be updated regularly with examples and notes on best practices for benchmarking PMIx based application launch and projecting to exascale+ systems.

Some dimensions of analysis:
* Node scaling
* PPN (Processes-per-node) scaling
* Memory footprint

## Current versions tested

* PMIx Version: 2.1.0 release (or 2.1.x branch HEAD)
* Open MPI Version: v3.1.x branch (DVM launch)

### How to launch the ORTE DVM

The ORTE DVM (Distributed Virtual Machine) launches a persistent daemon on each compute node. Once the persistent daemons are established then applications can be launched without incurring the overhead of daemon startup. This emulates a direct launch mode for Open MPI

_TODO: Ralph_


## Test Programs

Four types of applications:
1. `/bin/true` : Baseline launch performance
1. `pmix_init_finalize` : PMIx_Init/PMIx_Finalize (should be really fast)
1. `mpi_init_finalize` : MPI_Init/MPI_Finalize (need a PML/BTL that supports async modex)
1. `pmix_perf` : Microbenchmark for PMIx operations (e.g., put, get, fence, commit), also gathers memory consumption information

### How to test with `/bin/true`

_TODO: Josh_

### How to test with `pmix_init_finalize`

_TODO: Josh_

### How to test with `mpi_init_finalize`

_TODO: Josh_

### How to test with `pmix_perf`

_TODO: Artem_

