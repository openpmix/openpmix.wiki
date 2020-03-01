While we make every effort to keep this list current, it is entirely possible that an environment has recently added PMIx support that we missed and/or don't know about. We welcome suggests/comments on coverage!

<h2>Programming Libraries</h2>

<h4>MPI</h4>

<ul>
    <li><a href="https://www.open-mpi.org">Open MPI</a>: all versions starting with v2.x, as shown below. Note that Open MPI updates its embedded PMIx (staying within the PMIx major release) during the course of a series. For example, Open MPI v3.0.0 might include a copy of PMIx v2.0.0 while Open MPI v3.1.0 might include PMIx v2.1.1.
         <ul>
              <li>Open MPI v2.x: PMIx v1.2</li>
              <li>Open MPI v3.x: PMIx v2.x</li>
              <li>Open MPI v4.x: PMIx v3.x</li>
         </ul>
    Open MPI's internal runtime environment (ORTE) fully supports the embedded PMIx version of each release and can therefore launch and support compatible PMIx-enabled applications (see an explanation of cross-version compatibility <a href="https://pmix.org/support/faq/how-does-pmix-work-with-containers/">here</a>).
    </li>
    <li><a href="https://www.ibm.com/us-en/marketplace/spectrum-mpi" rel="noopener noreferrer" target="_blank">Spectrum MPI</a>: All versions of Spectrum MPI, based on Open MPI, support PMIx, as shown below (* indicates that the release included additional PMIx modifications that were later upstreamed):
        <ul>
            <li>Spectrum MPI 10.1.0.0 : PMIx 1.1.2*</li>
            <li>Spectrum MPI 10.2.0.0 : PMIx 2.0.3</li>
            <li>Spectrum MPI 10.2.0.10 : PMIx 2.2.0</li>
            <li>Spectrum MPI 10.3.0.0 : PMIx 3.1.2*</li>
        </ul></li>
    <li>Fujitsu MPI: Further details pending. Last known supported version was PMIx v2.2</li>
    <li>MPICH: Support for PMIx was added in MPICH version 3.3 using the ch4 device configuration. Support is tested regularly against PMIx v2.1. Example configurations include:
        <ul>
           <li> `--with-device=ch4:ofi [--with-libfabric=path/to/install] --with-pmi=pmix [--with-pmix=path/to/install] --with-pm=no`</li>
           <li> `--with-device=ch4:ucx [--with-ucx=path/to/install] --with-pmi=pmix [--with-pmix=path/to/install] --with-pm=no`</li>
        </ul></li>
    <li>HPE-MPI: Further details pending.</li>
    <li>Mellanox HPC-X MPI: <a href="http://www.mellanox.com/page/products_dyn?product_family=195&mtag=hpcx_mpi" rel="noopener noreferrer" target="_blank">HPC-X MPI</a> is based on Open MPI and derives its PMIx portability characteristics from that code base. The following versions of PMIx are supported by HPC-X:
     <ul>
       <li>HPC-X v1.9: PMIx v1.2</li>
       <li>HPC-X v2.0: PMIx v2.x</li>
       <li>HPC-X v2.1: PMIx v2.x</li>
       <li>HPC-X v2.3: PMIx v2.x</li>
       <li>HPC-X v2.4: PMIx v3.x</li>
     </ul>
</ul>

<h4>OpenSHMEM</h4>

<ul>
    <li>Reference(Stonybrook): Further details pending. Last known supported PMIx version was v3.x</li>
    <li>Mellanox: <a href="http://www.mellanox.com/page/products_dyn?product_family=133&mtag=scalableshmem" rel="noopener noreferrer" target="_blank">HPC-X OpenSHMEM</a> is based on the Open MPI OpenSHMEM implementation. See the HPC-X MPI section for PMIx support details.</li>
    <li>Sandia: <a href="https://github.com/Sandia-OpenSHMEM/SOS" rel="noopener noreferrer" target="_blank">SOS</a> supports PMIx starting with the v1.3.4 and v1.4.x releases. All PMIx versions above v2.1.0 are supported</li>
    <li>Oak Ridge Extreme-scale OpenSHMEM (OREO): Further details pending. Currently validated against the PMIx v2.0.3 release</li>
</ul>

<h2>Resource Managers</h2>

<ul>
    <li>Slurm (<a href="https://www.schedmd.com/" rel="noopener noreferrer" target="_blank">SchedMD</a>): Slurm has support for the PMIx standard in a form of a plugin. This allows Slurm to launch PMIx clients using the ``srun'' launcher if the proper PMIx plugin is specified through an ``--mpi'' parameter as shown below:
<blockquote>
    $ srun -N 4 --mpi=pmix ./some-mpi-app
</blockquote>
Slurm/PMIx compatibility has been validated for the following combinations:
<ul>
    <li>Slurm v16.05: PMIx v1.x </li>
    <li>Slurm v17.11: PMIx v1.x, v2.x</li>
    <li>Slurm v18.08: PMIx v1.x, v2.x, v3.x</li>
</ul>

In order to support PMIx, Slurm has to be configured with it using ``--with-pmix'' parameter of the configure script shipped with Slurm distribution. It is possible to specify multiple versions of PMIx simultaneously:
<blockquote>
    $ ./configure --with-pmix=&lt;path-to-pmix-vX&gt;[:&lt;path-to-pmix-vY&gt;[:&lt;path-to-pmix-vZ&gt;]] ...
</blockquote>
Only the PMIx versions supported by particular Slurm distribution can be used. In this case the plugin names will have a version suffix, i.e. ``pmix_v1'', ``pmix_v2'', ``pmix_v3'', etc. as shown below:
<blockquote>
    $ srun -N 4 --mpi=pmix_v1 ./some-mpi-app # To launch with PMIx v1.x based plugin
    $ srun -N 4 --mpi=pmix_v2 ./some-mpi-app # To launch the same application with PMIx v2.x
</blockquote>
The list of supported ``mpi'' plugins on the particular system can be found using the srun command, where the ``pmix'' name is an alias to the most recent PMIx version available:
<blockquote>
    $ srun --mpi=list
<blockquote>
          srun: MPI types are...
          srun: none
          srun: pmix_v3
          srun: pmix_v2
          srun: pmix_v1
          srun: pmi2
          srun: openmpi
          srun: pmix
</blockquote>
</blockquote></li>
    <li><a href="https://www.ibm.com/support/knowledgecenter/en/SSWRJV_10.1.0/jsm/10.3/base/jsm_kickoff.html" rel="noopener noreferrer" target="_blank">Job Step Manager (IBM)</a> All versions of the IBM Job Step Manager (JSM) support PMIx, as shown below (* indicates that the release included additional PMIx modifications that were later upstreamed):
        <ul>
             <li>JSM 10.1.0.0 : PMIx 1.1.2*</li>
             <li>JSM 10.2.0.0 : PMIx 2.0.3</li>
             <li>JSM 10.2.0.10 : PMIx 2.2.0</li>
             <li>JSM 10.3.0.0 : PMIx 3.1.2*:</li>
        </ul></li>
    <li>Fujitsu: Further details pending. Last known supported version was PMIx v2.2</li>
    <li><a href="https://github.com/ParaStation/psmgmt" rel="noopener noreferrer" target="_blank">ParaStation Management</a>: an RMS developed by ParTec Cluster Competence Center GmbH as part of the ParaStation Modulo tool suite. The suite includes its own MPICH-based MPI implem,entation, a cluster provisioning and management system, a node sanity management framework, and a Trac-based ticket manager. More information on supported PMIx versions will be forthcoming.</li>
    <li><a href="https://www.pbspro.org" rel="noopener noreferrer" target="_blank">PBSPro</a> (Altair): Upcoming release will target support for traditional wireup interfaces (Put, Commit, Fence, Get), including support for "instant on" operations where available from the network vendor. Long-term plan is to support the full PMIx functional range.</li>
</ul>

<h2>RunTime Environments</h2>

<ul>
    <li><a href="https://github.com/pmix/prrte" rel="noopener noreferrer" target="_blank">PMIx Reference RunTime Environment (PRRTE)</a>: a runtime environment based on the PMIx Reference Implementation (PRI) and capable of operating within a host SMS. PRRTE provides an easy way of exploring PMIx capabilities and testing PMIx-based applications outside of a PMIx-enabled environment by providing a “shim” between the application and the host environment that includes full support for the PRI. The intent of PRRTE is not to replace any existing production environment, but rather to enable developers to work on systems that do not yet feature a PMIx-enabled host SMS or one that lacks a PMIx feature of interest. PRRTE has been validated to support all PMIx versions at or above v2.0.0.
    </li>
</ul>