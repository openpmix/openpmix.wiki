<h1 id="rfc0001">RFC0001</h1>
<p>Amended and extended by <a href="https://github.com/pmix/RFCs/blob/master/RFC0010.md">RFC0010: Extension of Tool Interaction Support</a></p>
<h2 id="title">Title</h2>
<p>Provide a mechanism by which tools can interact with a local PMIx server that has opted to accept such connections.</p>
<h2 id="abstract">Abstract</h2>
<p>Tools may want to connect to PMIx to query the resource manager for information such as job status and system state, or to request that jobs be spawned or an allocation be created. This RFC proposes a method by which a PMIx server can declare itself available for such services, and a tool can rendezvous with that server to initiate the interaction.</p>
<p><em>NOTE: The host resource manager is responsible for validating the tool's connection request, and ensuring proper authorizations for tool requests.</em></p>
<h2 id="labels">Labels</h2>
<p>[EXTENSION]</p>
<h2 id="action">Action</h2>
<p>[APPROVED]</p>
<h2 id="copyright-notice">Copyright Notice</h2>
<p>Copyright (c) 2016 Intel, Inc. All rights reserved. Copyright (c) 2016 IBM Corporation. All rights reserved.</p>
<p>This document is subject to all provisions relating to code contributions to the PMIx community as defined in the community's <a href="https://github.com/pmix/RFCs/tree/master/LICENSE">LICENSE</a> file. Code Components extracted from this document must include the License text as described in that file.</p>
<h2 id="description">Description</h2>
<p>The primary purpose of PMIx is to provide a mechanism by which applications can interact with their host resource manager (RM). However, there are times when non-application processes (e.g., command-line tools) may also wish to communicate with the host RM. Historically, such tools were custom-written for each specific RM due to the customized and/or proprietary nature of the RM interfaces.</p>
<p>The advent of PMIx offers the possibility for creating portable tools capable of querying multiple RMs without modification. Possible use-cases include:</p>
<ul>
<li><p>querying the status of scheduling queues, estimated allocation time for various resource options</p></li>
<li><p>job submission and allocation requests</p></li>
<li><p>querying of job status for executing applications</p></li>
</ul>
<p>The key to supporting such uses lies in providing a mechanism by which a tool can connect to a local PMIx server. Application processes are able to connect because their local RM daemon provides them with the necessary contact information upon execution. A command-line tool, however, isn't spawned by the RM daemon, and therefore lacks the information required for rendezvous with the PMIx server.</p>
<p>This RFC involves two extensions to the code base:</p>
<ul>
<li><strong>Extended by <a href="https://github.com/pmix/RFCs/blob/master/RFC0010.md">RFC0010</a></strong> addition of a rendezvous mechanism for tools to connect to a local PMIx server. The host RM can direct the local PMIx server to accept tool connections by providing the <em>PMIX_SERVER_TOOL_SUPPORT</em> info key to the PMIx_server_init function call. This directs the PMIx server to establish a separate Unix domain socket for tool connections, using a well-known file name of pmix.<hostname>.tool.<pid> placed in the temporary directory location as specified by either the TEMPDIR, TEMP, and TMP environmental variables.</li>
</ul>
<p>When a tool calls <em>PMIx_tool_init</em>, the PMIx library will search the temporary directory for files matching the defined name template. If only one file is found, then the tool uses that as the rendezvous point and initiates the connection. If multiple files are found, either due to the presence of multiple PMIx servers or stale files, then the PMIx library will return an error as it cannot determine which server to use without further input from the caller. Callers can stipulate the server by providing the pid of the target server using the <em>PMIX_SERVER_PIDINFO</em> key in the call to init.</p>
<p>Once the connection has been made, the tool has access to all the PMIx client interfaces, subject to constraints imposed by the host RM.</p>
<ul>
<li><strong>Amended by <a href="https://github.com/pmix/RFCs/blob/master/RFC0010.md">RFC0010</a></strong> addition of a <em>PMIx_Query_info</em> API by which the caller can request system-level information from the host RM. Note that the host RM itself may not have all the information being requested - e.g., the fabric manager may need to be consulted regarding fabric-related requests. However, all requests for information are relayed to the host RM for handling.</li>
</ul>
<p>The query API is not expected to be used for retrieving information that was published via either the <em>PMIx_Put</em> or <em>PMIx_Publish</em> functions. Instead, the new API targets information that relates to the overall system vs any specific allocation or application. Examples include:</p>
<ul>
<li><em>PMIX_QUERY_NAMESPACES</em> - retrieve a comma-delimited list of nspaces for all currently executing jobs</li>
<li><em>PMIX_QUERY_JOB_STATUS</em> - retrieve the status of the specified currently executing job</li>
<li>_PMIX_QUERY_QUEUE_LIST - retrieve a comma-delimited list of scheduler queues</li>
<li><em>PMIX_QUERY_QUEUE_STATUS</em> - retrieve the status of the specified scheduler queue</li>
</ul>
<p>Requests for specified information require the use of the <em>pmix_info_array_t</em> entry in the <em>pmix_info_t</em> object. For example, a request to retrieve the status of a specified list of executing jobs might look like the following:</p>
<pre><code>
pmix_info_t info, *array; size_t n;

PMIX_INFO_CONSTRUCT(&info);
(void)strncpy(info.key, PMIX_QUERY_JOB_STATUS, PMIX_MAX_KEYLEN);
info.value.type = PMIX_INFO_ARRAY; // now create the array we will use to pass the jobs we want to know about
array = &info.value.data.array;
PMIX_INFO_CREATE(array->array, 3);
array->size = 3;
for (n=0; n < 3; n++) {
    (void)strncpy(array->array[n].key, <nspace-of-job>, PMIX_MAX_KEYLEN);
}
PMIx_Query_info(&info, 1);
</code></pre>
<p>The PMIx server will pass this request to the host RM, which will parse the input and provide the status of each given job in the corresponding <em>pmix_value_t</em> field in that job's array element.</p>
<p>NOTE: The host resource manager is responsible for validating the tool's connection request, and ensuring proper authorizations for tool requests. The PMIx server library will provide the host RM with the effective UID and GID of the tool process as reported by standard system queries of the socket (e.g., using getpeereid).</p>
<h2 id="protoype-implementation">Protoype Implementation</h2>
<p>The PMIx library implementation is covered in the <a href="https://github.com/pmix/master/pull/68">Tool Connection to PMIx Server</a> pull request. The prototype has been tested against Open MPI as referenced in the <a href="https://github.com/open-mpi/ompi/pull/1801">Add support for PMIx tool connections and queries</a> pull request.</p>
<h2 id="authors">Author(s)</h2>
<p>Ralph H. Castain<br />Intel, Inc.<br />Github: rhc54</p>
<p>Austen Lauria<br />IBM Corporation<br />Github: austenlauria</p>
