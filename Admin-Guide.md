* [Overview](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide#overview)
* [Minimum System Requirements](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide#minimum-system-requirements)
* [Infrastructure Setup](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide#infrastructure-setup)
   * [List of Pre-Requisites](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide#list-of-pre-requisites)
   * [Install and Configuration](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide#install-and-configuration)
   * [FPGA Install (Optional)](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Accelerated-Setup-with-FPGA)
* [Install GATK & Other Tools](https://github.com/Intel-HLS/BIGstack/wiki/Install-GATK-&-Other-Tools)

## Overview

All software components in this install are available open source.  Intel has installed and benchmarked the specific software versions listed in Table 1 below.  This guide walks through minimum required hardware, install of pre-requisites, and installing GATK.  See Figure 2 below for an overview of the Software Architecture.  

## Minimum System Requirements

|                            | Requirement                                                                                                          | Note                                                                                            |
|----------------------------|----------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| CPU                        | (2x)   Intel® Xeon® Gold Processors per node                                                                         | Genome   throughput linearly correlated to CPU core count; >20 cores per CPU is   recommended   |
| Memory                     | 192GB per   compute node                                                                                             |                                                                                                 |
| Expansion Cards [Optional] | (1x)   Intel® PAC® w/Arria® 10 GX FPGA per compute node                                                              |                                                                                                 |
| Local Storage              | Either (1x) 2TB NVMe  SSD per node for single WGS testing  OR (4x) 4TB NVMe SSDs per node for WGS throughput testing | Required   for local scratch                                                                    |
| OS Drive                   | (2x) 480GB SSD per node                                                                                         | For   local OS  and   applications                                                              |
| Storage                    | Shared   File System (Lustre preferred) with 35TB storage per compute node                                           |                                                                                                 |

## Infrastructure Setup

An overview of the BIGstack Software Architecture is provided in Figure 2.  Once all the pre-requisites and tools are installed, users use Cromwell to submit Workflow Description Language (WDL) jobs to the job scheduler via the command line.  

As part of BIGstack, Intel has created WDLs for running Broad Best Practices workflows on High Performance Computing (HPC) clusters.  Links to these WDLs, and instructions for running them on BIGstack, are provided in the User Guide.  For a detailed description of WDLs and Cromwell, please see the Broad Institute documentation [here](https://software.broadinstitute.org/wdl/documentation/).

<p align="center">
    <strong><em>Figure 2:  BIGstack Software Architecture</em></strong><br />
    <img src="https://github.com/Intel-HLS/BIGstack/blob/master/images/SW-Arch-Diagram.png">
</p>

### List of Pre-Requisites
The pre-requisites listed below are used in the different cluster modes. Please see the instructions in the following sections for the mode you want to set up.

| Pre-Requisite  | Version     | Function                                                                                                                                                      | Install On                                  |
|----------------|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------|
| [Git](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide#git)            | 1.8         | A version control system for tracking changes to the open-sourced BIGstack services.                                                                          | Application Node                            |
| [Java](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide#java)           | 1.8         | Required to run Cromwell.                                                                                                                                     | Application Node                            |
| [SBT](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide#sbt)            | 0.13.15     | Required to compile Cromwell.                                                                                                                                 | Application Node                            |
| [MySQL](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide#mysql)          | 5.6.36      | Used by Cromwell for persistent storage.                                                                                                                      | Application Node                            |
| [Docker](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide#docker)         | 17.0.4.0-ce | Used  by Cromwell to run introductory Tutorial.  Can also be used to run full workflows.   If no internet connection, see Docker install instructions below.  | Application & Compute Nodes                 |
| [HTCondor](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide#htcondor)       | 8.6.1       | Used by Cromwell as a scheduler to run jobs (specifically while using Cromwell's HTCondor backend).                                                           | Application & Compute Nodes                 |
| [SLURM](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide#slurm)          | 17.02.7     | Used by Cromwell as a scheduler to run jobs (alternately, can run HTCondor).                                                                                  | Application & Compute Nodes                 |
| [Cromwell](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide#cromwell)       | 29          | Workflow execution engine for BIGstack.                                                                                                                       | Application Node with configuration changes |


The following sections describe the various pre-requisites and other software and services that must be installed to use BIGstack.

### Install and Configuration
_Git, Java, SBT, and MySQL can be installed and configured normally using the yum software package manager. These software packages do not require any additional configuration for BIGstack and are only installed on the application node of the appliance being used._

#### Create Cromwell User
To continue with deployment, create a Cromwell user (named `cromwell`) in all cluster nodes. The user needs to have the same user ID and group ID across all nodes. Intel recommends using LDAP to handle this, but manual user creation is also acceptable.

#### Designate Shared Directory
To continue with deployment, you need to have a network-shared directory that is available across all nodes. The directory needs to be owned by the Cromwell user and readable by all users (mode 755 is recommended). This directory can be set up using any network sharing system, such as NFS or Lustre.

#### Git
To install Git, run this command: `yum install git`

**Smoke Test:**
To confirm that your installation of Git was successful, run this command: `git --version` \
If it returns the installed version of Git (1.8.x), the installation was successful.

#### Java
To install Java, run this command: `yum install java-1.8.0-openjdk java-1.8.0-openjdk-devel`

**Smoke Test:**
To confirm that your installation of Java was successful, run this command: `java -version` \
If the system returns the installed version of Java (`1.8.x`), the installation was successful.

#### SBT
To install SBT, run these commands:
1. `curl https://bintray.com/sbt/rpm/rpm | tee /etc/yum.repos.d/bintray-sbt-rpm.repo` 
1. `yum install sbt`\
This creates a repository descriptor for SBT under: `/etc/yum.repos.d/bintray-sbt-rpm.repo` and installs SBT. 

**Smoke Test:**
To confirm that your installation of SBT was successful, run this command: `sbt sbtVersion` \
If the system returns the installed version of SBT (`0.13.x` or higher), the installation was successful.

#### MySQL
To install MySQL, follow these steps:
1. Run these commands:
    1. `wget http://repo.mysql.com/mysql-community-release-el7-5.noarch.rpm`
    1. `rpm -ivh mysql-community-release-el7-5.noarch.rpm`
    1. `yum install mysql-server`
    1. `systemctl start mysqld`
    1. `systemctl enable mysqld`
1. Optional: run this command to configure security: `/usr/bin/mysql_secure_installation`\
For information on setting Cromwell to use MySQL to store persistent data, see [Cromwell](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#cromwell).

**Smoke Test:**
To confirm that your installation of MySQL was successful, run these commands:
1. `mysql --version` \
If MySQL is running correctly, the system returns the current instance version.
1. `systemctl status mysql` \
If MySQL is running correctly, the system returns the status of MySQL.

#### Docker 
**{OPTIONAL}**

Docker is used to run the introductory 20K Sample Test, and can be used to run full Broad Best Practices Workflows.  WDLs optimized by Intel for HPC clusters do not utilize Docker because of scalability issues with WGS throughput testing.  

Docker is recommended for quick setup, especially on single node systems.  Experienced bioinformaticists, however, can install tool binaries and skip containerization. 

Users who cannot (or choose not to) install Docker can proceed to [Job Scheduler install](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide#job-scheduler).

Docker must be installed and configured on the application node **and on each of the compute nodes.**  To install and configure Docker, follow these steps:

1. If necessary, run this command to install yum-utils: `yum install -y yum-utils device-mapper-persistent-data lvm2`
1. Run these commands: 
    1. `yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo` \
    This sets up a Docker installation for yum. 
    1. `yum install docker-ce` 
    1. `systemctl start docker` 
    1. `usermod -aG docker <username>` \
    This adds the cromwell user to the Docker group.
1. Log out and log in again to apply the Docker group assignment.

**Smoke Test:**
To confirm that your installation of Docker was successful, follow these steps:
1. Run this command: `docker run hello-world` \
If Docker is running correctly, the system pulls the docker image, returns a greeting message,
and the smoke test is complete. \
If the system returns the error `Unable to find image ‘hello-world:latest’` locally,
continue to step 2.
1. Create a folder for Docker at `/etc/systemd/system/docker.service.d`
1. In that folder, create a file `/etc/systemd/system/docker.service.d/http-proxy.conf`
1. Add the proxy information to that file in the following format:
    ```
    [Service]
    Environment="HTTP_PROXY=<proxy_host>:<proxy_port>"
    ```
1. Run these commands: 
    1. `systemctl daemon-reload` \
    This flushes changes. 
    1. `systemctl restart docker`
1. Return to step 1 and retry the smoke test.
 
#### Job Scheduler
**HTCondor or SLURM**:  BIGstack currently supports two job schedulers - HTCondor and SLURM.  While there are install and configuration instructions for both below, the troubleshooting guide and helpful commands sections only cater to HTCondor.

Thus far in the install process, most applications (with the exception of Docker) have been installed on the Application Node.  The job scheduler and accompanying configuration files will need to be installed on both the Application node and each of the Compute Nodes.  

Figure 3 provides a Quick Reference Guide for which applications and which files need to be installed where on the cluster.  

<p align="center">
    <strong><em>Figure 3:  Directory Quick Reference Guide</em></strong><br />
    <img src="https://github.com/Intel-HLS/BIGstack/blob/master/images/Directory-Quick-Reference.png">
</p>

Please refer back to Figure 3 as need be throughout the rest of the Admin Guide.

##### Install HTCondor
In cluster mode, install HTCondor so that it treats the application node as the central manager and each of the compute nodes is treated as executor nodes.

To install HTCondor, run these commands:
1. `cd /etc/yum.repos.d`
1. `wget http://research.cs.wisc.edu/htcondor/yum/repo.d/htcondor-stable-rhel7.repo`
1. `yum install condor-all`
1. `systemctl start condor`
1. `systemctl enable condor`

To configure HTCondor, follow these steps:
1. Download the HTCondor **application node** configuration file at https://github.com/Intel-HLS/BIGstack/blob/master/config_files/HTCondor/condor_config.app-node and copy it to `/etc/condor/condor_config` on the application node.

    1. Edit these two lines of the configuration file from step 1 to refer to your installation (for more
information, see the comments above each line):
       ```
       UID_DOMAIN = <domain>
       DedicatedScheduler=”DedicatedScheduler@<appnode_id_address>
       ```
1. Download the HTCondor **compute nodes** configuration file at https://github.com/Intel-HLS/BIGstack/blob/master/config_files/HTCondor/condor_config.comp-node.

    1. Edit these three lines of the configuration file from step 2 to refer to your installation (for more information, see the comments above each line):
       ```
       CONDOR_HOST = <APPNODE-IP-ADDR>
       UID_DOMAIN = <YOUR-DOMAIN>
       DedicatedScheduler="DedicatedScheduler@<APPNODE-IP-ADDR>"
       ```
1. Copy this edited **compute nodes** configuration file from step 2 to `/etc/condor/condor_config` of all the compute nodes.
1. Run this command: `systemctl restart condor`

**Smoke Test:**
To confirm that your installation of HTCondor was successful, follow these steps:
1. Run this command: `condor_status` \
If HTCondor is running correctly, it returns the number of machines available.
1. Change the working directory to somewhere in the network-shared directory (see [Designate Shared Directory](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#designate-shared-directory)). For example, `cd /cluster_share/smoke_test`. 
1. Create a shell script file date.sh with the following contents
    ```
    #!/bin/sh
    echo $(date -u)
    ```
1. Create an HTCondor descriptor file named print_date.submit with the following contents:
    ```
    Executable = /bin/sh
    Arguments = date.sh
    Universe = vanilla
    Output = date.out
    Log = date.log
    Queue
    ```
1. Submit a job to HTCondor by running this command: `condor_submit print_date.submit`
1. Verify that the job shows up in `condor_q` or `condor_history` and that the output file date.log exists in the current directory.
 
##### Install SLURM
For BIGstack cluster mode, we followed the blog post at https://bitsanddragons.wordpress.com/2016/08/22/slurm-on-centos-7/ to set up SLURM. To configure SLURM, we modified `slurm.conf` and `slurmdbd.conf` to match the requirements of BIGstack setup. The `slurmdbd.conf` file is optional, and is used for archiving records with MySQL.

These two sample configuration files are available at https://github.com/Intel-HLS/BIGstack/tree/master/config_files/SLURM. Place these files in the appropriate locations in your cluster.

To configure SLURM, we made the following changes:
1. In `slurm.conf`, make the following changes: 
    1. Line 12: set `ControlMachine=<hostname>`. Change `hostname` to the correct host name. 
    1. Lines 76 and 78: change log file locations to meet your requirements, if necessary. 
    1. Line 93: add comma-separated node names on the second-to-last line (whichever nodes are part of the SLURM system). 
    1. Line 94: set `PartitionName=verylong Default=NO LLN=YES` to match `{String queue = "long"}` in the Cromwell config file (Line 353).
    1. Add a line after 94 to set `SelectTypeParameters=CR_LLN`. \
       **(iv)** and **(v)** enables SLURM to support LLN (least loaded node) scheduling. This results in SLURM jobs being allocated in a round robin fashion across available nodes, as opposed to filling up one node first before allocating jobs on another node.

1. In `slurmdbd.conf`, set lines 36 and 37 to point to the correct MySQL instance (`hostname username, password`).

#### Cromwell
Cromwell is the workflow management system developed by the Broad Institute for scientific workflows.

**Note:** If this is your first time following this procedure, continue to step 1. Otherwise, skip to step 2.

To install and configure Cromwell, follow these steps:
1. Set up Cromwell to use MySQL for storing job information by following these steps: 
    1. Create a MySQL user with the ability to create databases (it can be root). 
    1. As the user from step a, create a database named cromwell with the following command: 
`mysql -h localhost -u root -p -e 'CREATE DATABASE cromwell;'`
1. Download Cromwell release 29 from the GitHub website: https://github.com/broadinstitute/cromwell/releases/download/29/cromwell-29.jar
1. Copy the jar file from step 2 to `/var/cromwell/cromwell-29.jar`.
1. Download this Cromwell configuration file from the GitHub website:
https://raw.githubusercontent.com/broadinstitute/cromwell/29_hotfix/core/src/main/resources/reference.conf
1. Copy the configuration file (from step 4) to `/var/cromwell/reference.conf`
1. Edit the configuration file from step 5 in the following places: 
    1. Comment out the hsql section, lines 321-326:
       ```scala
       profile = "slick.jdbc.HsqldbProfile$"
       db {
       driver = "org.hsqldb.jdbcDriver"
       url = "jdbc:hsqldb:mem:${uniqueSchema};shutdown=false;hsqldb.tx=mvcc"
       connectionTimeout = 3000
       }
       ``` 
    1. Copy the MySQL example below and insert it into reference.conf between lines 327 and 328:
       ```scala
       # mysql example
       profile = "slick.jdbc.MySQLProfile$"
       db {
       driver = "com.mysql.jdbc.Driver"
       url = "jdbc:mysql://localhost/cromwell?rewriteBatchedStatements=true"
       user = "user"
       password = "pass"
       connectionTimeout = 5000
       }
       ```
    1. After copying it, make the following changes: 
        * Replace `user` with the name of the user created in step 1.a above (e.g., root). 
        * Replace `pass` with the password of the user created in step 1.a above.\
    If HTCondor is your job scheduler of choice, proceed to step 7. If your job scheduler of choice is SLURM, skip to step 8, then proceed to step 9.
1. Edit the configuration file from step 5 in the following places: 
    1. In line 220, substitute `HtCondor` for `Local`:
       ```scala
       backend{
       default = "Local"
       ```
    1. Copy the HTCondor section from 
   https://github.com/broadinstitute/cromwell/blob/29_hotfix/cromwell.examples.conf#L375-L433 and insert it into the reference.conf between line 221 and 222. After pasting, the conf file should look like:
       ```scala
       backend{
       default = "HtCondor"
          providers {
              HtCondor {
              ...
              }
              Local {
              ...
              }
          }
       ```
    1. Update L315 to point to the shared file system:  
       ```scala
         root = "/cluster_share/cromwell-executions"
       ```
    1. Proceed to step 9.
1. SLURM Job Scheduler Backend Support - Edit the configuration file from step 5 in the following places: 
    1. In line 220, substitute `SLURM` for `Local`:
       ```scala
       backend{
       default = "Local
       ```
    1. Copy the SLURM section below and insert it into `reference.conf` between line 221 and 222.
       ```scala
       SLURM {
       actor-factory = "cromwell.backend.impl.sfs.config.ConfigBackendLifecycleActorFactory"
       config {
       root = "cromwell-slurm-exec"
       runtime-attributes = """
       Int runtime_minutes = 600
       Int cpu = 1
       Int memory_mb = 1024
       String queue = "long" 
       String? docker
       """
       submit = """
       sbatch -J ${job_name} -D ${cwd} -o ${out} -e ${err} -t ${runtime_minutes} -p ${queue} \
       ${"-n " + cpu} ${"--mem " + memory_mb} \
       --wrap "/bin/bash ${script}"
       """
       submit-docker = """
       sbatch -J ${job_name} -D ${cwd} -o ${cwd}/execution/stdout -e ${cwd}/execution/stderr \
       -t ${runtime_minutes} -p ${queue} ${"-n " + cpu} ${"--mem " + memory_mb} \
       --wrap "docker run --rm -i --entrypoint /bin/bash -v ${cwd}:${docker_cwd} ${docker} ${script}"
       """
       kill = "scancel ${job_id}"
       check-alive = "squeue -j ${job_id}"
       job-id-regex = "Submitted batch job (\\d+).*"
       }
       }
       ```
1. Run Cromwell by following these steps: 
    1. Log in to the cromwell user account (see [Create Cromwell User](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment/#create-cromwell-user)). 
    1. Change the working directory to the network-shared directory (see [Designate Shared Directory](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment/#designate-shared-directory)). For example, if the shared directory is called `/cluster_share`, run this command: `cd /cluster_share`. 
    1. To run Cromwell in the background, make sure that the Cromwell log file is writable by the cromwell user, then run this command:
       ```bash
       nohup java -jar -Dconfig.file=/var/cromwell/reference.conf /var/cromwell/cromwell-29.jar server 2>&1 >> 
       /var/cromwell/cromwell.log &
       ```
**Note**: If you want to run Cromwell in the foreground, run this command: `java -jar -Dconfig.file=/var/cromwell/reference.conf /var/cromwell/cromwell-29.jar server`

#### E2E Smoke Test (Hello World Workflow)
Once you have installed all the components necessary for your BIGstack configuration, test your system by following these steps:
1. Create a file named `HelloWorld.wdl` with the following content:
    ```
    task hello {
    	String name
    	command {
    		echo 'Hello ${name}!'
    	}
    	output {
    		File response = stdout()
    	}
    	runtime {
    		docker: "ubuntu"
    		memory: "2MB"
    		disk: "2MB"
    	}
    }
    workflow helloWorld {
    	call hello
    }
    ```
1. Create a file called HelloWorld.json with the following content:
    ```json
    {
       "helloWorld.hello.name": "World"
    }
    ```
1. Run these commands to submit and monitor with Cromwell.  
    1. `curl -v http://127.0.0.1:8000/api/workflows/v1 –F wdlSource=@/path/to/HelloWorld.wdl –F workflowInputs=@/path/to/HelloWorld.json` \
    This submits the workflow. 
    1. `curl -v http://127.0.0.1:8000/api/workflows/v1/{WFID}/status` \
    Use the WFID provided by the response above to check the status of the workflow. 
1. **If the submission throws an error, or if the status returns "Failed:"**
    1. Try manually typing in the curl command (as opposed to copy/paste)
    1. Unset proxies and re-submit.  Proxies can interfere with Cromwell.
    1. Use these commands to troubleshoot cromwell and condor:
        * List all running HTCondor jobs:  `condor_q --all`
        * List all running Cromwell workflows:  `curl -vXGET localhost:8000/api/workflows/v1/query?status=Running`
        * Check that no Cromwell workflows are running:  `curl -vXGET localhost:8000/api/workflows/v1/query?status=Running`
        * Abort a specific workflow:  `curl -vXPOST localhost:8000/api/workflows/v1/{WFID}/abort`
    1. Additional troubleshooting support can be found in the [Cromwell Documentation](https://cromwell.readthedocs.io/en/develop/tutorials/HPCIntro/) maintained by the Broad Institute.
      
When the above workflow succeeds, all the necessary pre-requisites are installed correctly.  If setting up and using FPGA with BIGstack, continue to [FPGA Install (Optional)](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Accelerated-Setup-with-FPGA).  

If not using an FPGA, proceed to [Install GATK](https://github.com/Intel-HLS/BIGstack/wiki/Install-GATK-&-Other-Tools).  Installing GATK is the final step in the Admin Guide.

#### NEXT: [Install GATK](https://github.com/Intel-HLS/BIGstack/wiki/Install-GATK-&-Other-Tools)