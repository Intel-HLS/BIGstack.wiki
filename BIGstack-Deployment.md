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
<p><b>Pre-requisite system configuration (across all nodes).</b></p>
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
<p><b>Pre-requisite software using standard installation and configuration, to be installed on the application node of the appliance.</b></p>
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
<p><b>[Optional]</b> Used by Cromwell to run containerized jobs.</p>
</td>
<td rowspan="3" width="400">
<p><b>Pre-requisite services using customized installation and configuration (to be custom-installed on both application node and all compute nodes, see details below).</b></p>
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
<p><b>Cromwell installation with configuration changes (installed on the application node).</b></p>
</td>
</tr>
</tbody>
</table>

The following sections describe the various pre-requisites and other software and services that must be installed to use BIGstack.

## Pre-Requisite Installation and Configuration Instructions
Software packages and services like Git, Java, SBT, and MySQL can be installed and configured normally using the yum software package manager. These software packages do not require any additional configuration for BIGstack and are only installed on the application node of the appliance being used.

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
If the system returns the installed version of SBT (`0.13.x` or higher), the installation was successful.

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

### Docker **{OPTIONAL}**
Docker is only required if your workflows use Docker. In BIGstack, we have found cluster scalability issues for throughput tests with Docker, hence the BIGstack workflows don't use Docker. 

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
In cluster mode, install HTCondor so that it treats the application node as the central manager and each of the compute nodes is treated as executor nodes.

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
    1. Line 94: set `PartitionName=verylong Default=NO LLN=YES` to match `{String queue = "long"}` in the Cromwell config file (Line 353).
    1. Add a line after 94 to set `SelectTypeParameters=CR_LLN`. \
       **(iv)** and **(v)** enables SLURM to support LLN (least loaded node) scheduling. This results in SLURM jobs being allocated in a round robin fashion across available nodes, as opposed to filling up one node first before allocating jobs on another node.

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
    1. In line 220, substitute `HtCondor` for `Local`:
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

If the above workflow succeeds, you can consider BIGstack basic setup is completed. For setting up and using FPGA with BIGstack, continue further in this documentation. If not, move onto to the [User Guide](https://github.com/Intel-HLS/BIGstack/wiki/Workflows-and-Data)


## BIGstack Accelerated Setup With FPGA
This section provides details for an administrator to setup custom hardware (like FPGA) as part of BIGstack and allows users to accelerate part of their workflows.

BIGstack currently supports Intel PAC A10 card, Nallatech 385A, and Inspur F10A. This page has been updated to support the latest Intel PAC A10. If you need support for installing and setting up Nallatech/Inspur cards, please go [here](https://github.com/Intel-HLS/BIGstack/wiki/Installation-Support-for-Nallatech-385A-and-Inspur-F10A-FPGA-cards). 

### Installing the Intel PAC A10 card

These instructions assume we are setting up a new compute node with a new Rush Creek card on a cluster.

### Pre-requisites
Choose a work directory, e.g., `/tools/work`, where we will put all installation files, etc. From this point, we will refer to this directory as `/tools/work`. 

1. **Install the AOCL SDK**. \
Download the Intel FPGA AOCL SDK from [here](http://dl.altera.com/opencl/?edition=pro). Make sure to select version 17.0. Put the downloaded file in `/tools/work`, unpack it and run the `setup_pro` script contained inside it. When prompted for the installation directory, we recommend providing `/tools/altera_pro/17.0.0.290`, which we will assume for the remainder of this document. For all other prompts, we used the defaults (except for the final two questions about creating desktop shortcuts and launching Quartus – Feel free to choose **NO** to both of those).
1. **Install the DCP RC BSP**. \
Please obtain a copy of the Intel PAC A10 BSP from Intel, and place it in `/tools/work`. Once there, copy it to `/tools/altera_pro/dcp_1_0_prc`
1. Obtain convenience scripts from Intel and place them in `/tools/work`. Use the following commands:
   ```
   cp /tools/work/dcp.sh /tools/altera_pro/17.0.0.290/dcp.sh
   cp /tools/work/setup.sh /tools/altera_pro/17.0.0.290/setup.sh
   ```
1. **Install BW2TK**. \
Obtain BW2TK RPM package from [this site](https://developer.bittware.com/software/release/bwtk-2017.5/linux/bw2tk-2017.5.el7.x86_64.rpm) and place it in `/tools/work`. Install along with dependencies using
   ```
   yum localinstall /tools/work/bw2tk-2017.5.el7.x86_64.rpm
   ```
1. Reboot the machine.

### Installation steps
Once the above is ready, use the following instructions.

**Setup the USB blaster**
```
sudo sh -c 'echo -e ATTR{idVendor}==\"09fb\", ATTR{idProduct}==\"6010\", MODE=\"666\"\\nATTR{idVendor}==\"09fb\", ATTR{idProduct}==\"6810\", MODE=\"666\" > /etc/udev/rules.d/90-usbblaster.rules'
sudo udevadm trigger
```

**Disable the PAC by flashing the blue bits**
```
source /tools/altera_pro/17.0.0.290/dcp.sh
cd /tools/altera_pro/dcp_1_0_beta/hw/blue_bits
quartus_pgm -m JTAG -o "pvbi;dcp_1_0.jic"
```
The server will spontaneously reboot during the flashing process.

**Map device in bw2tk**

The first step below might fail with `Error - 'remove' failed: Item not found` - OK to proceed at this point.
```
bwconfig --remove=0
bwconfig --scan=usb
bwconfig --add=usb --result=0
bwconfig --list
```

**Update the firmware**
```
cd /tools/altera_pro/dcp_1_0_prc
bwmonitor --dev=0 --type=bmc --write=1 --file=a10sa4-26815-fw.hex
```

**Flash the blue bits**
```
source /tools/altera_pro/17.0.0.290/dcp.sh
cd $DCP_LOC/hw/blue_bits
quartus_pgm -m JTAG -o "pvbi;dcp_1_0.jic"
```

**Power cycle the server**

*Note: A reboot is **NOT** sufficient. Please do a full power cycle.*

**Install FPGA driver and OPAE software**
```
source /tools/altera_pro/17.0.0.290/dcp.sh
cd $DCP_LOC/sw
sudo yum install -y opae-intel-fpga-drv-0.13.1.x86_64.rpm
sudo yum install -y opae-0.13.1-1.x86_64-libs.rpm
sudo yum install -y opae-0.13.1-1.x86_64-devel.rpm
sudo yum install -y opae-0.13.1-1.x86_64-tools.rpm
sudo ldconfig
```

**One time config and reboot**
```
source /tools/altera_pro/17.0.0.290/dcp.sh
$DCP_LOC/opencl/opencl_bsp/linux64/libexec/setup_permissions.sh
sudo reboot
```

**Test OpenCL**
```
source /tools/altera_pro/17.0.0.290/dcp.sh
$DCP_LOC/opencl/opencl_bsp/linux64/libexec/setup_permissions.sh
cd $DCP_LOC/opencl
aocl program acl0 ./hello_world.aocx
aocl diagnose acl0
```

### Installing the PairHMM FPGA driver

In this section, we will install the PairHMM FPGA driver package and its pre-requisites.

## Pre-requisites

1. Install the AOCL RTE package, which can be [obtained here](http://dl.altera.com/opencl/?edition=pro). Choose release version 17.0, and select the `Intel FPGA Runtime Environment for OpenCL Linux x86-64 RPM` file to download. Simply install the RPM using
   ```
   rpm -ivh /tools/work/aocl-rte-XXX.rpm
   ```
1. For RTE setup, copy the BSP directory to `/opt/altera/aocl-rte/board/pac_a10`:
   ```
   cp -r /tools/altera_pro/dcp_1_0_prc/opencl/opencl_bsp /opt/altera/aocl-rte/board/pac_a10
   ```

#### FPGA PairHMM Driver
Each HaplotypeCaller within a GATK instance calls PairHMM on batches of reads and haps via the GKL interface `shacc::calculate()`. This interface is implemented in the PairHMM Shared Accelerator (SHACC) client in the `gkl_pairhmm_shacc` library. The client writes the batch data to the shared memory, and alerts the PairHMM SHACC driver (which is a separate process) when there is data available. The driver then reads the data, and calls the OpenCL PairHMM FPGA kernel, contained in the bit stream file `pairhmm.aocx`, to perform the actual computation on the FPGA chip. Upon completion, the driver alerts the client, which reads the results from the shared memory and sends them back to the GKL process that made the original call.

<p align="center">
  <strong><em>Figure5 FPGA PairHMM Driver Architecture</em></strong><br />
  <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Diag_BIGstack_FPGAPairHMMDriver.png">
</p>

### Install the Intel FPGA PairHMM RPM package

Obtain the Intel FPGA PairHMM driver package from Intel. Run the following command to install Intel FPGA PairHMM package:
```
rpm -ivh /tools/work/intel-fpga-pairhmm-pac_a10-1.1.3-1.x86_64.rpm
```
This command will install the Intel FPGA PairHMM collateral in `/opt/intel/fpga/pairhmm`, create environment scripts in `/etc/profile.d/`, and configure and start the Intel FPGA PairHMM driver systemd service.

**NOTE: This file could be different for Nallatech/Inspur cards. Please contact your Intel representative for the right rpm.**

Next, any user that will access the FPGA PairHMM driver must be in the `fpga` group. To add a user (e.g., `someuser`) to the group, run the following command:
```
sudo usermod -aG fpga someuser
```

## Smoke Test the Intel FPGA PairHMM installation

1. Start a new bash shell to ensure the environment is setup correctly.

2. Check the status of the Intel FPGA PairHMM driver service:
```
systemctl status intel-pairhmm-driver
```
Example output:
```
intel-pairhmm-driver.service - FPGA PairHMM driver service
   Loaded: loaded (/etc/systemd/system/intel-pairhmm-driver.service; enabled; vendor preset: disabled)
   Active: active (running) since Thu 2017-10-26 11:15:01 EDT; 39min ago
 Main PID: 102505 (bash)
   CGroup: /system.slice/intel-pairhmm-driver.service
           |-- bash /opt/intel/fpga/pairhmm/nallatech-385a/private/run_driver
           |-- /opt/intel/fpga/pairhmm/nallatech-385a/private/pairhmm_driver
```

3. Run the Intel FPGA PairHMM standalone test
```
$INTEL_FPGA_PAIRHMM_ROOT/run_test
```
_Note: as mentioned above, you must be in the `fpga` group to run this command._

Example output:
```
[INFO] Reading test data from stdin
[INFO] Batch 0
[INFO] FPGA_PAIRHMM_MIN_BATCH = 0
[INFO] FPGA BATCH PERFORMANCE      4586106 CELLS :  3.8609 GCUPS
[INFO] BATCH RESULTS: 396 tests: ALL PASS
...
[INFO] Batch 337
[INFO] FPGA BATCH PERFORMANCE        62628 CELLS :  0.2215 GCUPS
[INFO] BATCH RESULTS: 26 tests: ALL PASS
[INFO] TOTAL TESTS = 553918 : 553918 PASS 0 FAIL
[INFO] FPGA MAX BATCH PERFORMANCE = 37.085907 GCUPS
[INFO] FPGA OVERALL PERFORMANCE  16493371319 CELLS : 26.2904 GCUPS
```

## Debugging the Intel FPGA PairHMM Driver Service

1. The `intel-pairhmm-driver` service **is not** `active(running)`

Run this command to view output from the `intel-pairhmm-driver` service and correct the issue:
```
sudo journalctl -xeu intel-pairhmm-driver
```

2. The `intel-pairhmm-driver` service **is** `active(running)`, but `$INTEL_FPGA_PAIRHMM_ROOT/run_test` does not run successfully

Run this command to restart the `intel-pairhmm-driver` service:
```
sudo systemctl restart intel-pairhmm-driver
```

### Smoke Test with Cromwell, HTCondor and test WDL/JSON 
This smoke test provides the changes that need to be made to the job-scheduler HTCondor, workflow engine Cromwell to run FPGA based WDL workflow using BIGstack.

To confirm your installation was successful, follow these steps:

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
             ENV_FPGA_STRING="LD_LIBRARY_PATH=/opt/altera/aocl-rte/board/pac_a10/linux64/lib:/opt/altera/aocl-rte/host/linux64/lib:/opt/intel/fpga/pairhmm/pac_a10/client;FPGA_PAIRHMM_MIN_BATCH=1000000"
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
       		   /opt/intel/fpga/pairhmm/pac_a10/client/run_test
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
       curl -v -XPOST http://127.0.0.1:8000/api/workflows/v1 -F workflowSource=@host_pairhmm.wdl -F workflowInputs=@host_pairhmm.json
       ```
#### NEXT: [Admin Troubleshooting](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Troubleshooting)