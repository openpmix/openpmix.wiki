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

 * `bot:ibm:retest` : Basic testing
   - Triggers a parallel build with the following configurations:
     - GNU Compiler on 5 nodes (adjustable via `bot:ibm:nodes:#:test`)
     - XL Compiler on 3 nodes
     - PGI Compiler on 3 nodes
 * `bot:ibm:nodes:#:test` : Increase the number of nodes used for GNU Compiler test
   - Must also specify `bot:ibm:retest`
   - Default: `5` nodes
   - Minmum: `1` node
   - Maximum: `128` nodes
 * `bot:ibm:ppn:#:test` : Define the number of processes-per-node to use during testing
   - Must also specify `bot:ibm:retest`
   - Default: `4`
   - Minmum: `1`
   - Maximum: `20`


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
