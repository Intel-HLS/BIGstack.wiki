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
```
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
```
Assuming your board shows `device acl0`, this verifies the PCIe BSP and hardware: `aocl diagnose acl0`

**NEXT:** [Install and Test the FPGA PairHMM package](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment/_edit#install-the-intel-fpga-pairhmm-rpm-package)