All PRs are tested before they can be merged. Sometimes it is necessary to 're-trigger' CI testing on a PR due to, for example, a network issue. To re-trigger a specific CI test or group of CI tests add a comment to your PR with one of the following strings (prefixed with `bot:`). The CI bots watch the comments and look for these strings to trigger testing. Some testing might be delayed due to the load on the CI servers.

* Trigger all CI: `bot:retest`
* Trigger all Mellanox CI: `bot:mellanox:retest`
* Trigger all IBM CI: `bot:ibm:retest`
  - **IBM CI (GNU Compiler)**: `bot:ibm:gnu:retest`
  - **IBM CI (XL Compiler)**: `bot:ibm:xl:retest`
  - **IBM CI (PGI Compiler)**: `bot:ibm:pgi:retest`
  - **IBM CI (Cross-version)**: `bot:ibm:xver:retest`
  - **IBM CI (Cross-version: Tool)**: `bot:ibm:xvertool:retest`
  - **IBM CI (Cross-version: make check)**: `bot:ibm:xvercheck:retest`


