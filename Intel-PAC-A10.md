*  These instructions assume we are setting up a new compute node with a new Rush Creek card on a cluster.
*  We noticed the server will spontaneously reboot when updating the firmware or flashing the blue bits, if the card is visible to the OS (Try: `lspci -d 8086:09c4`)
     * To deal with this issue, we "disable" the card from the OS point of view by flashing the blue bits and letting the server spontaneously reboot. After the reboot, the card should not be visible to lspci.

The following instructions assumes you have a shared file system setup at `/cluster_share` and the file system paths are relative to that. 

** QUESTION FOR ERNESTO _ WHERE DO WE SUGGEST USERS DOWNLOAD THESE FROM? **
1. Install the AOCL SDK. Change into the following directory: `/cluster_share/tools/dcp_rc_fpga/AOCL-pro-17.0.0.290-linux/`. Run the `setup_pro` script as root. When prompted for installation directory, I recommend we `/tools/altera_pro/17.0.0.290`, to be consistent with all of installations. For all other prompts we used the defaults (except for the final two questions about creating desktop shortcuts and launching Quartus – Feel free to choose **NO** to both of those).
1. Install the DCP RC BSP. Copy the BSP directory into the correct location. Copy `/cluster_share/tools/dcp_rc_fpga/dcp_1_0_prc/` to `/tools/altera_pro/dcp_1_0_prc/`
1. `cp /cluster_share/tools/dcp_rc_fpga/dcp.sh /tools/altera_pro/17.0.0.290/dcp.sh`
1. `cp /cluster_share/tools/dcp_rc_fpga/setup.sh /tools/altera_pro/17.0.0.290/setup.sh`
1. Install BW2TK. I put the RPM package in `/cluster_share/tools/dcp_rc_fpga/bw2tk-2017.5.el7.x86_64.rpm`. Install along with dependencies using `yum localinstall /cluster_share/tools/dcp_rc_fpga/bw2tk-2017.5.el7.x86_64.rpm`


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

**Install bw2tk**
```
sudo yum localinstall -y /tools/altera_pro/bw2tk/bw2tk-2017.5.el7.x86_64.rpm
```
Downloaded from: [https://developer.bittware.com/software/release/bwtk-2017.5/linux/bw2tk-2017.5.el7.x86_64.rpm](https://developer.bittware.com/software/release/bwtk-2017.5/linux/bw2tk-2017.5.el7.x86_64.rpm)
Reboot the machine at this time. (otherwise seeing "Segmentation fault" when running bwconfig without sudo).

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

**After every reboot**
```
source /tools/altera_pro/17.0.0.290/dcp.sh
$DCP_LOC/opencl/opencl_bsp/linux64/libexec/setup_permissions.sh
```

**Test OpenCL**
```
source /tools/altera_pro/fpga-env 17.0.0.290/dcp.sh
cd $DCP_LOC/opencl
aocl program acl0 ./hello_world.aocx
aocl diagnose acl0
```


** QUESTION TO ERNESTO _ WHERE ARE THESE FILES **

As a pre-requisite, you must install the AOCL RTE package, whose RPM is: `/cluster_share/tools/dcp_rc_fpga/aocl-rte-17.0.0-1.x86_64.rpm`. Simply install the RPM using
```
rpm -ivh aocl-rte-XXX.rpm
```

The instructions above also ask you to put the BSP directory in a specific location. The directory you must copy is /tools/altera_pro/dcp_1_0_prc/opencl/opencl_bsp, i.e.,

cp -r /tools/altera_pro/dcp_1_0_prc/opencl/opencl_bsp /opt/altera/aocl-rte/board/pac_a10

Finally, do NOT download the RPM from the Intel Download Center, as instructed by the Wiki, since that is for a different version of the BSP. Please find the PairHMM RPM file to install in /cluster_share/tools/dcp_rc_fpga/.

## Pre-requisites
Before proceeding, you must [install the AOCL runtime environment](https://github.com/Intel-HLS/GKL-FPGA/wiki/FPGA-Board-Setup-Guide). 

More specifically:

1. The `aocl-rte` RPM package must be installed in `/opt/altera/aocl-rte/`.
2. The FPGA Board BSP must be installed in `/opt/altera/aocl-rte/board/`.

| FPGA Card | BSP Location |
|-----------|--------------|
| Intel PAC A10 | `/opt/altera/aocl-rte/board/pac_a10` |
| Nallatech 385a | `/opt/altera/aocl-rte/board/nalla_pcie` |

## Download the Intel FPGA PairHMM RPM package

Contact your local Intel support team to receive the Intel FPGA PairHMM RPM file. The RPM file will be available at https://downloadcenter.intel.com in the future.

## Install the Intel FPGA PairHMM RPM package

Run the following command to install Intel FPGA PairHMM package:
```
rpm -ivh /cluster_share/tools/dcp_rc_fpga/intel-fpga-pairhmm-pac_a10-1.1.3-1.x86_64.rpm
```
where, for example, `<board>` would be `nalla_pcie` for the Nallatech 385A board.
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
