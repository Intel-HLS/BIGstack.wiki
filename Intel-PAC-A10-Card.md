# Installing the Intel PAC A10 card

These instructions assume we are setting up a new compute node with a new Rush Creek card on a cluster.

## Pre-requisites
Choose a work directory, e.g., `/tools/work`, where we will put all installation files, etc. From this point, we will refer to this directory as `/tools/work`. 

1. **Install the AOCL SDK**. Download the Intel FPGA AOCL SDK from [here](http://dl.altera.com/opencl/?edition=pro). Make sure to select version 17.0. Put the downloaded file in `/tools/work`, unpack it and run the `setup_pro` script contained inside it. When prompted for the installation directory, we recommend providing `/tools/altera_pro/17.0.0.290`, which we will assume for the remainder of this document. For all other prompts, we used the defaults (except for the final two questions about creating desktop shortcuts and launching Quartus – Feel free to choose **NO** to both of those).
2. **Install the DCP RC BSP**. Please obtain a copy of the Intel PAC A10 BSP from Intel, and place it in `/tools/work`. Once there, copy it to `/tools/altera_pro/dcp_1_0_prc`
3. Obtain convenience scripts from Intel and place them in `/tools/work`. Use the following commands:
```
cp /tools/work/dcp.sh /tools/altera_pro/17.0.0.290/dcp.sh
cp /tools/work/setup.sh /tools/altera_pro/17.0.0.290/setup.sh
```
4. **Install BW2TK**. Obtain BW2TK RPM package from [this site](https://developer.bittware.com/software/release/bwtk-2017.5/linux/bw2tk-2017.5.el7.x86_64.rpm) and place it in `/tools/work`. Install along with dependencies using
```
yum localinstall /tools/work/bw2tk-2017.5.el7.x86_64.rpm
```
Reboot the machine.

## Installation steps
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
source /tools/altera_pro/fpga-env 17.0.0.290/dcp.sh
$DCP_LOC/opencl/opencl_bsp/linux64/libexec/setup_permissions.sh
cd $DCP_LOC/opencl
aocl program acl0 ./hello_world.aocx
aocl diagnose acl0
```

# Installing the PairHMM FPGA driver

In this section, we will install the PairHMM FPGA driver package and its pre-requisites.

## Pre-requisites

1. Install the AOCL RTE package, which can be [obtained here](http://dl.altera.com/opencl/?edition=pro). Simply install the RPM using
```
rpm -ivh /tools/work/aocl-rte-XXX.rpm
```
2. For RTE setup, copy the BSP directory to `/opt/altera/aocl-rte/board/pac_a10`:
```
cp -r /tools/altera_pro/dcp_1_0_prc/opencl/opencl_bsp /opt/altera/aocl-rte/board/pac_a10
```

## Install the Intel FPGA PairHMM RPM package

Obtain the Intel FPGA PairHMM driver package from Intel. Run the following command to install Intel FPGA PairHMM package:
```
rpm -ivh /tools/work/intel-fpga-pairhmm-pac_a10-1.1.3-1.x86_64.rpm
```
This command will install the Intel FPGA PairHMM collateral in `/opt/intel/fpga/pairhmm`, create environment scripts in `/etc/profile.d/`, and configure and start the Intel FPGA PairHMM driver systemd service.

Next, any user that will access the FPGA PairHMM driver must be in the `fpga` group. To add a user (e.g., `someuser`) to the group, run the following command:
```
sudo usermod -aG fpga someuser
```

## Test the Intel FPGA PairHMM installation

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
