Once the scheduler has allocated resources to the session and the launcher has mapped the application processes in the job to their respective node/cpuset locations, the launcher is ready to send its launch message to the backend daemons. This typically includes information about the job itself along with the map as to which ranks each daemon is to launch. However, prior to sending that message, the launcher should pass the job map to the `PMIx_server_setup_application` API. This allows vendor plugins to utilize their knowledge of the system topology to provide their own job- and rank-specific data. Examples of available returned data include (subject to vendor plugin support):

* relative device distances for each process to each local resource (e.g., NICs and GPUs) to assist in device selection, optimized communication path selection, and workload balancing across the job. Depending upon the vendor plugin, this usually requires that the job map include cpuset assignments for each rank.

* endpoint assignments for each process and each NIC available to that process 

* network security keys for communication between the application processes in the job

* GPU bindings for each process, indicating which GPUs each process is allowed to utilize.

* forwarded environment variables, including the ability to set those variables to something other than what is in the launcher's local environment.

The launcher can control the information to be returned via attributes passed to the `PMIx_server_setup_application` function:

* `PMIX_SETUP_APP_ENVARS`: request that envars be included in the returned data
* `PMIX_SETUP_APP_NONENVARS`: request that non-envar data be included
* `PMIX_SETUP_APP_ALL`: request that everything available be provided (default).
* `PMIX_ALLOC_FABRIC_ENDPTS`: request that process endpoint assignments be included
* `PMIX_ALLOC_FABRIC_SEC_KEY`: request that a network security key be allocated to this job

Data is returned as an array of `pmix_info_t` structures that the launcher can include in its launch message. Upon receipt, backend daemons should separate out the application setup data and deliver it to their local PMIx library via the `PMIx_server_setup_local_support` API. 