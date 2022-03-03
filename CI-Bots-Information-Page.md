All PRs are tested before they can be merged. Sometimes it is necessary to 're-trigger' CI testing on a PR due to, for example, a network issue. To re-trigger a specific CI test or group of CI tests add a comment to your PR with one of the following strings (prefixed with `bot:`). The CI bots watch the comments and look for these strings to trigger testing. Some testing might be delayed due to the load on the CI servers.

* Trigger a GitHub Action: [See This Page](https://docs.github.com/en/actions/managing-workflow-runs/re-running-workflows-and-jobs)
* Trigger all CI: `bot:retest`
* Trigger all Mellanox CI: `bot:mellanox:retest`
* Trigger all IBM CI: `bot:ibm:retest` (see section below for fine tuning)
* Trigger LANL CI: `bot:lanl:retest`

## GitHub Action CI Tests

#### Cross Version Triggers

The cross-version tests are run using a docker container. The source for that container is maintained [here](https://github.com/openpmix/pmix-tests/tree/master/crossversion/support) and the container is hosted on [Docker Hub](https://hub.docker.com/r/jjhursey/pmix-xver-tester). Instructions are provided to help you reproduce any errors.

 * To trigger a GitHub Action: [See This Page](https://docs.github.com/en/actions/managing-workflow-runs/re-running-workflows-and-jobs)


## IBM CI Triggers

#### IBM CI Compile Triggers

 * **IBM CI (GNU)**: `bot:ibm:gnu:retest`
   - Retest GNU compiler
   - Compile only. No run.
 * **IBM CI (XL)**: `bot:ibm:xl:retest`
   - Retest IBM XL compiler
   - Compile only. No run.
 * **IBM CI (PGI)**: `bot:ibm:pgi:retest`
   - Retest PGI compiler
   - Compile only. No run.
 * **IBM CI (Open MPI GNU CI)**: `bot:ibm:ompi:retest`
   - Retest GNU compiler and OpenPMIx - this runs the Open MPI GNU CI with this PR
   - Compile and run test (functional level).
     - Default: 10 nodes (adjustable via `bot:ibm:nodes:#:test`)
   - Scale run - Disabled.
 * **IBM CI (Special Builds)**: `bot:ibm:builds:retest`
   - Test a variety of supported, but not frequently exercised builds.
   - This runs on a single node using the builds from [here](https://github.com/openpmix/pmix-tests/tree/master/ci-builds)

#### IBM CI Scale Testing Triggers

 * **IBM CI (PRRTE)**: `bot:ibm:prrte:retest` / `bot:ibm:scale:retest`
   - Retest GNU compiler and PRRTE
   - Compile and run test (functional level).
   - Scale run option available
   - Defaults noted below.

Adjustment triggers for scale testing. Notice that they end with `:test` and not `:retest`. If you want to specify one of the below it must be in addition to the `bot:ibm:prrte:retest` trigger. For example:
```
bot:ibm:prrte:retest
bot:ibm:nodes:11:test
bot:ibm:scale:42:test
```

 * **Functional Testing**: `bot:ibm:nodes:#:test`
   - Number of "nodes" to use for functional testing.
   - Default: `10` nodes
   - Minmum: `1` node
   - Maximum: `37` nodes
 * **Scale Testing (Default)**: `bot:ibm:scale:test`
   - Enable scale functional testing with default number of "nodes"
   - Default: `64` nodes
 * **Scale Testing (Adjustable)**: `bot:ibm:scale:#:test`
   - Enable scale functional testing with the specified number of "nodes"
   - Default: `0` (disabled)
   - Minmum: `0` nodes (disabled)
     - Special Value of `0` to disable scale testing
   - Maximum: `160` nodes


<!---
NOTE: This was replaced by the GitHub Actions version of these tests
#### IBM CI Cross Version Triggers

The cross-version tests are run using a docker container. The source for that container is maintained [here](https://github.com/jjhursey/pmix-xver-tester) and the container is hosted on [Docker Hub](https://hub.docker.com/r/jjhursey/pmix-xver-tester). Instructions are provided to help you reproduce any errors.

 * **IBM CI (Cross-version: Client)**: `bot:ibm:xver:retest`
   - 1 node test
 * **IBM CI (Cross-version: Tool)**: `bot:ibm:xvertool:retest`
   - 1 node test
 * **IBM CI (Cross-version: make check)**: `bot:ibm:xvercheck:retest`
   - 1 node test
-->
