<h1 id="rfc0022">RFC0022</h1>
<h2 id="title">Title</h2>
<p>Environmental Parameter Directives for Applications and Launchers</p>
<h2 id="abstract">Abstract</h2>
<p>It is sometimes desirable or required that standard environmental variables (e.g., PATH, LD_LIBRARY_PATH, LD_PRELOAD) be modified prior to executing an application binary or a starter such as mpiexec - this is particularly true when tools/debuggers are used to start the application. This RFC defines new attributes to support these needs.</p>
<h2 id="labels">Labels</h2>
<p>[EXTENSION][ATTRIBUTE]</p>
<h2 id="action">Action</h2>
<p>[ACCEPTED]</p>
<h2 id="copyright-notice">Copyright Notice</h2>
<p>Copyright 2017-2018 Intel, Inc. All rights reserved. Copyright 2018 Arm Limited. All rights reserved.</p>
<p>This document is subject to all provisions relating to code contributions to the PMIx community as defined in the community's <a href="https://github.com/pmix/RFCs/tree/master/LICENSE">LICENSE</a> file. Code Components extracted from this document must include the License text as described in that file.</p>
<h2 id="description">Description</h2>
<p>It is sometimes desirable or required that standard environmental variables (e.g., PATH, LD_LIBRARY_PATH, LD_PRELOAD) be modified prior to executing an application binary or a starter such as mpiexec - this is particularly true when tools/debuggers are used to start the application. This RFC defines new attributes to support these needs.</p>
<p>Passing directives to a launcher as well as the associated application to be launched is constrained by the syntax of the PMIx_Spawn command - for clarity in the following discussion, it is shown below:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="co">/* Spawn a new job. The assigned namespace of the spawned applications</span>
<span class="co"> * is returned in the nspace parameter - a _NULL_ value in that</span>
<span class="co"> * location indicates that the caller doesn&#39;t wish to have the</span>
<span class="co"> * namespace returned. The nspace array must be at least of size</span>
<span class="co"> * PMIX_MAX_NSLEN+1. Behavior of individual resource managers</span>
<span class="co"> * may differ, but it is expected that failure of any application</span>
<span class="co"> * process to start will result in termination/cleanup of _all_</span>
<span class="co"> * processes in the newly spawned job and return of an error</span>
<span class="co"> * code to the caller.</span>
<span class="co"> *</span>
<span class="co"> * By default, the spawned processes will be PMIx &quot;connected&quot; to</span>
<span class="co"> * the parent process upon successful launch (see PMIx_Connect</span>
<span class="co"> * description for details). Note that this only means that the</span>
<span class="co"> * parent process (a) will be given a copy of the  new job&#39;s</span>
<span class="co"> * information so it can query job-level info without</span>
<span class="co"> * incurring any communication penalties, and (b) will receive</span>
<span class="co"> * notification of errors from process in the child job.</span>
<span class="co"> *</span>
<span class="co"> * Job-level directives can be specified in the job_info array. This</span>
<span class="co"> * can include:</span>
<span class="co"> *</span>
<span class="co"> * (a) PMIX_NON_PMI - processes in the spawned job will</span>
<span class="co"> *     not be calling PMIx_Init</span>
<span class="co"> *</span>
<span class="co"> * (b) PMIX_TIMEOUT - declare the spawn as having failed if the launched</span>
<span class="co"> *     procs do not call PMIx_Init within the specified time</span>
<span class="co"> *</span>
<span class="co"> * (c) PMIX_NOTIFY_COMPLETION - notify the parent process when the</span>
<span class="co"> *     child job terminates, either normally or with error</span>
<span class="co"> */</span>
PMIX_EXPORT pmix_status_t PMIx_Spawn(<span class="dt">const</span> pmix_info_t job_info[], size_t ninfo,
                                     <span class="dt">const</span> pmix_app_t apps[], size_t napps,
                                     <span class="dt">char</span> nspace[]);</code></pre>
<p>In this definition, the job_info array includes directives passed to the launcher to direct its behavior. The pmix_app_t array contains one or more of the following structures:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="co">/****    PMIX APP STRUCT    ****/</span>
<span class="kw">typedef</span> <span class="kw">struct</span> pmix_app {
    <span class="dt">char</span> *cmd;
    <span class="dt">char</span> **argv;
    <span class="dt">char</span> **env;
    <span class="dt">char</span> *cwd;
    <span class="dt">int</span> maxprocs;
    pmix_info_t *info;
    size_t ninfo;
} pmix_app_t;</code></pre>
<p>The argv array contains the command line arguments of the application itself, while the env array contains environmental variables to be set prior to execution of application processes.</p>
<h4 id="modifying-environmental-variables">Modifying Environmental Variables</h4>
<p>It is sometimes desirable or required that standard environmental variables (e.g., PATH, LD_LIBRARY_PATH, LD_PRELOAD) be modified prior to executing an application binary or a starter such as mpiexec - this is particularly true when tools/debuggers are used to start the application. This RFC proposes the definition of a new PMIx structure and associated attributes for specifying such operations:</p>
<pre class="sourceCode c"><code class="sourceCode c"><span class="co">/* Provide a structure for specifying environment variable modifications</span>
<span class="co"> * Standard environment variables (e.g., PATH, LD_LIBRARY_PATH, and LD_PRELOAD)</span>
<span class="co"> * take multiple arguments separated by delimiters. Unfortunately, the delimiters</span>
<span class="co"> * depend upon the variable itself - some use semi-colons, some colons, etc. Thus,</span>
<span class="co"> * the operation requires not only the name of the variable to be modified and</span>
<span class="co"> * the value to be inserted, but also the separator to be used when composing</span>
<span class="co"> * the aggregate value</span>
<span class="co"> */</span>
<span class="kw">typedef</span> <span class="kw">struct</span> {
    <span class="dt">char</span> *envar;
    <span class="dt">char</span> *value;
    <span class="dt">char</span> separator;
} pmix_envar_t;

<span class="co">/* environmental variable operation attributes */</span>
<span class="ot">#define PMIX_SET_ENVAR          &quot;pmix.envar.set&quot;          </span><span class="co">// (pmix_envar_t*) set the envar to the given value,</span>
                                                          <span class="co">//                 overwriting any pre-existing one</span>
<span class="ot">#define PMIX_ADD_ENVAR          &quot;pmix.envar.add&quot;          </span><span class="co">// (pmix_envar_t*) add envar, but do not overwrite any existing one</span>
<span class="ot">#define PMIX_UNSET_ENVAR        &quot;pmix.envar.unset&quot;        </span><span class="co">// (char*) unset the envar, if present</span>
<span class="ot">#define PMIX_PREPEND_ENVAR      &quot;pmix.envar.prepnd&quot;       </span><span class="co">// (pmix_envar_t*) prepend the given value to the</span>
                                                          <span class="co">//                 specified envar using the separator</span>
                                                          <span class="co">//                 character, creating the envar if it doesn&#39;t already exist</span>
<span class="ot">#define PMIX_APPEND_ENVAR       &quot;pmix.envar.appnd&quot;        </span><span class="co">// (pmix_envar_t*) append the given value to the specified</span>
                                                          <span class="co">//                 envar using the separator character,</span>
                                                          <span class="co">//                 creating the envar if it doesn&#39;t already exist</span></code></pre>
<p>Using these definitions, the environment of the launcher itself can be changed by including envar directives in the job_info array - the resulting code might look like this:</p>
<pre class="sourceCode c"><code class="sourceCode c">pmix_envar_t foo = {
    <span class="st">&quot;FOO_APPLES&quot;</span>,
    <span class="st">&quot;myvalue&quot;</span>,
    &#39;:&#39;
};
pmix_info_t info;

PMIX_INFO_CONSTRUCT(&amp;info);
PMIX_INFO_LOAD(&amp;info, PMIX_PREPEND_ENVAR, &amp;foo, PMIX_ENVAR);
PMIx_Spawn(&amp;info, <span class="dv">1</span>, &amp;app, <span class="dv">1</span>, nspace);
PMIX_INFO_DESTRUCT(&amp;info);</code></pre>
<p>This directs the RM to modify the FOO_APPLES environmental variable in the launcher's environment, prepending &quot;myvalue&quot; to it separated by a colon from any following values in the envar's value, prior to executing the launcher. Similar directives to modify the environmnent of the application can be included in the <em>info</em> array of each application description.</p>
<h4 id="impact-on-resource-managers-and-launchers">Impact on Resource Managers and Launchers</h4>
<p>Resource managers and launchers must scan for relevant directives, modifying environmental parameters as directed. Directives are to be processed in the order in which they were given, starting with job-level directives (applied to each app) followed by app-level directives.</p>
<h2 id="protoype-implementation">Protoype Implementation</h2>
<p>Prototype implementation is available in the master branch of the PMIx Reference Server repo in <a href="https://github.com/pmix/pmix-reference-server/pull/33">Pull Request 33</a> and in the PMIx master branch in <a href="https://github.com/pmix/pmix/pull/672">Pull Request 672</a></p>
<h2 id="authors">Author(s)</h2>
<p>Ralph H. Castain<br />Intel, Inc.<br />Github: rhc54</p>
<p>Dirk Schubert<br />Arm, Inc.<br />Github: dirk-schubert-arm</p>
