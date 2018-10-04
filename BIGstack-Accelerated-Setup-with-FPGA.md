### BIGstack Accelerated Setup With FPGA
This section provides details for an administrator to setup custom hardware (like FPGA) as part of BIGstack and allows users to accelerate part of their workflows.

BIGstack currently supports Intel PAC A10 card, Nallatech 385A, and Inspur F10A. This page has been updated to support the latest Intel PAC A10. If you need support for installing and setting up Nallatech/Inspur cards, please go [here](https://github.com/Intel-HLS/BIGstack/wiki/Installation-Support-for-Nallatech-385A-and-Inspur-F10A-FPGA-cards). 

There are two main sections to this Guide:
1. [Installing the Intel PAC A10 Card](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Accelerated-Setup-with-FPGA#installing-the-intel-pac-a10-card)
1. [Installing the pairHMM FPGA Driver](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Accelerated-Setup-with-FPGA#installing-the-pairhmm-fpga-driver)

### Installing the Intel PAC A10 card

These instructions assume we are setting up a new compute node with a new Rush Creek card on a cluster.

1. Go to (https://www.intel.com/content/www/us/en/programmable/solutions/acceleration-hub/acceleration-stack.html) and select the Software tab
1. Follow links in **“Acceleration Stack for Runtime”** section to download the archive file for Acceleration Stack 1.1
1. Select Resources tab
1. Download **“Intel Acceleration Stack Quick Start Guide for Intel Programmable Acceleration Card with Intel Arria 10 GX FPGA”** document from the “FPGA Designer” section
1. Go through sections 1 to 5 in the guide and make sure to only follow instructions that apply to Acceleration Stack for Runtime (RTE)
1. Download **“OpenCL on Intel Programmable Acceleration Card with Intel Arria 10 GX FPGA Quick Start User Guide”** document
1. Go through sections 1 to 4 in the guide and make sure to only follow instructions that apply to Acceleration Stack for Runtime (RTE)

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

If the above workflow succeeds, all the necessary pre-requisites are installed correctly.  Proceed to the [20K-Sample Test](https://github.com/Intel-HLS/BIGstack/wiki/20K-Sample-Test).  The 20K-Sample Test is the final step in the Admin Guide, and ensures WDLs can successfully pull from datasets on the shared folder and execute a workflow on that data.

#### NEXT: [20K Sample Test](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Troubleshooting)