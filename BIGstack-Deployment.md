The Broad-Intel Genomics Stack (BIGstack) includes a set of services designed to run genomics workflows. BIGstack is validated to run on a full install of 64-bit CentOS 7.3.1611 (Core), along with the specified versions of the pre-requisites and BIGstack services listed below. This guide covers instructions for deploying cluster mode, which requires administrator privileges. 

If you want to set BIGstack up in local mode, detailed instructions are available in the BIGstack User Guide [here](https://github.com/Intel-HLS/BIGstack/wiki/Deploying-BIGstack-in-Local-Mode#deploying-bigstack-in-local-mode). The setup for local mode is minimal.

## Pre-Requisites
The pre-requisites listed below are used in the different cluster modes. Please see the instructions in the following sections for the mode you want to set up.

<table width="0">
  <caption><strong><em>Table 1 Required Software and Configurations for BIGstack Deployment</em></strong></caption>
<tbody>
<tr>
<td width="190">
<p><strong>Pre-Requisite </strong></p>
</td>
<td width="190">
<p><strong>Version </strong></p>
</td>
<td width="400">
<p><strong>Function </strong></p>
</td>
<td width="400">
<p><strong>Notes</strong></p>
</td>
</tr>
<tr>
<td width="190">
<p><a href="https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#create-cromwell-user">Create Cromwell User</a></p>
</td>
<td width="190">
<p>&nbsp;</p>
</td>
<td width="400">
<p>Required to run Cromwell service.</p>
</td>
<td rowspan="2" width="400">
<p>Pre-requisite system configuration (across all nodes).</p>
</td>
</tr>
<tr>
<td width="190">
<p><a href="https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#designate-shared-directory">Designated Shared Directory</a></p>
</td>
<td width="190">
<p>&nbsp;</p>
</td>
<td width="400">
<p>Required for Cromwell file access.</p>
</td>
</tr>
<tr>
<td width="190">
<p><a href="https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#git">Git</a></p>
</td>
<td width="190">
<p>1.8</p>
</td>
<td width="400">
<p>A version control system for tracking changes to the open-sourced BIGstack services.</p>
</td>
<td rowspan="4" width="400">
<p>Pre-requisite software using standard installation and configuration, to be installed on the application node of the appliance.</p>
</td>
</tr>
<tr>
<td width="190">
<p><a href="https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#java">Java</a></p>
</td>
<td width="190">
<p>1.8</p>
</td>
<td width="400">
<p>Required to run Cromwell.</p>
</td>
</tr>
<tr>
<td width="190">
<p><a href="https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#sbt">SBT</a></p>
</td>
<td width="190">
<p>0.13.15</p>
</td>
<td width="400">
<p>Required to compile Cromwell.</p>
</td>
</tr>
<tr>
<td width="190">
<p><a href="https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#mysql">MySQL</a></p>
</td>
<td width="190">
<p>5.6.36</p>
</td>
<td width="400">
<p>Used by Cromwell for persistent storage.</p>
</td>
</tr>
<tr>
<td width="190">
<p><a href="https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#docker">Docker</a></p>
</td>
<td width="190">
<p>17.0.4.0-ce</p>
</td>
<td width="400">
<p>[Optional] Used by Cromwell to run containerized jobs.</p>
</td>
<td rowspan="3" width="400">
<p>Pre-requisite services using customized installation and configuration (to be custom-installed on both application node and all compute nodes, see details below).</p>
</td>
</tr>
<tr>
<td width="190">
<p><a href="https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#htcondor">HTCondor</a></p>
</td>
<td width="190">
<p>8.6.1</p>
</td>
<td width="400">
<p>Used by Cromwell as a scheduler to run jobs (specifically while using Cromwell's HTCondor backend).</p>
</td>
</tr>
<tr>
<td width="190">
<p><a href="https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#slurm">SLURM</a></p>
</td>
<td width="190">
<p>17.02.7</p>
</td>
<td width="400">
<p>Used by Cromwell as a scheduler to run jobs (alternately, can run HTCondor).</p>
</td>
</tr>
<tr>
<td width="190">
<p><a href="https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#cromwell">Cromwell</a></p>
</td>
<td width="190">
<p>29</p>
</td>
<td width="400">
<p>Workflow execution engine for BIGstack.</p>
</td>
<td width="400">
<p>Cromwell installation with configuration changes (installed on the application node).</p>
</td>
</tr>
</tbody>
</table>

The following sections describe the various pre-requisites and other software and services that must be installed to use BIGstack.

## Pre-Requisite Installation and Configuration Instructions
Software packages and services like Git, Java, SBT and MySQL can be installed and configured normally using the yum software package manager. These software packages do not require any additional configuration for BIGstack, and are only installed on the application node of the appliance being used.

To set up Docker and a job scheduler (HTCondor or SLURM), please follow the additional information provided below for guidance to configure BIGstack. Also note that some of the installation methods are specific to a cluster mode setup and some additional configuration may be necessary.

### Create Cromwell User
To continue with deployment, create a Cromwell user (named `cromwell`) in all cluster nodes. The user needs to have the same user ID and group ID across all nodes. Intel recommends using LDAP to handle this, but manual user creation is also acceptable.

### Designate Shared Directory
To continue with deployment, you need to have a network-shared directory that is available across all nodes. The directory needs to be owned by the Cromwell user and readable by all users (mode 755 is recommended). This directory can be set up using any network sharing system, such as NFS or Lustre.

### Git
To install Git, run this command: `yum install git`

**Smoke Test** \
To confirm that your installation of Git was successful, run this command: `git --version` \
If it returns the installed version of Git (1.8.x), the installation was successful.

### Java
To install Java, run this command: `yum install java-1.8.0-openjdk java-1.8.0-openjdk-devel`

**Smoke Test** \
To confirm that your installation of Java was successful, run this command: `java -version` \
If the system returns the installed version of Java (`1.8.x`), the installation was successful.

### SBT
To install SBT, run these commands:
1. `curl https://bintray.com/sbt/rpm/rpm | tee /etc/yum.repos.d/bintray-sbt-rpm.repo` 
1. `yum install sbt`\
This creates a repository descriptor for SBT under: `/etc/yum.repos.d/bintray-sbt-rpm.repo` and installs SBT. 

**Smoke Test** \
To confirm that your installation of SBT was successful, run this command: `sbt sbt-version` \
If the system returns the installed version of SBT (`0.13.x`), the installation was successful.

### MySQL
To install MySQL, follow these steps:
1. Run these commands:
    1. `wget http://repo.mysql.com/mysql-community-release-el7-5.noarch.rpm`
    1. `rpm -ivh mysql-community-release-el7-5.noarch.rpm`
    1. `yum install mysql-server`
    1. `systemctl start mysqld`
    1. `systemctl enable mysqld`
1. Optional: run this command to configure security: `/usr/bin/mysql_secure_installation`\
For information on setting Cromwell to use MySQL to store persistent data, see [Cromwell](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#cromwell).

**Smoke Test** \
To confirm that your installation of MySQL was successful, run these commands:
1. `mysql --version` \
If MySQL is running correctly, the system returns the current instance version.
1. `systemctl status mysql` \
If MySQL is running correctly, the system returns the status of MySQL.

### Docker
In cluster mode, Docker must be installed and configured on the application node **and on each of the compute nodes.**

To install and configure Docker, follow these steps:
1. If necessary, run this command to install yum-utils: `yum install -y yum-utils device-mapper-persistent-data lvm2`
1. Run these commands: 
    1. `yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo` \
    This sets up a Docker installation for yum. 
    1. `yum install docker-ce` 
    1. `systemctl start docker` 
    1. `usermod -aG docker <username>` \
    This adds the cromwell user to the Docker group.
1. Log out and log in again to apply the Docker group assignment.

**Smoke Test** \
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
 
### Job Schedulers: HTCondor or SLURM
BIGstack currently supports two job schedulers - HTCondor and SLURM. If you intend on using SLURM, we only provide minimal support with respect to configuring SLURM for Cromwell.

### HTCondor
In cluster mode, install HTCondor so that it treats the application node as the central manager and each of the compute nodes are treated as executor nodes.

To install HTCondor, run these commands:
1. `cd /etc/yum.repos.d`
1. `wget http://research.cs.wisc.edu/htcondor/yum/repo.d/htcondor-stable-rhel7.repo`
1. `yum install condor-all`
1. `systemctl start condor`
1. `systemctl enable condor`

To configure HTCondor in cluster mode, follow these steps:
1. Download the HTCondor configuration file at https://github.com/Intel-HLS/BIGstack/blob/master/config_files/HTCondor/condor_config.app-node and copy it to `/etc/condor/condor_config` on the application node.
1. Edit these two lines of the configuration file from step 1 to refer to your installation (for more
information, see the comments above each line):
    ```
    UID_DOMAIN = <domain>
    DedicatedScheduler=”DedicatedScheduler@<appnode_id_address>
    ```
1. Download the HTCondor configuration file at https://github.com/Intel-HLS/BIGstack/blob/master/config_files/HTCondor/condor_config.comp-node.
1. Edit these three lines of the configuration file from step 3 to refer to your installation (for more information, see the comments above each line):
    ```
    CONDOR_HOST = <APPNODE-IP-ADDR>
    UID_DOMAIN = <YOUR-DOMAIN>
    DedicatedScheduler="DedicatedScheduler@<APPNODE-IP-ADDR>"
    ```
1. Copy this edited configuration file from step 3 to `/etc/condor/condor_config` of all the compute nodes.
1. Run this command: `systemctl restart condor`

**Smoke Test**\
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
 
### SLURM
For BIGstack cluster mode, we followed the blog post at https://bitsanddragons.wordpress.com/2016/08/22/slurm-on-centos-7/ to set up SLURM. To configure SLURM, we modified `slurm.conf` and `slurmdbd.conf` to match the requirements of BIGstack setup. The `slurmdbd.conf` file is optional, and is used for archiving records with MySQL.

These two sample configuration files are available at https://github.com/Intel-HLS/BIGstack/tree/master/config_files/SLURM. Place these files in the appropriate locations in your cluster.

To configure SLURM, we made the following changes:
1. In `slurm.conf`, make the following changes: 
    1. Line 12: set `ControlMachine=<hostname>`. Change `hostname` to the correct host name. 
    1. Lines 76 and 78: change log file locations to meet your requirements, if necessary. 
    1. Line 93: add comma-separated node names on the second-to-last line (whichever nodes are part of the SLURM system). 
    1. Line 94: set `PartitionName = "abc"` to match `{String queue = "abc"}` in the Cromwell config file (Line 353).
1. In `slurmdbd.conf`, set lines 36 and 37 to point to the correct MySQL instance (`hostname username, password`).

## BIGstack Basic Setup
At this point, all the above pre-requisites needed for BIGstack are installed, and if the workflow execution engine is installed as described below, it enables users to submit workflows and monitor them. This is useful for quick development, testing and benchmarking in a cluster environment.

### Cromwell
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
    1. In line 220, substitute `HTCondor` for `Local`:
       ```scala
       backend{
       default = "Local"
       ```
    1. Copy the HTCondor section from 
   https://github.com/broadinstitute/cromwell/blob/29_hotfix/cromwell.examples.conf#L375-L433 and insert it into the reference.conf between line 221 and 222. 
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
       String queue = "debug"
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

### E2E Smoke Test (Hello World Workflow)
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
1. Run these commands to submit and monitor with Cromwell: 
    1. `curl -v http://127.0.0.1:8000/api/workflows/v1 –F wdlSource=@/path/to/HelloWorld.wdl –F workflowInputs=@/path/to/HelloWorld.json` \
    This submits the workflow. 
    1. `curl -v http://127.0.0.1:8000/api/workflows/v1/{WFID}/status` \
    Use the WFID provided by the response above to check the status of the workflow. 

## BIGstack Accelerated Setup With Intel Arria 10 FPGA PCIe Card
This section provides details for an administrator to setup custom hardware (like FPGA) as part of BIGstack and allow users to accelerate part of their workflows.

### Software Installation
This section covers all required software tools for use with an Intel Arria FPGA PCle card: Intel Quartus Prime Pro and the Intel FPGA RTE for OpenCL. Quartus Prime Pro is necessary for reprogramming the hardware configuration of the board, and the FPGA RTE allows OpenCL applications to run on the board.

**Note**: A BASH-based terminal is required because a particular setup script is only compatible with that shell.

#### Intel Quartus Prime Pro
**Note**: If you already have Quartus Prime Pro installed on your host PC, please disregard this part of the guide.

Quartus Prime Pro is a fully featured design suite for working with Intel FPGAs. In this guide, however, it is only used as an aid to load hardware images onto accelerator boards.

To install Quartus Prime Pro, follow these steps:
1. If you don't already have a myAltera account, go to <https://www.altera.com/myaltera> and create one.
1. Locate your Quartus tools license activation code. This code may have come bundled with your custom accelerator board or directly from Intel PSG.
1. Log on to the Self Service Licensing Center at <http://www.altera.com/license> using your myAltera account.
1. If you don't see Quartus listed, click the _Don't see your Products? Find it with your License Activation Code_ link.
1. Enter the license activation code you retrieved in step 2.
1. Select all available entries and click _Activate Selected Products_.
1. Follow the activation process to obtain your license file.
1. Go to the Intel FPGA Download Center at <http://dl.altera.com>.
1. Click the _Design Software_ menu option and then click _Quartus Prime Pro Edition_.
1. Make sure the Linux OS option is selected. If you are using the Nallatech 385A board, choose the 16.1 release. If you are using the Inspur F10A board, choose the 17.0 release.
1. Open the _Quick Start Guide document_ listed under _Download and install instructions_.
1. Follow the instructions under section 1.2 of the document to install the software package on your host PC.
1. Open Quartus Prime Pro verify that version 16.1.2 build 203 is being used. If not, then go back to the download page and get all missing updates.

#### Intel FPGA Runtime Environment for OpenCL
The Intel FPGA Runtime Environment (RTE) is a subset of the Intel FPGA SDK (Software Development Kit) for OpenCL. Like Quartus Prime Pro, it is a pre-requisite for using a custom accelerator board.

**Note**: If you need to develop and compile OpenCL kernels, then the Intel FPGA SDK must be installed. See <https://www.altera.com/opencl> for more details. Additionally, the RTE and the SDK should not be installed on the same host PC.

**Download**\
To download the RTE installer onto your host PC, follow these steps:
1. Go to the Intel FPGA Download Center at <http://dl.altera.com>.
1. Click the _Design Software_ menu option and then click _Intel FPGA SDK for OpenCL_.
1. Make sure the release version is set to 16.1 if you are using the Nallatech 385A or 17.0 if you are using the Inspur F10A.
1. Select _Direct Download_ as the download method.
1. Select _RTE_ and click the _Download_ button next to _Intel FPGA Runtime Environment for OpenCL Linux x86-64 RPM_.
1. Save the file onto your host PC.

**Configuration**\
To install the RTE onto your host PC, follow these steps:
1. Ensure that you have sudo or root privileges on the host PC.
1. Open a terminal window in your Linux OS environment.
1. Run the following command  to install the Linux OS kernel source: `sudo yum install kernel-devel`
1. Run the following command to install the Linux OS kernel headers: `sudo yum install kernel-headers --disableexcludes=all`
1. Go to the directory containing the RTE installer.
1. Run the following command to install the RTE: `sudo rpm -ivh aocl-rte-<version>.x86_64.rpm`
The RTE installs in the default location (e.g. `/opt/altera/aocl-rte`).

**Verification**\
The version utility command can be used to verify that the OpenCL software version matches what was selected during the download phase.
* From your terminal prompt, run the following utility command: `aocl version`
For a successful installation, you should see output similar to what's shown below:
    ```
    aocl <version>.<build> (Intel(R) FPGA Runtime Environment for OpenCL(TM), Version <version> Build <build>, Copyright (C) <year>
    Corporation)
    ```
* If the installation was unsuccessful, trying running the steps in the configuration section again.

### Hardware Installation
This section provides installation instructions for two custom accelerated boards: the Nallatech 385A and the Inspur F10A. This procedure assumes that you have the BSP files that match the board you're using. If not, you need to contact Nallatech or Inspur to obtain the correct BSP. Additionally, the full directory path of the `board.env.xml` BSP file is referred to as `BSP_LOC` from this point onwards. For example, if the `board.env.xm`l is in `/go/to/bsp` then `BSP_LOC` is `/go/to/bsp`.

**Note**: The remainder of this section assumes you are using the `/etc/profile.d/aocl.sh` file to store board-specific environment variables and commands. If you wish to only allow the current user board access, then use `~/.bashrc` instead.

#### Nallatech 385A
**Note**: It is critical that the Nallatech BSP release being used is compatible with Quartus Prime Pro 16.1.2 build 203. Otherwise, you might encounter problems when performing the steps described below.

1. Ensure that the host PC is turned off.
1. Plug the 385A into one of your host PC's PCIe 3.0 x8 slots.
1. Find the JTAG to USB cable and connect the JTAG side to the connector located on the board.
1. Connect the USB side to the an available port on the host PC.
1. Turn on the host PC.
1. Open a terminal window and run the following commands:
    1. `export AOCL_BOARD_PACKAGE_ROOT="BSP_LOC"`
    1. `source $ALTERAOCLSDKROOT/init_opencl.sh`
    1. `aocl install`
    1. `sudo cp BSP_LOC/nalla_pcie.acd /opt/Altera/OpenCL/Boards`
    1. `sudo cp ${ALTERAOCLSDKROOT}/Altera.icd /etc/OpenCL/vendors`
1. Go to the `BSP_LOC/hardware/p385a_sch_ax115` directory.
1. Run this command: `perl flash_recovery.pl base.aocx`
1. After the flash programming completes, perform a full power cycle on the host PC so that the new image can load from flash into the FPGA. Please note that this is not a regular reboot of the machine; a proper shutdown and reboot is required.

#### Inspur F10A
**Note**: It is critical that the Inspur BSP release being used is compatible with Quartus Prime Pro 17.0.2 build 297. Otherwise, you might encounter problems when performing the steps described below. Also, there is a set of additional files that are required. The instructions below assume these files are in a directory referred to as `AUX_LOC`.

1. Ensure the host PC is turned off.
1. Plug the F10A into one of your host PC's PCIe 3.0 x8 slots.
1. Find the USB ByteBlaster II cable and connect the JTAG side to the connector located on the board.
1. Connect the USB side to an available port on the host PC.
1. Turn on the host PC.
1. Add the following lines to your `/etc/profile.d/aocl.sh` file:
    ```
    export AOCL_BOARD_PACKAGE_ROOT="BSP_LOC"
    source $ALTERAOCLSDKROOT/init_opencl.sh
    ```
1. Log out of the current OS session and log back in with the same user so that changes to the environment take effect.
1. Open a terminal window and run this command to install the driver: `aocl install`
1. Go to the `AUX_LOC` directory.
1. Run this command to convert base.sof to base.jic: `quartus_cpf -c conv_base.cof`
1. Run this command: `quartus_pgm -c 1 -m jtag -o "P;AS_SFL.sof@2"`
1. Run this command to set the JTAG clock frequency: `jtagconfig --setparam 1 JtagClock 6M`
1. Run this command: `quartus_pgm -c 1 -m jtag -o "PVB;base.jic@2"`
1. After the flash programming completes, perform a full power cycle on the host PC so that the new image can load from flash into the FPGA. Please note that this is not a regular reboot of the machine; a proper shutdown and boot up is required.

#### Verification
From your terminal prompt, run the following command: `aocl diagnose`

This gives you a list of installed devices on your machine. The output below is an approximation of what appears on your screen:

    aocl diagnose: Running diagnostic from ALTERAOCLSDKROOT/board/<board_name>/<platform>/libexec
    Verified that the kernel mode driver is installed on the host machine.
    Using board package from vendor: <board_vendor_name>
    Querying information for all supported devices that are installed on the host machine ...
    device_name Status Information
    acl0 Passed <descriptive_board_name>
    PCIe dev_id = <device_ID>, bus:slot.func = 02:00.00,
    at Gen 3 with 8 lanes.
    FPGA temperature=43.0 degrees C.
    acl1 Passed <descriptive_board_name>
    PCIe dev_id = <device_ID>, bus:slot.func = 03:00.00,
    at Gen 3 with 8 lanes.
    FPGA temperature = 35.0 degrees C.
    Found 2 active device(s) installed on the host machine, to perform a full diagnostic on a specific device, please run
    aocl diagnose
    <device_name>
    DIAGNOSTIC_PASSED

Assuming your board shows `device acl0`, this verifies the PCIe BSP and hardware: `aocl diagnose acl0`

### FPGA PairHMM Driver
Each HaplotypeCaller within a GATK instance calls PairHMM on batches of reads and haps via the GKL interface `shacc::calculate()`. This interface is implemented in the PairHMM Shared Accelerator (SHACC) client in the `gkl_pairhmm_shacc` library. The client writes the batch data to the shared memory, and alerts the PairHMM SHACC driver (which is a separate process) when there is data available. The driver then reads the data, and calls the OpenCL PairHMM FPGA kernel, contained in the bit stream file `pairhmm.aocx`, to perform the actual computation on the FPGA chip. Upon completion, the driver alerts the client, which reads the results from the shared memory and sends them back to the GKL process that made the original call.

<p align="center">
  <strong><em>Figure5 FPGA PairHMM Driver Architecture</em></strong><br />
  <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Diag_BIGstack_FPGAPairHMMDriver.png">
</p>

### Smoke Test
Before proceeding, you must install the AOCL runtime environment. More specifically, the `aocl-rte` RPM package must be installed in the system.

To confirm your installation was successful, follow these steps:  
1. **Download the Intel FPGA PairHMM RPM package**\
Contact your local Intel support team to receive the Intel FPGA PairHMM RPM file. The RPM file will be available at <https://downloadcenter.intel.com> in the future.
1. **Install the Intel FPGA PairHMM RPM package**\
Run the following command to install Intel FPGA PairHMM package: `sudo rpm -ivh intel-fpga-pairhmm-<board>-<version>.x86_64.rpm` \
Where, for example, `<board>` would be nalla_pcie for the Nallatech 385A board. \
This command installs the Intel FPGA PairHMM collateral in `/opt/intel/fpga/pairhmm`, creates environment scripts in `/etc/profile.d`, and configure and start the Intel FPGA PairHMM driver systemd service.
1. **Test the Intel FPGA PairHMM installation**\
When testing the installation for the first time, start a new bash shell to ensure the environment is setup correctly. To test the installation, follow these steps:
    1. Check the status of the Intel FPGA PairHMM driver service: `systemctl status intel-pairhmm-driver`
      Example output: `intel-pairhmm-driver.service - FPGA PairHMM driver service`
          ```
          Loaded: loaded (/etc/systemd/system/intel-pairhmm-driver.service; enabled; vendor preset: disabled)
          Active: active (running) since Thu 2017-10-26 11:15:01 EDT; 39min ago
          Main PID: 102505 (bash)
          CGroup: /system.slice/intel-pairhmm-driver.service
          |-- bash /opt/intel/fpga/pairhmm/nallatech-385a/private/run_driver
          |-- /opt/intel/fpga/pairhmm/nallatech-385a/private/pairhmm_driver
          ```
    1. Run the Intel FPGA PairHMM standalone test `${INTEL_FPGA_PAIRHMM_ROOT}/run_test` 
      Example output:
         ```
          [INFO] Reading test data from stdin
          [INFO] Batch 0
          [INFO] FPGA_PAIRHMM_MIN_BATCH = 0
          [INFO] FPGA BATCH PERFORMANCE 4586106 CELLS : 3.8609 GCUPS
          [INFO] BATCH RESULTS: 396 tests: ALL PASS
          ...
          [INFO] Batch 337
          [INFO] FPGA BATCH PERFORMANCE 62628 CELLS : 0.2215 GCUPS
          [INFO] BATCH RESULTS: 26 tests: ALL PASS
          [INFO] TOTAL TESTS = 553918 : 553918 PASS 0 FAIL
          [INFO] FPGA MAX BATCH PERFORMANCE = 37.085907 GCUPS
          [INFO] FPGA OVERALL PERFORMANCE 16493371319 CELLS : 26.2904 GCUPS
          ```

### Smoke Test with Cromwell, HTCondor and test WDL/JSON 
This smoke test provides the changes that need to be made to the job-scheduler HTCondor, workflow engine Cromwell to run FPGA based WDL workflow using BIGstack.

To confirm you installation was successful, follow these steps:

1. Configure HTCondor nodes with FPGAs\
Add the following lines to the end of the `/etc/condor/condor_config` file for the nodes that has the FPGA:
    ```
    HasFPGA = True
    STARTD_ATTRS = $(STARTD_ATTRS) HasFPGA
    ```
1. Restart HTCondor on these specific nodes\ 
    Use the following command: `systemctl restart condor`
1. Configure Cromwell to add FPGA functionality to WDLs\
Step 7.ii in [Cromwell]() section enabled HTCondor backend functionality for Cromwell. In your local `reference.conf` file, make the following changes within HTCondor section to enable FPGA functionality for WDLs. 
    1. Add a variable `String? require_fpga` to the runtime-attributes section. 
    1. Add the following code to the `submit = """` and `submit-docker = """` sections before their respective `chmod 755 ${script}` lines:
       ```
       REQ_FPGA_STRING="${nativeSpecs}"
       ENV_FPGA_STRING="" 
          if [ "${require_fpga}" == "yes" ]; then
             REQ_FPGA_STRING="TARGET.HasFPGA == 1"
             if [ "${nativeSpecs}" != "" ]; then
                REQ_FPGA_STRING="$REQ_FPGA_STRING && ( ${nativeSpecs} )"
             fi
             ENV_FPGA_STRING="LD_LIBRARY_PATH=/opt/altera/aocl-rte/board/nalla_pcie/linux64/lib:/opt/altera/aocl-rte/host/linux64/lib:/opt/intel/fpga/pairhmm/nallatech-385a/client;FPGA_PAIRHMM_MIN_BATCH=1000000"
          fi
       ```   
       **Note**: The paths mentioned in the `ENV_FPGA_STRING` might be different for your environment.
    1. Modify `requirements=${nativeSpecs}` to `requirements=$REQ_FPGA_STRING` in both `submit = """` and `submit-docker = """` sections
    1. Add a line `environment=$ENV_FPGA_STRING` below requirements in both `submit = """` and `submit-docker = """` sections.
       **Note**: For both requirements and environment, you are now passing a `BASH` variable to Cromwell.
1. Restart Cromwell by killing any existing service, and following the instructions in Step 9.iii in [Cromwell](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#cromwell). 
1. Submit the smoke test workflow
    1. Create a file named `host_pairhmm.wdl` with the following content:
       ```
       task hphmm {
         	command {
       		   env \
       		   && \
       		   /opt/intel/fpga/pairhmm/nallatech-385a/client/run_test
       	    }
       	    runtime {
       		   require_fpga: "yes"
       	    }
       }
       workflow host_pairhmm {
       	  call hphmm
       }
       ``` 
    1. Create a file named host_pairhmm.json with the following content:
       ```
       {    
       }
       ```
    1. Submit the workflow to Cromwell Service by running the following command:
       ```bash
       curl -v -XPOST http://127.0.0.1:8000/api/workflows/v1 -F wdlSource=@host_pairhmm.wdl -F workflowInputs=@host_pairhmm.json
       ```
#### NEXT: [Admin Troubleshooting](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Troubleshooting)