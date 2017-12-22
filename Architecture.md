Broad-Intel Genomics Stack (BIGstack) operates in two modes:
* **Local mode**: A simple version of BIGstack that runs on a single system and does not require extensive administrator-level setup.
* **Cluster mode**: The full version of BIGstack, which can be used by multiple users on multiple machines.
 
This chapter explains both modes, their components, and what each component does.
 
## Local Mode
For users who only want to develop and test workflows, Intel recommends using the latest release of Cromwell. This setup is called local mode. In this mode, the software is installed on a user’s computer (rather than a large server rack), and no login is required.

<p align="center">
  <strong><em>Figure 1 BIGstack Local Mode Software Architecture</em></strong><br />
  <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Diag_BIGstack_Architecture-SingleUserMode.png">
</p>

BIGstack local mode architecture consists of:
* **Cromwell**: Users submit workflows to the Cromwell execution engine. These workflows are composed in the form of Workflow Description Language (WDL) files, and make use of numerous Intel-optimized tools including the Genomics Kernel Library (GKL), and GenomicsDB.
* **Compute Resources**: The resources available on the local machine.
* **File System**: The file system on the local machine.

Local mode is ideal for:
1. **Testing workflows before submitting them to a standard BIGstack instance.** \
Best practice when testing workflows is to do so using a small dataset and a less resource-intensive instance of BIGstack rather than a full cluster mode instance on a large computing stack.
2. **Trying out BIGstack by running one of Broad’s workflows.** \
If a user wants to see how BIGstack works by experimenting with a pre-written workflow (such as the Broad Institute's Best Practices workflows, local mode enables them to do so without setting up a full standard instance (which requires configuration of LDAP and other administrative tasks).

In local mode, Cromwell runs as a stand-alone application.

Download the latest release of Cromwell (v29) from:
https://github.com/broadinstitute/cromwell/releases/download/29/cromwell-29.jar and use the command-line interface described here: https://github.com/broadinstitute/cromwell#commandline-usage

## Cluster Mode
When a system must serve multiple users or run multiple workflows simultaneously, more complex hardware and software are required. This setup is called cluster mode. In this mode, the software is installed on one or more hardware racks (see [Intel BIGstack Reference Hardware](https://github.com/Intel-HLS/BIGstack/wiki/Intel-BIGstack-Reference-Hardware#intel-bigstack-reference-hardware)).

BIGstack cluster mode can be configured in two ways:
* **Basic**: In this setup, users submit workflows directly to Cromwell. This setup is ideal where CLI is sufficient and no authentication mechanism on the BIGstack components is required. It is also more suitable for benchmarking and testing the system’s performance.
* **Accelerated**: This setup consists of everything in cluster mode basic, plus a specially-configured Intel Arria 10 FPGA PCIe Card used to accelerate Genomics workflows for higher performance. This is the most advanced installation of BIGstack available.

The cluster mode basic architecture is shown in Figure 2. Users log in and then submit workflows straight to Cromwell using a command line interface.

<p align="center">
  <strong><em>Figure 2 BIGstack Cluster Mode Basic Architecture</em></strong><br />
  <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Diag_BIGstack_Architecture-ClusterBasic.png">
</p>

Cluster mode basic consists of:
* **Compute Node Stack**: This stack includes the hardware used for the computing tasks described in workflows.
* **Shared File System**: The file system holds datasets (both inputs and outputs), applications (both dockerized and regular installs), and other files. When a workflow has completed, the submitting user can then access the resulting output(s) in the file system.
* **Cromwell**: Users submit workflows to the Cromwell execution engine. These workflows are composed in the form of Workflow Description Language (WDL) files, and make use of numerous Intel-optimized tools including the Genomics Kernel Library (GKL) and GenomicsDB.
* **Job Scheduler**: When a user submits a workflow, Cromwell directs the job scheduler, for example HTCondor, to schedule the workflow’s tasks using available compute nodes. HTCondor handles the allocation of tasks among the compute node stack, making sure that tasks are scheduled based on application requirements. Cromwell and HTCondor also make it possible to run multiple workflows concurrently, such as a batch of processes or multiple users submitting workflows at the same time.

Cluster mode accelerated is similar to cluster mode basic, with the addition of an **Intel Arria 10 FPGA PCIe Card** to each compute node, and configuring Cromwell and HTCondor to submit the respective tasks of the WDL workflows to the nodes with FPGA.

#### NEXT: [Reference Hardware](https://github.com/Intel-HLS/BIGstack/wiki/Intel-BIGstack-Reference-Hardware)