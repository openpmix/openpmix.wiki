This page describes a methodology for benchmarking PMIx launch performance. It will be updated regularly with examples and notes on best practices for benchmarking PMIx based application launch and projecting to exascale+ systems.

Some dimensions of analysis:
* Node scaling
* PPN (Processes-per-node) scaling
* Memory footprint

## Current versions tested

* PMIx Version: 2.1.0 release (or 2.1.x branch HEAD)
* Open MPI Version: v3.1.x branch (DVM launch)
* [PMIx Reference Server](https://github.com/pmix/pmix-reference-server): master, includes PMIx v3.0alpha

### How to test the "direct launch" mode
In the direct-launch use-case, the underlying resource manager (RM) or RTE is directly responsible for launching all processes – i.e., there is no intermediate launcher such as mpiexec. The user invokes a tool (typically on a non-compute, or “head”, node) that connects to a system-level PMIx server hosted by the RM/RTE, constructs a PMIx_Spawn command, and communicates that command to the server.

The system-level PMIx server “uplifts” the spawn request to its host RM daemon for processing. The RM subsequently initiates the launch process, sending the application launch command to its daemons on the allocated nodes, which then start their local client processes.

#### How to launch the ORTE DVM

The ORTE DVM (Distributed Virtual Machine) launches a persistent daemon on each compute node. Once the persistent daemons are established, applications can be launched without incurring the overhead of daemon startup. This emulates a direct launch mode in a PMIx-enabled RM environment.

_TODO: Ralph_

#### How to launch the PMIx Reference Server

Similarly, the PMIx Reference Server (PRSVR) establishes a DVM at startup across the given allocation. In fact, the ORTE DVM and PRSVR are essentially the same code - thus, their command line options and startup procedures are identical.

_TODO: Ralph_

#### Running applications with the DVM or Reference Server

Use the `prun` command to start applications.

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

### How to test with the `scaling.pl` script

_TODO: Ralph_
