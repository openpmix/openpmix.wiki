<h1 id="rfc0017">RFC0017</h1>
<p>Summary of RFC impacts:</p>
<ul>
<li>imposes new requirements on implementations each time PMIx_Init is called</li>
<li>always inspect any provided info array to see if model-related directives have been provided</li>
<li>generate the corresponding event should those model-related directives be present</li>
<li><p>conflicting directives (i.e., duplicate keys that contain different values) shall result in return of an error. Duplicate keys that contain the same value shall be ignored.</p></li>
<li><p>adds several new attributes and status codes</p></li>
</ul>
<h2 id="title">Title</h2>
<p>Coordination Across Programming Models (OpenMP/MPI)</p>
<h2 id="abstract">Abstract</h2>
<p>Hybrid applications (i.e., applications that utilize more than one programming model, such as an MPI application that also uses OpenMP) are growing in popularity, especially as chips with increasingly large numbers of cores and processors proliferate. This RFC offers a potential solution to the problem by providing a pathway for programming models to coordinate their actions.</p>
<h2 id="labels">Labels</h2>
<p>[EXTENSION]</p>
<h2 id="action">Action</h2>
<p>[ACCEPTED]</p>
<h2 id="copyright-notice">Copyright Notice</h2>
<p>Copyright 2017-2018 Intel, Inc. All rights reserved</p>
<p>This document is subject to all provisions relating to code contributions to the PMIx community as defined in the community's <a href="https://github.com/pmix/RFCs/tree/master/LICENSE">LICENSE</a> file. Code Components extracted from this document must include the License text as described in that file.</p>
<h2 id="description">Description</h2>
<p>Hybrid applications (i.e., applications that utilize more than one programming model, such as an MPI application that also uses OpenMP) are growing in popularity, especially as chips with increasingly large numbers of cores and processors proliferate. Unfortunately, the various models currently operate under the assumption that they alone control execution. This leads to conflicts in hybrid applications - for example, when each model attempts to independently bind a thread to a different location.</p>
<p>This RFC offers a potential solution to the problem by providing a pathway for programming models to coordinate their actions. As defined by the PMIx OpenMP/MPI working group, the general objectives of this effort are to:</p>
<ul>
<li><p>provide a mechanism by which each library can determine that the other library is in operation. It was noted that OpenMP is looking for envars to indicate that MPI is active, but this isn't terribly reliable as MPI envars change over time and with releases. Also, the fact that an envar is present doesn't mean that MPI_Init was called since RMs routinely set envars &quot;just in case&quot; the application needs them.</p></li>
<li><p>allow libraries to share knowledge of each other's resources and intended resource utilization. For example, OMP would benefit from knowing if the MPI layer is using pthreads. Likewise, the MPI layer might be able to take advantage of the OMP worker thread pool if it knew it existed</p></li>
<li><p>give users the ability to experiment as the community really doesn't know the &quot;best practices&quot; for hybrid applications at this point. We shouldn't design interfaces that are rigid to current practices as these may not prove to be the best long-term.</p></li>
</ul>
<p>This approach requires, of course, that each programming model call PMIx_Init in order to access the PMIx support functions. For the purposes of the remainder of the discussion in this RFC, it is assumed that each programming model will in fact call PMIx_Init to ensure that the PMIx support is available. Multiple calls to PMIx_Init from within a single process, including calls from multiple threads, is supported by the PMIx standard and its convenience library - with the only requirement being that the same number of calls be made to PMIx_Finalize prior to termination.</p>
<h4 id="identifying-active-programming-models">Identifying Active Programming Models</h4>
<p>Informing each programming model that another model is actively in use is a little problematic as there is no &quot;standard&quot; method by which programming models initiate themselves. For example, MPI has the standard &quot;MPI_Init&quot; function that must be called to initialize the library - providing a &quot;hook&quot; within that function to notify others that it has been called. However, OpenMP does not have an explicit call to &quot;init&quot; and is instead initialized on first use. The use of envars has similar problems, as explained above, and has therefore been rejected as a potential solution.</p>
<p>Likewise, requiring users to declare their intended programming models prior to execution seemed overly burdensome and unlikely to meet general user acceptance. Indeed, in cases of users executing packaged applications (i.e., applications they did not write themselves), explicit knowledge of the programming models employed by the application may not be available to the user. Thus, a dynamic way of determining the active programming models would be desirable.</p>
<p>Given that the ordering of calls to PMIx_Init between the models is unknowable and the difference in initialization methods, the identification method must allow for some form of asynchronous notification that a programming model has declared itself to be active. We cannot rely on &quot;knowing&quot; that information when a model's library initializes itself. Thus, the following extension is proposed for attributes passed to PMIx_Init:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="co">/* identification attributes */</span>
<span class="ot">#define PMIX_PROGRAMMING_MODEL              &quot;pmix.pgm.model&quot;        </span><span class="co">// (char*) programming model being initialized (e.g., &quot;MPI&quot; or &quot;OpenMP&quot;)</span>
<span class="ot">#define PMIX_MODEL_LIBRARY_NAME             &quot;pmix.mdl.name&quot;         </span><span class="co">// (char*) programming model implementation ID (e.g., &quot;OpenMPI&quot; or &quot;MPICH&quot;)</span>
<span class="ot">#define PMIX_MODEL_LIBRARY_VERSION          &quot;pmix.mdl.vrs&quot;          </span><span class="co">// (char*) programming model version string (e.g., &quot;2.1.1&quot;)</span>
<span class="ot">#define PMIX_THREADING_MODEL                &quot;pmix.threads&quot;          </span><span class="co">// (char*) threading model used (e.g., &quot;pthreads&quot;)</span></code></pre>
<p>In addition, models shall register for a PMIx event that will notify them of initializations by other programming models. Note that PMIx events are cached, and so registrations that are performed after another model has already initialized will still trigger notification. The registration will utilize a new status code specifically defined for this purpose:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="co">/* status codes */</span>
<span class="ot">#define PMIX_MODEL_DECLARED      (PMIX_ERR_OP_BASE - 17)</span></code></pre>
<p>Therefore, an example of the use of this code within a programming model might look like the following:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="ot">#include &lt;pmix.h&gt;</span>

<span class="co">/* this is an event notification function that we explicitly request</span>
<span class="co"> * be called when the PMIX_MODEL_DECLARED notification is issued.</span>
<span class="co"> * We could catch it in the general event notification function and test</span>
<span class="co"> * the status to see if it was PMIX_MODEL_DECLARED, but it often is simpler</span>
<span class="co"> * to declare a use-specific notification callback point. In this case,</span>
<span class="co"> * we are asking to know when another programming model declared itself */</span>
<span class="dt">static</span> <span class="dt">void</span> release_fn(size_t evhdlr_registration_id,
                       pmix_status_t status,
                       <span class="dt">const</span> pmix_proc_t *source,
                       pmix_info_t info[], size_t ninfo,
                       pmix_info_t results[], size_t nresults,
                       pmix_event_notification_cbfunc_fn_t cbfunc,
                       <span class="dt">void</span> *cbdata)
{
    <span class="co">/* tell the event handler state machine that we are the last step */</span>
    <span class="kw">if</span> (NULL != cbfunc) {
        cbfunc(PMIX_EVENT_ACTION_COMPLETE, NULL, <span class="dv">0</span>, NULL, NULL, cbdata);
    }
    <span class="co">/* do whatever we want/need to do to coordinate */</span>
}

<span class="co">/* event handler registration is done asynchronously because it</span>
<span class="co"> * may involve the PMIx server registering with the host RM for</span>
<span class="co"> * external events. So we provide a callback function that returns</span>
<span class="co"> * the status of the request (success or an error), plus a numerical index</span>
<span class="co"> * to the registered event. The index is used later on to deregister</span>
<span class="co"> * an event handler - if we don&#39;t explicitly deregister it, then the</span>
<span class="co"> * PMIx server will do so when it see us exit */</span>
<span class="dt">static</span> <span class="dt">void</span> evhandler_reg_callbk(pmix_status_t status,
                                 size_t evhandler_ref,
                                 <span class="dt">void</span> *cbdata)
{
    <span class="dt">volatile</span> <span class="dt">int</span> *active = (<span class="dt">volatile</span> <span class="dt">int</span>*)cbdata;

    <span class="kw">if</span> (PMIX_SUCCESS != status) {
        fprintf(stderr, <span class="st">&quot;EVENT HANDLER REGISTRATION FAILED WITH STATUS %d, ref=%lu</span><span class="ch">\n</span><span class="st">&quot;</span>,
                status, (<span class="dt">unsigned</span> <span class="dt">long</span>)evhandler_ref);
    }
    *active = status;
}

<span class="dt">int</span> main(<span class="dt">int</span> argc, <span class="dt">char</span> **argv)
{
    pmix_proc_t myproc;
    pmix_status_t rc;
    pmix_info_t *info;
    <span class="dt">char</span> *mymodel = <span class="st">&quot;MPI&quot;</span>;
    <span class="dt">char</span> *mymodelname = <span class="st">&quot;FooMPI&quot;</span>;
    <span class="dt">char</span> *myversion = <span class="st">&quot;1.0.0&quot;</span>;
    <span class="dt">volatile</span> <span class="dt">int</span> active;
    pmix_status_t code = PMIX_MODEL_DECLARED;

    <span class="co">/* setup to declare our programming model */</span>
    PMIX_INFO_CREATE(info, <span class="dv">4</span>);
    PMIX_INFO_LOAD(&amp;info[<span class="dv">0</span>], PMIX_PROGRAMMING_MODEL, mymodel, PMIX_STRING);
    PMIX_INFO_LOAD(&amp;info[<span class="dv">1</span>], PMIX_MODEL_LIBRARY_NAME, mymodelname, PMIX_STRING);
    PMIX_INFO_LOAD(&amp;info[<span class="dv">2</span>], PMIX_MODEL_LIBRARY_VERSION, myversion, PMIX_STRING);
    PMIX_INFO_LOAD(&amp;info[<span class="dv">3</span>], PMIX_THREADING_MODEL, <span class="st">&quot;pthread&quot;</span>, PMIX_STRING);

    <span class="co">/* initialize us */</span>
    <span class="kw">if</span> (PMIX_SUCCESS != (rc = PMIx_Init(&amp;myproc, info, <span class="dv">4</span>))) {
        fprintf(stderr, <span class="st">&quot;Client ns %s rank %d: PMIx_Init failed: %d</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank, rc);
        exit(<span class="dv">0</span>);
    }
    PMIX_INFO_FREE(info, <span class="dv">4</span>);
    fprintf(stderr, <span class="st">&quot;Client ns %s rank %d: Running</span><span class="ch">\n</span><span class="st">&quot;</span>, myproc.nspace, myproc.rank);

    <span class="co">/* register a handler specifically for notifying us if</span>
<span class="co">     * other programming models declare themselves */</span>
    active = -<span class="dv">1</span>;
    PMIx_Register_event_handler(&amp;code, <span class="dv">1</span>, NULL, <span class="dv">0</span>,
                                release_fn, evhandler_reg_callbk, (<span class="dt">void</span>*)&amp;active);
    <span class="kw">while</span> (-<span class="dv">1</span> == active) {
        usleep(<span class="dv">10</span>);
    }
    <span class="kw">if</span> (<span class="dv">0</span> != active) {
        exit(active);
    }

    <span class="co">/* do whatever else */</span>
}</code></pre>
<p>Since the PMIx library is shared within the process, it will therefore be common to both programming libraries. Thus, the calls into PMIx_Init by each programming model will enter the same code space. PMIx implementations are required to support such use-cases, but generally do so strictly via reference count - i.e., after the first call to PMIx_Init, the arguments to subsequent calls are no longer examined. Therefore, this RFC includes a new requirement on PMIx implementations that they:</p>
<ul>
<li>always inspect any provided info array during PMIx_Init to see if model-related directives have been provided, and</li>
<li>generate the corresponding event should those model-related directives be present</li>
</ul>
<p>This does raise an issue, however, that was not addressed in prior PMIx architecture discussions regarding multiple calls to PMIx_Init. Since the question of what to do with arguments to subsequent calls was ignored, the decision of how to resolve conflicting and/or overlapping directives between calls was left open to the implementation. Although there is no ambiguity in the treatment of the specific directives contained in this RFC, the fact that PMIx_Init now requires that the arguments always be inspected raises the question of dealing with the broader issue.</p>
<p>There is no way by which a PMIx implementation can &quot;guess&quot; the choice between conflicting requests. Accordingly, this RFC imposes a new requirement on PMIx implementations that:</p>
<ul>
<li>directives passed to each invocation of PMIx_Init must be cached. Subsequent calls to PMIx_Init must check for conflicting directives (i.e., duplicate keys that contain different values) - these shall result in return of an error. Duplicate keys that contain the same value shall be ignored.</li>
</ul>
<p>Note also that a registered PMIx event handler will be called from within the PMIx progress thread - and <em>not</em> the thread context that originally registered for it.</p>
<h4 id="dynamic-changes">Dynamic Changes</h4>
<p>Programming models can change their characteristics and/or resource requirements on-the-fly. Alerting other active models will be supported via the PMIx event notification system. Appropriate codes that can be used to register for such events will expand over time, but this RFC provides an initial set of codes and attributes for this purpose:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="co">/* status codes */</span>
<span class="ot">#define PMIX_MODEL_RESOURCES                (PMIX_ERR_OP_BASE - 21)     </span><span class="co">// model resource usage has changed</span>
<span class="ot">#define PMIX_OPENMP_PARALLEL_ENTERED        (PMIX_ERR_OP_BASE - 22)     </span><span class="co">// an OpenMP parallel region has been entered</span>
<span class="ot">#define PMIX_OPENMP_PARALLEL_EXITED         (PMIX_ERR_OP_BASE - 23)     </span><span class="co">// an OpenMP parallel region has completed</span>

<span class="co">/* model attributes */</span>
<span class="ot">#define PMIX_MODEL_NUM_THREADS              &quot;pmix.mdl.nthrds&quot;           </span><span class="co">// (uint64_t) number of active threads being used by the model</span>
<span class="ot">#define PMIX_MODEL_NUM_CPUS                 &quot;pmix.mdl.ncpu&quot;             </span><span class="co">// (uint64_t) number of cpus being used by the model</span>
<span class="ot">#define PMIX_MODEL_CPU_TYPE                 &quot;pmix.mdl.cputype&quot;          </span><span class="co">// (char*) granularity - &quot;hwthread&quot;, &quot;core&quot;, etc.</span>
<span class="ot">#define PMIX_MODEL_PHASE_NAME               &quot;pmix.mdl.phase&quot;            </span><span class="co">// (char*) user-assigned name for a phase in the application</span>
                                                                        <span class="co">//         execution - e.g., &quot;cfd reduction&quot;</span>
<span class="ot">#define PMIX_MODEL_PHASE_TYPE               &quot;pmix.mdl.ptype&quot;            </span><span class="co">// (char*) type of phase being executed - e.g., &quot;matrix multiply&quot;</span>
<span class="ot">#define PMIX_MODEL_AFFINITY_POLICY          &quot;pmix.mdl.tap&quot;              </span><span class="co">// (char*) thread affinity policy - e.g.:</span>
                                                                        <span class="co">//           &quot;master&quot; (thread co-located with master thread),</span>
                                                                        <span class="co">//           &quot;close&quot; (thread located on cpu close to master thread)</span>
                                                                        <span class="co">//           &quot;spread&quot; (threads load-balanced across available cpus)</span></code></pre>
<p>Events generated this way can be captured by registering for the relevant codes. Note that debuggers and other tools can also use this information if/when it is provided.</p>
<h2 id="protoype-implementation">Protoype Implementation</h2>
<p>Related prototype code resides in several pull requests against both the PMIx and Open MPI master repositories. These include:</p>
<ul>
<li><a href="https://github.com/pmix/RFCs/pull/18">Event Notification Extension</a></li>
<li><a href="https://github.com/pmix/pmix/pull/450">OpenMP/MPI Coordination</a></li>
</ul>
<h2 id="authors">Author(s)</h2>
<p>Ralph H. Castain<br />Intel, Inc.<br />Github: rhc54</p>
