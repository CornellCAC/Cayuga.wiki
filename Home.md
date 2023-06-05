<B>Draft</B>

This is a private cluster, accessible to only users in <tt>cayuga</tt> projects.

=Hardware=
:* Head node: '''cayuga.cac.cornell.edu'''.
:* Access modes: ssh
:* OpenHPC 2.3 with Rocky Linux 8.7
:* x compute nodes
:* Interconnect is Infinband
:* Submit HELP requests: [https://{{SERVERNAME}}/help help] OR by sending an email to [mailto:help@cac.cornell.edu CAC support] please include Cayuga in the subject area.

=== grabbed from AIDA for formatting ===
== AIDA General Information ==
:* Aida is a private cluster with restricted access to members of '''bs54_0001''' and '''rab38_0001''' groups.
:* Head node:  '''aida.cac.cornell.edu'''   (access via ssh)
:* Running Rocky 8.5 and built with OpenHPC 2 and [https://slurm.schedmd.com/archive/slurm-20.11.9/ Slurm 20.11.9]
:*  12 GPU nodes restricted to the '''rab38_0001''' group
:** 6 with V100 GPUs (c0017-c0022)
:** 6 with A100 GPUs (c0071-c0076)
:*  Many nodes from the former Atlas2 cluster
:* New users might find the [[Getting Started]] information helpful

=== Hardware  ===

{| border="1" cellspacing="0" cellpadding="10"
! Partition
! Node Names
! CPU (Intel)
! S:C:T
! Clock
! GPU (Nvidia)
! RAM
! Swap
! $TMPDIR
! SIMD
! Hyperthreading
|-
| aida
| c0017
| Xeon 6154
| 2:18:2
| 3.00 GHz
| (5) V100-16GB
| 768 GB
| 187 GB
| 700 GB
| AVX-512
| On
|-
| aida
| c00[18-21]
| Xeon 6154
| 2:18:2
| 3.00 GHz
| (5) V100-16GB
| 384 GB
| 187 GB
| 700 GB
| AVX-512
| On
|-
| aida
| c0022
| Xeon 6154
| 2:18:2
| 3.00 GHz
| (2) V100-16GB
| 1.5 TB
| 535 GB
| 700 GB
| AVX-512
| On
|-
| aida
| c00[71-76]
| Xeon 6348
| 2:28:2
| 2.60 GHz
| (4) A100-80GB
| 1.0 TB
| 250 GB
| 3.0 TB
| AVX-512
| On
|-
| atlas
| c00[01-12]
| Xeon X5690
| 2:6:2
| 3.46 GHz
| N/A
| 96 GB
| 
| 
| SSE 4.2
| On
|-
| atlas
| c00[13-16,31-58]
| Xeon X5670
| 2:6:2
| 2.93 GHz
| N/A
| 48 GB
| 
| 
| SSE 4.2
| On
|-
| atlas
| c00[59-70]
| Xeon X5690
| 2:6:2
| 3.46 GHz
| N/A
| 48 GB
| 
| 
| SSE 4.2
| On
|-
|}

=== Networking ===

{| border="1" cellspacing="0" cellpadding="10"
! Partition
! Infiniband
! Ethernet
|-
| aida
| 100 Gb EDR
| 10 GbE
|-
| atlas
| N/A*
| 1 GbE
|-
|}

(*) Drivers are no longer available for the QLogic IB cards present.

=== File Systems ===

See the [[AIDA Filesystems]] page for more information.

==== Home Directories ====
:* Path: <code><nowiki>~</nowiki></code> OR <code><nowiki>$HOME</nowiki></code> OR <code><nowiki>/home/fs01/<username></nowiki></code>
:* Users' home directories are located on a NFS export from the AIDA head node; access via 1Gb/10Gb Ethernet.
:* Most data should go on BeeGFS, but certain things make more sense in your home directory:
:** Scripts, code, profiles, and other files and user-installed software where this is the assumed location.
:** Small datasets or low I/O applications that don't benefit from a high-performance filesystem.
:** Data rarely or never accessed from compute nodes.
:** Applications where client-side caching is important: binaries, libraries, virtual/conda environments, Singularity containers (unless staging to /tmp on compute nodes is feasible).
:* Data in users' home directories '''are NOT backed up'''; users are responsible for backing up their own data.
:** Cornell Box (or another cloud service) is a good option for general data.
:** COECIS Github (or github.com) is a good option for code and scripts.
:* Data not in active use should be archived elsewhere and removed from the cluster.

==== BeeGFS ====
:* Parallel File System 
:* Path: <code>/mnt/beegfs</code>
:* Directories: '''bulk''' and '''fast''', each with subdirectories '''mirror''' and '''stripe''' are named for their default storage patterns:
:** Bulk: HDD storage pool, intended for general data storage and write-based workloads.
:** Fast: NVMe storage pool, intended for staging data for read-intensive workloads.
:** Mirror: Data mirrored across two servers; more fault tolerance, but slower writes.
:** Stripe: Data not mirrored; space efficiency and faster write speed, but less fault tolerance.
:* Create a subdirectory under <code>/mnt/beegfs/bulk/mirror/</code> matching your username for most use cases.
:** Use the other directory trees instead for specific access patterns that benefit.
:** For collaborative projects, use a directory name that clearly indicates the owners and purpose.
:* All users have access to the BeeGFS file system; use chmod to set appropriate access rules.
:* Data on BeeGFS '''are NOT backed up'''; users are responsible for backing up their own data.
:** Cornell Box (or another cloud service) is a good option for general data.
:** COECIS Github (or github.com) is a good option for code and scripts.
:* Data not in active use should be archived elsewhere and removed from the cluster.

== Scheduler ==
:* The cluster scheduler is [https://slurm.schedmd.com/archive/slurm-20.11.9/ Slurm v20.11.9].
:* See the [https://www.cac.cornell.edu/wiki/index.php?title=Slurm Slurm documentation page] for details.

=== Requesting GPUs ===

:* Some of the Nvidia A100s have MIG configured.
:** MIG instances are intended for single-GPU tasks, especially ones that don't keep a full GPU busy, such as interactive work, debugging, testing, and jobs that only use a GPU some of the time. 
:** It is recommended not to do GPU-GPU communication on MIG instances.
:** Pay attention to which sizes are the most useful; they can be reconfigured periodically based on demand.
:* Use [https://slurm.schedmd.com/archive/slurm-20.11.9/sinfo.html sinfo] to list the GPU resources available for scheduling:

    $ sinfo -o "%20N  %10c  %10m  %50G"

:* See the [https://www.cac.cornell.edu/wiki/index.php?title=Slurm#Requesting_GPUs Requesting GPUs] section for information on how to request GPUs on compute nodes for your jobs. There are multiple options to do this:
:** <code><nowiki>-G 1</nowiki></code> to request 1 GPUs of any available type, total for this job (job should be flexible enough to work well with any size GPU).
:** <code><nowiki>--gres=gpu:v100:<number of devices></nowiki></code> to request a certain number of V100 GPUs per node. 
:** <code><nowiki>--gpus-per-task 1g.10gb:1</nowiki></code> to request 1 1g.10gb MIG instances per job task.
:** <code><nowiki>--gpus-per-node 2g.20gb:2</nowiki></code> to request 2 2g.20gb MIG instances per job node. 
:** <code><nowiki>--gpus a100:2</nowiki></code> to request 2 entire A100 GPUs, total for this job.
:** See also the other <code><nowiki>--gpu*</nowiki></code> and <code><nowiki>*-per-gpu</nowiki></code> options in the slurm docs, e.g., to request RAM or CPUs proportional to the GPU count.

=== Job Containment === 

:* [https://slurm.schedmd.com/archive/slurm-20.11.9/cgroups.html Cgroups] restrict jobs to the requested CPU, RAM, and GPU resources, and terminate all tasks when the job ends.
:** Jobs will not use additional idle resources on the nodes, and will have a access to swap equal to 20% of the assigned RAM.
:** If you don't request enough CPUs, your threads will still be restricted to the requested core count rather than spreading out and competing with other jobs. If you use multi-task jobs, keep in mind that <code>srun --pty</code> will generally grab all the allocated CPUs, while by default the allocated CPUs will be divided up among subtasks in terms of affinity (you can control this with <code>srun --cpu-bind=</code> options). 
:** Disk cache for the files you use, memory fragmentation, etc., count towards RAM usage, so you might need more than you think; allocation of more RAM will fail or the kernel will start killing your processes if RAM is over-committed.
:** Only the requested GPUs (or MIG instances) will be visible, e.g., to <code>nvidia-smi</code>.
:** You can only <code>ssh</code> to a compute node if you have a running job, and the shell will run in the context of the job it finds (be careful if you have multiple jobs on the same node).
:** You can run additional tasks in the context of an existing job (including an interactive shell) with <code><nowiki>srun --jobid <id></nowiki></code>.
:*** This will assign specific resources from the job allocation by default, and in the case <code>--pty</code> it will want to allocate all of the resources. 
:*** You will generally want to request to oversubscribe the job's resources with <code>-s</code> and specifically not allocate GPUs or other GRES to the new task with something like <code>--gres=none</code> or <code>-G 0</code>.
:* Remember, hyperthreading is enabled on the cluster, so Slurm considers each physical core to consist of two logical CPUs.
:* You can ensure that your MPI tasks use a full physical core each by specifying <code>-c 2</code> in your slurm job.
:* Many tasks will perform best by requesting 2 CPUs per thread in the job (with an appropriate combination of <code>-c</code> and <code>-n</code> values, depending on program structure).

=== Partitions (Queues) ===

:* There are two partitions (queues), which are used for access control on AIDA:
{| border="1" cellspacing="0" cellpadding="10"
! Name
! Nodes
! Access
! Description
! Max Time Limit*
|-
| aida
| c00[17-22,71-76]
| rab38_0001 group
| GPU nodes (V100, A100)
| 7 days
|-
| atlas
| c00[01-16,31-70]
| bs54_0001 group
| Nodes imported from atlas cluster
| 28 days
|}

(*) For any QOS available on this partition.

:* These partitions are heterogeneous. 
:* Most limits and other scheduling constraints are provided through other mechanisms (QOS, node features, associations).
:* Choose a partition with <code>-p</code>; the default is '''atlas'''.

=== Hardware Features ===

:* If you want your job to run on specific hardware types, you can specify constraints with <code>-C</code>.
:* Features are defined for each node, reflecting various items that distinguish them:
:** <code><nowiki>(westmere|skylake|icelake)</nowiki></code>: CPU architecture codename
:** <code><nowiki>cpu-(x5670|x5690|6154|6348)</nowiki></code>: CPU Model
:** <code><nowiki>[no-]simd-(sse4|avx2|avx512)</nowiki></code>: SIMD extensions supported (or not supported)
:** <code><nowiki>(volta|ampere)</nowiki></code>: GPU architecture  codename
:** <code><nowiki>[no-]gpu-(v100|a100|1g.10gb|2g.20gb|3g.40gb|4g.40gb|7g.80gb)</nowiki></code>: Specific GPU types present (or not)
:** <code><nowiki>[no-]gpucc-(7.0|8.0)</nowiki></code>: Nvidia compute capability supported (or not)
:** <code><nowiki>ib-(40g|100g)</nowiki></code>: Infiniband support/speed
:** <code><nowiki>eth-(1g|10g)</nowiki></code>: Ethernet speed
:** <code><nowiki>tmp-(hdd|ssd|nvme)</nowiki></code>: $TMPDIR disk type
:** <code><nowiki>swap-(hdd|ssd|nvme|optane)</nowiki></code>: Swap space disk type
:** <code><nowiki>(short|long|inter|bigmem)</nowiki></code>: Legacy partition names from Atlas2
:** <code><nowiki>rack-(1|2|3|4)</nowiki></code>: Physical server location
:* Use <code><nowiki>sinfo -eo "%35N %10w %10z %10m %230b"</nowiki></code> to see the active features on each node.
:* Node weights are defined for each node, which will generally cause jobs use the highest-RAM and largest-GPU nodes last.

=== QOS ===

:* Time limits and priority are specified by [https://slurm.schedmd.com/archive/slurm-20.11.9/qos.html QOS].
:* Each partition has a QOS with default limits, with the prefix <code>p-</code>, i.e., '''p-atlas''' and '''p-aida'''.
:* The default job QOS for each user is '''normal''', which currently doesn't modify the partition QOS limits in any way; others can be chosen with the <code>-q</code> option.
:* The '''low''', '''high''', and '''urgent''' QOS get modified priority, and have different time limits; '''high''' is sometimes restricted, and '''urgent''' always requires cluster owner permission.
:** '''low''' is good to use for job arrays (also use slot limits for these), short and low-resource jobs that can squeeze in-between higher-resource jobs, or anything else that might flood the queue or block large amounts of resources for long periods of time, in addition to jobs that can wait.
:** '''normal''' is for typical jobs using reasonable amounts of resources for reasonable runtimes.
:** '''high''' is good to use for jobs that are higher priority (deadlines), need short turnaround (quick debugging, incremental testing on small datasets, or quick interactive work) or would otherwise get wrongly starved for resources; please coordinate usage with the other users who have queued jobs. It can also be used in some cases to jump ahead of your own queued jobs, but reducing the priority of the other job with <code>--nice</code> is better. '''Do not abuse.'''
:* The '''l-low''', '''l-high''', and '''l-urgent''' QOS have longer time limits and are only allowed on the '''atlas''' partition.
:* Use <code>sacctmgr show qos</code> for a current list of QOS and associated limits, and <code><nowiki>sacctmgr show assoc user=<username> account=bs54_0001</nowiki></code> for your own limits and QOS access.

=== Priority ===

:* The priority calculation for queued jobs can be seen with the <code>sprio</code> command, and current priority coefficients can be seen in the output of <code>scontrol show config</code>.
:* The job's QOS determines the overall job priority, and jobs in a higher priority tier will always be selected first for available resources.
:* A fairshare policy generally causes jobs from users with lower usage to run earlier; use <code>sshare -a -A bs54_0001</code> to see current fairshare values.
:* The job's age (time queued) also increases priority, so that jobs from high-usage users run eventually.
:* You can reduce your job's priority voluntarily with the <code>--nice</code> option.
:* Job size has a minimal effect.
:* Related Slurm documentation:
:** [https://slurm.schedmd.com/archive/slurm-20.11.9/priority_multifactor.html Multi-factor job priority]
:** [https://slurm.schedmd.com/archive/slurm-20.11.9/qos.html QOS]
:** [https://slurm.schedmd.com/archive/slurm-20.11.9/priority_multifactor3.html Fair-share algorithm]
:** Commands: [https://slurm.schedmd.com/archive/slurm-20.11.9/sacctmgr.html sacctmgr], [https://slurm.schedmd.com/archive/slurm-20.11.9/sbatch.html sbatch], [https://slurm.schedmd.com/archive/slurm-20.11.9/scontrol.html scontrol], [https://slurm.schedmd.com/archive/slurm-20.11.9/sprio.html sprio], [https://slurm.schedmd.com/archive/slurm-20.11.9/sshare.html sshare]

=== Resource Limits ===

:* There are resource limits configured at the partition, QOS, and association (e.g., individual user) level. In most cases, the most restrictive value out of all of these applies.
:* Walltime limits vary across QOS and partitions.
:* Resource limits will be added as needed; at times they have included:
:** <code>GrpTRES</code>: Total GPU or other resources in use at once for a user (or other grouping).
:** <code>GrpTRESRunMins</code>: Combines resources and remaining walltime so that larger-resource jobs must have shorter (remaining) walltimes.
:** <code>MaxJobsAccrue</code>: Number of queued jobs that can accrue age priority.
:** <code>MaxJobs</code>: Number of jobs that can be running at once.
:* Get info on current limits with <code>scontrol show part</code>, <code>sacctmgr show qos</code>, <code>scontrol show assoc</code>, and <code>sacctmgr show assoc</code>.

== Software ==

=== Environment Modules (Lmod) ===

Set up the working environment for each software package using the module command.  
The module command will activate dependent modules if there are any. 
<pre><nowiki>
To show currently loaded modules:
$ module list

To show all available modules:
$ module avail

To load a module:
$ module load <software>

To unload a module:
$ module unload <software>

To swap compilers:
$ module swap gnu9 intel

Use "module spider" to find all possible modules and extensions.
Use "module keyword key1 key2 ..." to search for all possible modules matching
any of the "keys".
</nowiki></pre>

It is possible to create your own [https://lmod.readthedocs.io/en/latest/020_advanced.html personal modulefiles] to support the software and settings you use.

=== User-Installed Software ===

A lot of software can be installed in a user's <code><nowiki>$HOME</nowiki></code> directory without root access, or is easy to build from source. Please check for such options, as well as the virtual environment and container solutions described below before requesting system-wide software installation (unless there are licensing issues).

==== Python Virtual Environments (venv) ====

Python versions 3.6 and 3.9 (and 2.7) are installed. By default, there is no alias for <code>python</code>, and <code>python3</code> defaults to version 3.6. So prior to overriding this in your own environment, you will likely want to specify <code>python3.9</code> explicitly.

Users can manage their own python environment (including installing needed modules) using virtual environments. Please see [https://packaging.python.org/guides/installing-using-pip-and-virtual-environments the documentation on virtual environments on python.org] for details.

===== Create Virtual Environment =====

You can '''create''' as many virtual environments, each in their own directory, as needed.

* python3.9: <code><nowiki>python3.9 -m venv <your virtual environment directory></nowiki></code>

===== Activate Virtual Environment =====

You need to '''activate''' a virtual environment before using it:

<code><nowiki>source <your virtual environment directory>/bin/activate</nowiki></code>

Once such an environment is activated, both <code>python</code> and <code>python3</code> should become aliases for <code>python3.9</code>.

===== Install Python Modules Using pip =====

After activating your virtual environment, you can now install python modules for the activated environment:

* It's always a good idea to update '''pip''' first: 
<pre><nowiki>pip install --upgrade pip</nowiki></pre>

* Install the module:
<pre><nowiki>pip install <module name></nowiki></pre>

* List installed python modules in the environment:
<pre><nowiki>pip list modules</nowiki></pre>

==== Anaconda (Miniconda) ====

:* Anaconda can be used to maintain custom environments for R, Python, and other software, including alternate interpreter versions and dependencies.
:* Reference to help decide if Miniconda is enough: https://conda.io/docs/user-guide/install/download.html
:** NOTE: Consider starting with Miniconda if you do not need a multitude of packages for it will be smaller, faster to install as well as update.
:* Reference for Anaconda R Essentials: https://conda.io/docs/user-guide/tasks/use-r-with-conda.html
:* Reference for Linux install: https://conda.io/docs/user-guide/install/linux.html
:* Please take the tutorials to assist you with your management of conda packages:
:** https://conda.io/docs/user-guide/tutorials/index.html 

==== Singularity Containers ====

Singularity is a container system similar to Docker, but suitable for running in HPC environments without root access. You might want to use Singularity if:

:* You're using software or dependencies designed for a different Linux distribution or version than the one on AIDA.
:* Your software is easy to install using a Linux distribution's packaging system, which would require root access.
:* There's a Docker or Singularity image available from a registry like Nvidia NGC, Docker Hub, Singularity Hub, or from another cluster user with the software you need.
:* There's a Dockerfile or Singularity recipe that is close to what you need with a few modifications.
:* You want a reproducible software environment on different systems, or for publication.

Singularity is provided as an environment module; to use it first run <code>module load singularity</code>.

Download an existing image with <code>singularity pull</code>, which doesn't require root access. If multiple people will use the same image, we can publish them in a shared location.

Build a new image with <code>singularity build</code>, '''which usually must be run on an outside machine where you have root access'''. Then you can upload it directly to the cluster to run, or transfer it through a container registry.

Run software in the container using <code>singularity run</code>,<code>singularity exec</code>, or <code>singularity shell</code>. Performance will likely be best if you copy the image to local disk on the compute node, or run it from the <code>HOME</code> filesystem (not BeeGFS). Remember that the container potentially works like a different OS distribution and software stack, even though it can access some host filesystems by default (such as HOME), so be careful about interactions with your existing environment (shell startup files, lmod, Anaconda, venv, etc.). Consider using the <code>-c</code> option or maintaining an environment specific to each container you use.

Some container images that you might find useful enough without modification are provided in <code>/home/containers/</code> (more can be added on request):

:* Nvidia NGC (nvcr.io) frameworks containers generated with <code><nowiki>singularity pull nvcr.io-nvidia-<name>-<tag>.sif docker://nvcr.io/nvidia/<name>:<tag></nowiki></code>
:** Include versions of [https://catalog.ngc.nvidia.com/orgs/nvidia/containers/pytorch PyTorch], [https://catalog.ngc.nvidia.com/orgs/nvidia/containers/mxnet MXNet], [https://catalog.ngc.nvidia.com/orgs/nvidia/containers/tensorflow TensorFlow] (available combinations of tf1 and tf2 with py2 and py3), and [https://catalog.ngc.nvidia.com/orgs/nvidia/containers/tensorrt TensorRT].
:** See the [https://docs.nvidia.com/deeplearning/frameworks/support-matrix/index.html Frameworks Containers Support Matrix] for the OS and software details of each image, which are numbered by release month. 
:** <code>nvidia-ngc/</code> directory contains images with key platform versions:
:*** '''19.06''' versions are the latest available based on Ubuntu 16.04.
:*** '''20.11''' versions are the latest available based on Ubuntu 18.04.
:*** '''22.08''' versions are the latest available with CUDA 11.7 (the provided module for CUDA 11), based on Ubuntu 20.04.
:*** '''23.02''' versions are the latest available for CUDA 12.0.1, the latest version supported by the installed driver (525.85.12) without compabibility mode, and latest provided module, based on Ubuntu 20.04.
:** <code>nvidia-ngc-compat/</code> directory contains images that have newer CUDA than was supported by the installed driver (at the time downloaded), and will use forward compatibility (may not support all features) if still ahead of the current driver:
:*** '''22.12''' versions are based on Ubuntu 20.04 and CUDA 11.8 [now fully compatible with driver].

=== Software List ===
{| border="1" cellspacing="0" cellpadding="10"
! Software
! Path
! Notes
|-
| CPLEX 22.1 || <pre>/opt/ohpc/pub/software/ibm/ILOG/CPLEX_Studio221/</pre>
|
* <code>module load cplex</code>
|-
| CUDA 12.0.1 || <pre>/usr/local/cuda-12.0</pre>
|
* <code>module load cuda/12.0.1</code>
* ''Only specific recent version(s) are included for convenience; for specific version needs needs, please install in your own environment.''
|-
| CUDA 11.7 || <pre>/usr/local/cuda-11.7</pre>
|
* <code>module load cuda</code>
* ''Only specific recent version(s) are included for convenience; for specific version needs needs, please install in your own environment.''
|-
| GCC 9.4 || <pre>/opt/ohpc/pub/compiler/gcc/9.4.0/</pre>
|
* <code>module load gnu9/9.4.0</code> (Loaded by default)
|-
| Gurobi (license only) || <pre>/opt/ohpc/pub/gurobi</pre>
|
* <code>module load gurobi</code>
* ''Loads license only; please install the software itself in your own environment.''
* ''We have access to an Academic license, which includes concurrent use as long as it is only used for academic research and/or coursework related to academic studies, and not for any commercial or governmental project.''
|-
| Matlab R2022a || <pre>/opt/ohpc/pub/software/matlab/R2022a/</pre>
|
* <code>module load matlab</code>
* ''We have one license currently valid until July 31, 2023. Please be careful to only run one job at a time using Matlab, and coordinate with other users who you know might be using it where possible, as exceeding this might impact users of other clusters. We are hoping it won't be necessary to enforce this through Slurm.''
|-
| Open MPI 4.1.1 || <pre>/opt/ohpc/pub/mpi/openmpi4-gnu9/4.1.1/</pre>
|
* <code>module load openmpi4/4.1.1</code> (Loaded by default)
|}

=== Software Installation Requests ===

Software will generally only be installed system-wide if:

:* It's a simple package install from a standard repository (Rocky, EPEL, OpenHPC-2) with no likely conflicts.
:** Try <code>dnf search</code> as a quick check for package availability.
:* It's required for licensing reasons, subject to additional direct approval by the cluster owner (potentially only the license infrastructure will be installed).
:* It can't be installed by the mechanisms above, or is version-stable and widely used, with direct approval of the cluster owner. 

== Migration from Atlas2 ==

=== Home Directories === 
:* New <code>$HOME</code> directories are empty.
:* Atlas2 <code>$HOME</code> directories are deprecated:
:** Mounted under <code>/oldhome/fs01/</code> on the head node only.
:** Not reachable from compute nodes.
:** Will be shut down after a transition period (date TBD).
:* Atlas2 <code>/home/shared/</code> directory is deprecated:
:** Mounted under <code>/oldhome/oldshared/</code> on the head node only.
:** Not reachable from compute nodes.
:** Will be shut down after a transition period (date TBD).
:* You should not blindly copy everything from the old to the new.
:** You should update your default .bash_profile and .bashrc as needed (and any other profile/config files).
:** Probably cleanest to reload your code from git repos and rebuild conda environments from a package list.
:** Copy the datasets you actively use to BeeGFS (see guidance above).
:** For other actively used data, see the guidance above for $HOME vs. BeeGFS.
:** Most other data (inactive/archived) should be deleted or moved to the cloud.
:* Atlas2 head node <s>is expected to remain available during a transition period</s> will remain inaccessible.
:** File transfer efficiency not worth the additional complexity and confusion.
:** Transfers should be done from the AIDA head node.
:** Please be mindful that excessive traffic from <code>/oldhome/</code> can impact performance of machines on the <code>atlas</code> partition.

=== Default Shell ===

Default shell for all CAC users is <code>sh</code>, but <code>bash</code> might work better as many tools assume certain features are available. However, <code>chsh</code> can't be used to change it. To change your own default shell (on all CAC clusters), submit a ticket to CAC.

Note: By default, your home directory will contain a <code>.bash_profile</code>, which might not be read with <code>sh</code> as your shell. If you don't want to have this changed to <code>bash</code>, using <code>.profile</code> instead might help (a symlink should work in this case if you want them to be the same).

=== Software ===

:* Compilers: gnu9 is now the default.
:** You likely want to recompile your code from source.
:* GDAL: removed; install in your own virtual environment (e.g., Anaconda), or use a Singularity container.
:* Matlab: <s>plan to reinstall after the upgrade</s> installed.
:* Many version updates from OpenHPC and Rocky Linux repos.
:** Check for the software you use to see if anything is missing, or for version issues.
:* CUDA: version matching current driver is included as an env module (<code>module load cuda</code> or <code>module load cuda/12.0.1</code>); for other versions, install in a virtual environment (e.g., Anaconda), or use a Singularity container (such as from NGC).

=== Scheduler Changes ===

:* Atlas2 partition structure removed:
:** Use the <code>-C</code> option to select nodes by '''features'''.
:** Some of the old partition names are included in the feature lists for convenience.
:* Some changes to QOS and resource and time limits; use commands like <code>sacctmgr</code> to view details.
:* [https://slurm.schedmd.com/archive/slurm-20.11.9/pam_slurm_adopt.html pam_slurm_adopt] module enabled so that ssh connections to compute nodes will be contained within job allocations.
:* Infiniband no longer works on the atlas partition; access to <code>$HOME</code> and '''BeeGFS''' is over a single shared Gigabit link.
:* GPU types enabled for GPU scheduling, i.e., you should generally specify the specific GPU models or MIG instance sizes you want to use.

== Example Slurm Info Commands ==

;List node resources and state
: sinfo -NO "Partition:.10,NodeList:.8,SocketCoreThread:.8,CPUsState:.16,Oversubscribe:.10,Memory:.10,AllocMem:.10,Freemem:.10,Gres:.50,GresUsed:.80,Features:.230"
: #shorter alternative w/o allocated GRES/Mem
: sinfo -No "%.10P %.8N %.8z %.16C %.10m %.10e %.10h %.50G %.8t %.230f"
;List running and queued jobs, with more details than squeue (including allocated GRES)
: sacct -aX -s R,PD -o "JobID%15,JobName%10,User%10,Partition%10,NodeList,ReqTres%60,AllocTRES%80,Start,TimeLimit,State,QOS,Priority"
: #Just running jobs
: sacct -aX -s R -o "JobID%15,JobName%10,User%10,Partition%10,NodeList,ReqTres%60,AllocTRES%80,Start,TimeLimit,State,QOS,Priority"
;Information about unavailable/down nodes
: sinfo -R
;List fairshare information for all users (second example widens the TRESRunMins column)
: sshare -A bs54_0001 -al
: sshare -A bs54_0001 -a -o "Account,User,RawShares,NormShares,RawUsage,NormUsage,EffectvUsage,FairShare,LevelFS,GrpTRESMins,TRESRunMins%230"
;List my own fairshare
: sshare -A bs54_0001 -o "Account,User,RawShares,NormShares,RawUsage,NormUsage,EffectvUsage,FairShare,LevelFS,GrpTRESMins,TRESRunMins%230"
;When will queued jobs run, and how is their priority calculated?
: squeue --start
: sprio
; What are the current relevant time and resource limits on jobs based on partitions, qos, and associations (i.e., individual users)?
: scontrol show part
: sacctmgr show qos
: scontrol show assoc
: sacctmgr show assoc

== Rules, Tips, and Best Practices ==
:* '''Head node.''' Don't run jobs on the head node, as it can make things unresponsive for other users or in the worst case take down the whole cluster. It's ok to compile code, scan files, and do other minor administrative tasks on the head node though.
:* '''Persistent connections.''' SSH connections to the head node become disconnected frequently (this will often either kill interactive jobs, or keep them holding resources while you might not know they're still running). You should generally edit your code locally, and run things with batch jobs, so this isn't a big problem. However, you can use <code>tmux</code> or <code>screen</code> to keep a session open even if you become disconnected (typically this is done on the head node). They have the additional advantage of terminal/window management. If you are running interactive jobs within a persistent terminal, remember that you will have to manually cancel the job, or end the session for the job to terminate if you're done before timeout. Another option is '''[https://mosh.org/ mosh]''', which will reconnect an SSH session as long as you keep the client window open (however, one downside is that the terminal you get doesn't have scrollback history).
:* '''Resource allocation.''' Always reserve the max resources your job might use. Please make some effort to choose the amount of RAM (otherwise your job might crash), number of cores (usually 0.5 or 1 per thread, depending on workload), and time limit you actually need, with a bit of extra as a buffer. OTOH, try not to use excessive values because this makes it hard to schedule jobs efficiently. You can additionally restrict the RAM used by your program (at least on a per-process basis) from inside your job script with <code>ulimit -Sv</code>, or equivalently inside a python script with <code>resource.setrlimit()</code>, or externally with the <code>prlimit</code> command, especially if you want different limits per process (this might be necessary if your processes get killed by the kernel's OOM killer rather than adjusting its own RAM usage).
:* '''Threads.''' If you have a multithreaded job, you might want to limit the number of threads to something like 1 or 2 per core reserved, or reserve one core per thread or two. The simplest way to do this is usually to use the <code>-c</code> with a value that is double the number of threads (e.g. if you want 4 cores/task, use <code>-c 8</code>). Slurm sees each core as being 2 CPUs due to hyperthreading, however, your program might not use hyperthreading well. Many multithreaded programs will default to the number of CPUs they see on the system, and are not aware of scheduled resources. We are now forcing CPU affinity, so jobs with too many threads should no longer interfere with other jobs (but might hurt their own performance).
:* '''SIMD jobs / job arrays.''' If you are running many instances of the same job with different data or settings, please don't just launch tons of separate jobs in a loop. Use a [https://slurm.schedmd.com/archive/slurm-20.11.9/job_array.html job array] because they are easier to monitor, manage, and cancel. Be sure to set a slot limit (% notation) to avoid flooding the queue and allow others to use the resources too — as a rule of thumb, you should be using less than 25% of any in-demand resources such as GPUs. It's good for there to always be some idle resources in case someone needs to test something quickly, etc., using a small amount of resources. Also, please run such jobs at lower priority (using qos or <code>--nice</code>) when possible, or otherwise communicate directly with other users in case there's a problem. See the [https://github.coecis.cornell.edu/ics-research/ics-cluster-script-examples ics-research/ics-cluster-script-examples repository on COECIS Github] for an example.
:* '''Job priority / nice.''' Please follow the guidelines for QOS level, and use <code>--nice</code> as applicable. Keep in mind that if everyone runs at the highest priority all the time, the priority levels will become useless. See above.
:* '''Storage performance.''' For jobs with significant I/O requirements, please use the BeeGFS filesystem for input and output data, not $HOME. Single-pass data can be accessed on BeeGFS directly. If reading/writing data multiple times, it's probably best to work in $TMPDIR (copying input data and code at the start of the job, and copying results at the end); binaries (programs and libraries) will likely perform best if copied to $TMPDIR (create a job-specific subdirectory), or run from $HOME. This is because BeeGFS doesn't use the native page cache on the client side (even though the server-side caching is really good for access to the same data by multiple clients). Be sure to clean up $TMPDIR when done.
:* '''$HOME I/O throttling.''' If you must access significant data from $HOME, please throttle the bandwidth, especially if you have many jobs running at the same time. You can do this by using <code>rsync</code> to copy the data to/from the local $TMPDIR (create a job-specific subdirectory and remember to clean it up when done), with the <code>--bwlimit</code> option (instead of accessing the data directly, or copying it with <code>cp</code>). Note that the units are KB/s by default. $HOME is net network-limited at about 100MB/s from the atlas partition and 1GB/s from aida (in aggregate), so make sure each job only uses a small fraction of this, depending on the number of jobs that might do so at the same time (keep in mind access by other users too). ''Saturating these network links can affect the performance of the scheduler, all jobs, and interactive use, even if it's not obvious that these access much data from there.''
:* '''Interactive use.''' It is best to do your code development and initial testing on your own desktop (with smaller datasets or models), and only use pseudoterminal jobs (<code>srun --pty</code>) for final compatibility and script testing (note, you don't have to use <code>--pty</code> if you don't need terminal features; without it you just get a basic console). Then run your real experiments using batch jobs (using job arrays if applicable). If you must work interactively, make sure you're running on a compute node (not the head node) with <code>srun</code>. Please be sure to '''exit your shell to release the resources''' when you're not actively using it (e.g. if you have a class, meeting, lunch, or go home for the night); also '''be sure that your session has not been terminated when left open before running new tasks''', as this will result in tasks running on the head node, and possibly crashing the head node and making the cluster inaccessible. If your ssh session to the head node gets disconnected, or if you close the window without exiting the job, please '''log back in and verify the job has terminated, and either cancel it or reconnect to the already running job (using [https://slurm.schedmd.com/archive/slurm-20.11.9/sattach.html sattach] or <code>srun --jobid</code>) as is appropriate; don't just start a new job while the old one is still holding resources'''. Please don't choose an excessive time limit and leave your session open to hold resources. If you can't get resources you need for interactive use because someone has flooded the queue, you can ask them to cancel their jobs, and teach them to use job arrays, etc., correctly to avoid this.
:* '''Interactive use with multiple windows.''' If you work interactively, or want to interact with a batch job, you can first create your allocation with <code>salloc --no-shell</code>, or <code>srun --pty</code> (assuming you want a pseudoterminal, and not a plain console). Then you can create a new job step in that job allocation (in a new terminal window, e.g., in <code>tmux</code> running on the head node) with something like <code>srun --jobid ### --pty -s -G0 bash</code>. Here, <code>--jobid</code> tells it to run under the specified job allocation, <code>--pty</code> gives you a pseudoterminal, <code>-s</code> lets it oversubscribe the allocated CPUs, and <code>-G0</code> tells it not to request GPUs for that job step (GPUs can't be oversubscribed). You can also connect to the console (stdin/stdout) for a running job step with <code>sattach</code>. You might use this to watch the output of a batch job, or create a separate monitoring job step (perhaps a task that oversubscribes resources, and just outputs resource information periodically), and use <code>sattach</code> to watch that. You can also <code>ssh</code> to a node on which you have a running job, and your shell will run within the allocation, but you might get unexpected results if you have multiple jobs running there.
:* '''Code development/testing/debugging.''' Keep your code in a repository in the [https://it.coecis.cornell.edu/github/ COECIS Github Enterprise], under the [https://github.coecis.cornell.edu/ics-research/ ics-research] organization (adjust permissions as appropriate). As you implement changes and test/debug on your personal machine, this will make it easy to push those changes to the cluster, as well as make it easy to keep track of changes as you make them, and keep track of multiple development paths or versions using branches. Simply push your changes locally, and pull them from the cluster. Use Anaconda or similar to set up your environment in order to avoid most incompatibilities between environments. Also, it will likely help you to include command-line options early on to switch between CPU and GPU use, and between shorter small-data small-model runs and full-scale runs. That way you can test quickly on your personal machine, as well as do a quick test for compatibility or script issues on the cluster (in many cases even if all the GPUs are in use — just to a CPU-only test) before running a long experiment.
:* '''Long-running jobs / checkpoint-and-resume.''' Where possible, please avoid long jobs. It is generally possible to checkpoint and resume most jobs (by saving the state manually or using functions provided by the libraries you use), so please do so. For example, you might set a 2 hour wall-time limit, but checkpoint your job after an hour, terminate your script, and resume it in a new job (you can requeue from your script, and use job dependencies to manage this, or use a mechanism for job array tasks look for the next work that needs to be done). Note that any checkpointing features you might find advertised by Slurm, Singularity, etc. are probably experimental, so the point here is to save the state and resume yourself. Shorter jobs are best because they allow other people's jobs to make progress, higher priority jobs to run, quicker access for interactive use, and in general let resources get scheduled more efficiently. Checkpointing also helps you recover from errors without losing as much work. Remember, checkpoints should go on the BeeGFS filesystem (and definitely not in $TMPDIR, since you might resume on a different machine).

== User Profiles == 

How your profile configuration files are used can be confusing, due to the way ssh and Slurm work. Assuming you use the <code>bash</code> shell (note this is different if invoked using the alias <code>sh</code> — see the <code>man bash</code>):
:* The '''profile''' files are loaded at '''interactive login''', but not in every subshell. So /etc/profile, and ~/.bash_profile, ~/.bash_login, or ~/.profile should contain settings that get propagated to subshells, or aren't needed in subshells.
:* The '''bashrc''' files are loaded in '''every interactive shell''' (if the user profile is configured properly), and so ought to contain things that don't propagate to subshells (or don't need to), but don't do lots of extra work.
:* When starting an '''interactive login shell''', it reads /etc/profile (and in turn /etc/profile.d/*), followed by the first user file it finds out of: ~/.bash_profile, ~/.bash_login, and ~/.profile . 
:* When starting an '''interactive non-login shell''', it reads ~/.bashrc. It doesn't load /etc/bashrc, unless a command to do so explicitly appears in ~/.bashrc.
:* When using '''ssh''' to connect to the '''head node''', or any other node, you get an '''interactive login shell''' (loading both profile and .bashrc).
:* <s>When using '''rsh''' to connect to a '''compute node''' from the head node, you get an '''interactive login shell''' (loading both profile and .bashrc).</s>
:* When '''Slurm''' runs a job script submitted using '''sbatch''' or '''srun''', you get '''no shell''', and neither profile nor .bashrc are loaded. In most cases, the environment (shown by <code>env</code>) at submission time is used as the execution context by default.
:* When starting an '''interactive job''' in '''Slurm''' using '''srun --pty''', the type of shell and config files '''depend on the command''' passed to srun:
:** '''srun --pty /bin/bash''' will result in an '''interactive non-login shell''', in a pseudo-terminal on the compute node, reading only ~/.bashrc.
:** '''srun --pty /bin/bash -l'''  will result in an '''interactive login shell''', in a pseudo-terminal on the compute node, reading /etc/profile, etc/profile.d/*, and one of the user profile files. '''This is the recommended usage.'''
:* When starting an allocation in '''Slurm''' using '''salloc''' (and the default command), the '''default shell''' ('''interactive non-login''') is started on the '''head node''' (so hostname will show the head node, rather than any assigned compute node). This loads ~/.bashrc but not profile.

=== Profile tips===

:* It's easy for user config files to be missing or broken. Compare your files to the default ones in /etc/skel/ to fix anything missing, in particular:
:** '''~/.bash_profile''' should have lines that load ~/.bashrc, and add $HOME/.local/bin and $HOME/bin to PATH. Note that ~/.bash_profile would override ~/.profile if present and if the shell is <code>bash</code>, so be careful about that.
:** '''~/.bashrc''' should have lines that load /etc/bashrc (which in turn loads /etc/profile.d/*).
:** Without those instructions in bashrc and bash_profile, your environment might be significantly different 
:** You might also be interested in the defaults for zsh, ksh, and emacs (or at least copy them over if missing).
:* Your '''default shell''' is probably <code>/bin/sh</code> which can have legacy behavior, but <code>bash</code> is recommended, and some tools might assume that's what you're using. You can check your default shell with <code>echo $SHELL</code>, and the list of available ones with <code>chsh -l</code>. However, it is set through CAC's Active Directory, so you can only change it to <code>bash</code> (or your preferred shell) by submitting a ticket to CAC (not with <code>chsh</code>). This is the shell you see when using <code>ssh</code> or <code>salloc</code>.
:** One type of legacy behavior is that <code>sh</code> login shells will look for <code>.profile</code>, not <code>.bash_profile</code>, while a new user's <code>$HOME</code> will come with <code>.bash_profile</code>. This is because the OS config assumes people use <code>bash</code>, which CAC's user account system overrides this to <code>sh</code>.
:* If properly configured, and/or if you use <code>bash -l</code> for <code>--pty</code> interactive jobs, the default prompt on the cluster should show your username and the hostname of the current node. 
:* If you typically work interactively on compute nodes, you might want to add information to the command prompt, by setting '''PS1''' in ~/.bashrc. In most cases, the default is <code>[\u@\h \W]\\$ </code> (showing username, hostname, working directory suffix). You might want to add Slurm job information, for example $SLURM_JOB_ID, $SLURM_JOB_NODELIST, or any of the other SLURM environment variables. You can run commands to get things like the job end time. You can also add colors to this to make it easier to read. Example:
:** <code>PS1="[ \u@\h \$([ \$SLURM_JOB_ID ] && printf \"\$SLURM_JOB_ID \$SLURM_JOB_NODELIST $(squeue -h -j $SLURM_JOB_ID -o %e) \")\W ]\\$ "</code>
:** <code>PS1="\[\e[1;33m\][ \[\e[1;32m\]\u\[\e[1;33m\]@\[\e[1;32m\]\h \$([ \$SLURM_JOB_ID ] && printf \"\[\e[1;36m\]\$SLURM_JOB_ID \[\e[1;32m\]\$SLURM_JOB_NODELIST \[\e[1;36m\\]$(squeue -h -j $SLURM_JOB_ID -o %e) \")\[\e[1;31m\]\W \[\e[1;33m\]]\\$\[\e[m\] "</code>

== Help ==
:* Submit questions or requests at [https://www.cac.cornell.edu/help help] or by sending email to: [mailto:help@cac.cornell.edu help@cac.cornell.edu]. Please include AIDA in the subject area.
:* Password resets and changes: https://www.cac.cornell.edu/services/myacct.aspx

=== Account requests ===

To request an account on AIDA with prior permission of the cluster owner, fill out the CAC userid request form for the project:

:* https://www.cac.cornell.edu/services/external/RequestCACid.aspx?ProjectID=bs54_0001

For access to the GPU resources (aida partition), first request access to AIDA using the form above (if you haven't already). Then request additional access with the very similar form (Cornell NetID users only):

:* https://www.cac.cornell.edu/services/external/RequestCACid.aspx?ProjectID=rab38_0001

For users without a NetID, a ticket must be submitted to CAC to have the user added to the rab38_0001 group manually (once they have an AIDA account).
