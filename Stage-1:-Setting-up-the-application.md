Once the scheduler has allocated resources to the session and the launcher has mapped the application processes in the job, the launcher is ready to send its launch message to the backend daemons. This typically information as to which ranks each daemon is to launch. However, prior to sending that message, the launcher should pass the job map to the `PMIx_server_setup_application` API. This allows vendor plugins to utilize their knowledge of the system topology to provide their own job- and rank-specific data. Examples of available returned data include:

* relative device distances for each process to each local resource (e.g., NICs and GPUs) to assist in device selection, optimized communication path selection, and workload balancing across the job. Depending upon the vendor plugin, this usually requires that the job map include cpuset assignments for each rank.

* endpoint assignments for each process and each NIC available to that process. If the vendor plugin supports it, the PMIx library ZZZ.The launcher controls which data is to be returned by means of the 

* network security keys.

* GPU bindings.

* forwarded environment variables. includes ability to set those variables to something other than what is in the launcher's local environment.

launcher can control the information to be returned:

* request that _only_ envars be included in the returned data
* that all non-envar data be included
* everything available be provided (default).
* endpoint data be included
* network security key be allocated

Data is returned as a "blob" that the launcher can include in its launch message. 