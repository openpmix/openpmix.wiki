<h1 id="rfc0008">RFC0008</h1>
<h2 id="title">Title</h2>
<p>DataStore Abstraction Framework</p>
<h2 id="abstract">Abstract</h2>
<p>PMIx stores two types of data: (a) data posted by application processes (typically for exchange amongst their peers), and (b) data posted for lookup by others (typically used for rendezvous purposes). The former type is supported by the put/get operations, and the data is stored on each node in a shared memory area to facilitate access by local clients with minimal footprint. This proposal provides a framework capable of supporting multiple storage implementations (thru a common abstraction interface) for the latter type of data.</p>
<h2 id="labels">Labels</h2>
<ul>
<li>[EXTENSION] - adds a new PMIx definition</li>
</ul>
<h2 id="action">Action</h2>
<p>[IN PROGRESS]</p>
<h2 id="copyright-notice">Copyright Notice</h2>
<p>Copyright (c) 2016 Intel, Inc. All rights reserved.</p>
<p>This document is subject to all provisions relating to code contributions to the PMIx community as defined in the community's <a href="https://github.com/pmix/RFCs/tree/master/LICENSE">LICENSE</a> file. Code Components extracted from this document must include the License text as described in that file.</p>
<h2 id="description">Description</h2>
<p>Requirements include:
<ul>
<li>reliable - data cannot be lost</li>
<li>scalable - for both publish and lookup</li>
<li>key-value oriented, with string keys and arbitrary data for the value</li>
<li>support heterogeneous environments</li></ul></p>
<p>A detailed description of the proposed change. The length and degree of detail should be commensurate with the magnitude of the change. This is not intended to be burdensome, nor are there any awards for verbosity - but clear communication will avoid repeated requests for alterations. The description should indicate what is being modified, both functionally and by file name.</p>
<h2 id="protoype-implementation">Protoype Implementation</h2>
<p>Provide a reference link to the accompanying Pull Request (PR) against the PMIx master repository. If the prototype implementation has been tested against an appropriately modified resource manager and/or client program, then references to those prototypes should be provided. Note that approval of any RFC will be far more likely to happen if such validation has been performed!</p>
<h2 id="authors">Author(s)</h2>
<p>Ralph H. Castain<br />Intel, Inc.<br />Github: rhc54</p>
