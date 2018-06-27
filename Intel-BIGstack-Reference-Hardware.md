This section describes the reference racks Intel recommends for use with Broad-Intel Genomics Stack (BIGstack). There are three recommended configurations. For a high-level comparison of these configurations, see table below.

<table width="0">
<caption><strong><em>Table 1 BIGstack Reference Racks</em></strong></caption>
<tbody>
<tr>
<td width="200">&nbsp;</td>
<td width="200">
<p align="center">
  <strong>Single Node</strong><br />
  <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Diag_BIGstack_SingleServer.png">
</p>
</td>
<td width="400">
<p align="center">
  <strong>Small Flexible 4 Compute Node Rack</strong><br />
  <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Diag_BIGstack_SmallFlexible8ComputeNodeRack.png">
</p>
</td>
<td width="400">
<p align="center">
  <strong>Medium Flexible 8 Compute Node Rack</strong><br />
  <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Diag_BIGstack_SmallFlexible8ComputeNodeRack.png">
</p>
</td>
<td width="400">
<p align="center">
  <strong>High Flexible 24 Compute Node Rack</strong><br />
  <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Diag_BIGstack_High24FlexibleComputeNodeRack.png">
</p>
</td>
</tr>
<tr>
<td rowspan="2" width="200">
<p>
  <strong>Compute</strong><br />
  <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Icon_BIGstack_Xeon.png">
</p>
</td>
<td width="200">
<p>2 x Intel® Xeon® Scalable Processors</p>
</td>
<td width="400">
<p>8 x Intel&reg; Xeon&reg; Scalable Processors</p>
</td>
<td width="400">
<p>16 x Intel&reg; Xeon&reg; Scalable Processors</p>
</td>
<td width="400">
<p>48 x Intel&reg; Xeon&reg; Scalable Processors</p>
</td>
</tr>
<tr>
<td width="200">
<p><br /> 1 x Intel&reg; PAC&reg; w/Arria10 GX FPGA Card</p>
</td>
<td width="400">
<p><br />[Optional] 4 x Intel&reg; PAC&reg; w/Arria10 GX FPGA Card</p>
</td>
<td width="400">
<p><br />[Optional]  8 x Intel&reg; PAC&reg; w/Arria10 GX FPGA Card</p>
</td>
<td width="400">
<p><br />[Optional]  24 x Intel&reg; PAC&reg; w/Arria10 GX FPGA Card</p>
</td>
</tr>
<tr>
<td width="200">
<p>
  <strong>Fast Local Storage</strong><br />
  <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Icon_BIGstack_IntelSSD.png">
</p>
</td>
<td width="200">
<p>28TB (7 x Intel&reg; SSD DC P4600 4TB)</p>
</td>
<td width="400">
<p>64TB (16 x Intel® SSD DC P4600 4TB)</p>
</td>
<td width="400">
<p>128TB (32 x Intel® SSD DC P4600 4TB)</p>
</td>
<td width="400">
<p>128TB (32 x Intel® SSD DC P4600 4TB)</p>
</td>
</tr>
<tr>
<td width="200">
<p><strong>Shared Storage </strong></p>
</td>
<td width="200">
<p>N/A</p>
</td>
<td width="400">
<p>High-availability Lustre<br /> ~ 440TB Storage Pool</p>
</td>
<td colspan="2" width="400">
<p>High-availability Lustre<br /> ~ 880TB Storage Pool</p>
</td>
</tr>
<tr>
<td width="200">
<p><strong>Network </strong></p>
</td>
<td width="200">
<p>N/A</p>
</td>
<td colspan="3" width="318">
<p>Data Network: 100Gbps Intel Omni-Path Fabric<br /> Management Network: 1Gbps</p>
</td>
</tr>
</tbody>
</table>

## BIGstack Single Node Server

The BIGstack Single Node Server is ideal for use with the cluster mode basic setup described in [Deployment - Cluster Mode Basic ](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#bigstack-basic-setup) when low cost and lower compute resources are required.

<table width="605">
<tbody>
<caption><strong><em>Table 2 BIGstack Single Node Server Compute System</em></strong></caption>
 <tr>
<td width="153">
<p>Chassis</p>
</td>
<td width="452">
<p>R2308WFTZS</p>
</td>
</tr>
<tr>
<td width="153">
<p>Server Board</p>
</td>
<td width="452">
<p>Intel&reg; S2600WFT (Wolf Pass)</p>
</td>
</tr>
<tr>
<td width="153">
<p>CPU</p>
</td>
<td width="237">
<p>Intel&reg; Xeon&reg; Gold 6152 Processor 22core 2.1GHz&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>Memory</p>
</td>
<td width="237">
<p>Micron* 2666 ECC 192GB&nbsp;</p>
</td>
</tr>
<tr>
<td width="153">
<p>Expansion Cards</p>
</td>
<td width="452">
<p>1 x Intel&reg; PAC&reg; w/Arria&reg; 10 GX FPGA</p>
</td>
</tr>
<tr>
<td width="153">
<p>Local Storage</p>
</td>
<td width="452">
<p>x7 Intel&reg; SSD DC P4600 4TB PCIe* HHHL</p>
</td>
</tr>
<tr>
<td width="153">
<p>OS Drive</p>
</td>
<td width="452">
<p>x2 Intel&reg; SSD DC S4500 480GB</p>
</td>
</tr>
</tbody>
</table>

## BIGstack Multi-Server Racks
There are three multi-server reference racks provided by Intel for use with BIGstack: 
* small flexible (4-node) rack
* medium flexible (8-node) rack
* high flexible (24-node) rack

The architecture of these racks is described below. 

The multi-server reference racks include a head node, an application node, and compute nodes in a high-density chassis. The head node is the terminal into the reference rack. The application node hosts any authentication service(s), job scheduler (HTCondor or SLURM), monitoring tools, workflow manager (Cromwell), and other tools and services. The application node does not run compute jobs requested by users. 

<table width="0"><caption><strong><em>Table 3 BIGstack Multi-Server Compute Infrastructure</em></strong></caption>
<tbody>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td width="500">
<p><strong>Small Flexible 4 Compute Node Stack</strong></p>
</td>
<td width="500">
<p><strong>Medium Flexible 8 Compute Node Stack </strong></p>
</td>
<td width="500">
<p><strong>High Flexible 24 Compute Node Stack</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td colspan="3" width="500">
<p style="text-align: center;"><strong>Gateway / Application Node</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>Chassis</p>
</td>
<td style="text-align: left;" colspan="3" width="500">
<p>R1304WFTYS</p>
</td>
</tr>
<tr>
<td width="400">
<p>Server Board</p>
</td>
<td style="text-align: left;" colspan="3" width="500">
<p>S2600WFT (Wolf Pass)</p>
</td>
</tr>
<tr>
<td width="400">
<p>CPU</p>
</td>
<td style="text-align: left;" colspan="3" width="500">
<p>Intel Xeon Scalable Gold 6152 22core 2.1GHz</p>
</td>
</tr>
<tr>
<td width="400">
<p>Memory</p>
</td>
<td style="text-align: left;" colspan="3" width="500">
<p>Micron* 2666 ECC 256GB</p>
</td>
</tr>
<tr>
<td width="400">
<p>Host Adapters</p>
</td>
<td style="text-align: left;" colspan="3" width="500">100HFA016LS Intel Omni-Path PCIe x16</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td width="500"><strong>4x Compute Flexible Node</strong></td>
<td style="text-align: left;" width="500">
<p><strong>8x Compute Flexible Node </strong></p>
</td>
<td style="text-align: left;" width="500">
<p><strong>8x Compute Flexible Node</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>Chassis</p>
</td>
<td style="text-align: left;" colspan="3" width="500">R2308WFTZS</td>
</tr>
<tr>
<td width="400">
<p>Server Board</p>
</td>
<td colspan="3" width="500">
<p>S2600WFT (Wolf Pass)</p>
</td>
</tr>
<tr>
<td width="400">
<p>CPU</p>
</td>
<td colspan="3" width="500">Intel Xeon Scalable Gold 6152 22core 2.1GHz&nbsp;</td>
</tr>
<tr>
<td width="400">
<p>Memory</p>
</td>
<td colspan="3" width="500">
<p>192GB DDR4-2666</p>
</td>
</tr>
<tr>
<td width="400">
<p>Local Storage</p>
</td>
<td width="500">x4 Intel&reg; SSD DC P4600 4TB PCIe HHHL</td>
<td width="500">
<p>x8 Intel&reg; SSD DC P4600 4TB PCIe HHHL</p>
</td>
<td width="500">
<p>x8 Intel&reg; SSD DC P4600 4TB PCIe HHHL</p>
</td>
</tr>
<tr>
<td width="400">
<p>Host Adapters</p>
</td>
<td colspan="3" width="500">
<p>100HFA016LS Intel Omni-Path PCIe x16 Adapter</p>
</td>
</tr>
<tr>
<td width="400">
<p>Add-in cards [OPTIONAL]</p>
</td>
<td width="500">x4 Intel&reg; PAC&reg; w/Arria&reg; 10 GX FPGA&nbsp;Card</td>
<td width="500">
<p>x8 Intel&reg; PAC&reg; w/Arria&reg; 10 GX FPGA Card</p>
</td>
<td width="500">
<p>x8 Intel&reg; PAC&reg; w/Arria&reg; 10 GX FPGA Card</p>
</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td width="500">&nbsp;</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p><strong>16x Compute High Density Node</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>Chassis</p>
</td>
<td width="500">&nbsp;</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>H2204XXLRE</p>
</td>
</tr>
<tr>
<td width="400">
<p>Server Board</p>
</td>
<td width="500">&nbsp;</td>
<td width="500">&nbsp;</td>
<td width="500">
<p>HNS2600BPBSATAX (Buchanan Pass)</p>
</td>
</tr>
<tr>
<td width="400">
<p>CPU</p>
</td>
<td width="500">&nbsp;</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>Xeon Scalable Platinum 8176 28core 2.1GHz</p>
</td>
</tr>
<tr>
<td width="400">
<p>Memory</p>
</td>
<td width="500">&nbsp;</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>256GB DDR4-2666</p>
</td>
</tr>
<tr>
<td width="400">
<p>Local Storage</p>
</td>
<td width="500">&nbsp;</td>
<td width="500">&nbsp;</td>
<td width="500">
<p>Intel&reg; SSD DC S4500 Series 4TB SATA<br />Intel&reg; SSD DC P4501 Series 2TB PCIe M.2</p>
</td>
</tr>
<tr>
<td width="400">
<p>Host Adapters</p>
</td>
<td width="500">&nbsp;</td>
<td width="500">&nbsp;</td>
<td width="500">
<p>100HFA016LS Intel Omni-Path PCIe x16 Adapter</p>
</td>
</tr>
<tr>
<td width="400">
<p>Add-in-cards [OPTIONAL]</p>
</td>
<td width="500">&nbsp;</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>x16 Intel&reg; PAC&reg; w/Arria&reg; 10 GX FPGA Card</p>
</td>
</tr>
</tbody>
</table>

The storage available in the reference rack is made up of two parts: scratch storage and long-term storage. The scratch storage disks are attached directly to the front plane of each Intel Server Chassis and are used to provide compute- related storage for the intermediary files needed for specific workloads. Each compute node is fitted with a high-speed Intel solid state drive (SSD) and with at least 4TB of traditional hard disk storage.
 
The long-term storage disks reside on two JBOD (just a bunch of disks) arrays. All of this storage is spanned across the cluster via either NFS shared file system or the Intel Enterprise Edition for Lustre distributed file system in the case of the 4,8 and 24 compute node configurations. A Lustre implementation requires four additional dedicated servers: two for the Lustre Object Storage Server (Lustre OSS), and two for the Lustre Metadata Server (MDS), all of which are hosted. The Lustre Metadata Target (MDT) is connected to both the MDSs in a high-availability configuration. The Lustre OSS servers each host four OSTs, with disks located in the JBOD arrays.

<table width="0"><caption><strong><em>Table 4 BIGstack Multi-Server Storage Infrastructure</em></strong></caption>
<tbody>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td width="500">
<p><strong>Small Flexible 4 Compute Node Stack</strong></p>
</td>
<td width="500">
<p><strong>Medium Flexible 8 Compute Node Stack</strong></p>
</td>
<td width="500">
<p><strong>High Flexible 24 Compute Node Stack</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td style="text-align: center;" colspan="3" width="500">
<p><strong>2x Lustre Meta-Data Server</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>Chassis</p>
</td>
<td colspan="3" width="500">
<p>R1304WFTYS</p>
</td>
</tr>
<tr>
<td width="400">
<p>Server Board</p>
</td>
<td colspan="3" width="500">
<p>S2600WFT (Wolf Pass)</p>
</td>
</tr>
<tr>
<td width="400">
<p>CPU</p>
</td>
<td colspan="3" width="500">
<p>Intel&nbsp;Xeon Scalable Gold 6152 22core 2.1GHz</p>
</td>
</tr>
<tr>
<td width="400">
<p>Memory</p>
</td>
<td colspan="3" width="500">
<p>256GB DDR4-2666</p>
</td>
</tr>
<tr>
<td width="400">
<p>Disk</p>
</td>
<td colspan="3" width="500">
<p>2x 480GB Intel DC3520 Series (Mirrored OS)</p>
</td>
</tr>
<tr>
<td width="400">
<p>Host Adapters</p>
</td>
<td colspan="3" width="500">
<p>Intel RS3SC008 12Gbps JBOD Mode;<br />100HFA016LS Intel Omni-Path PCIe x16</p>
</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td colspan="3" width="500">
<p style="text-align: center;"><strong>2x Lustre Object Storage Server</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>Chassis</p>
</td>
<td colspan="3" width="500">
<p>R1304WFTYS</p>
</td>
</tr>
<tr>
<td width="400">
<p>Server Board</p>
</td>
<td colspan="3" width="500">
<p>S2600WFT (Wolf Pass)</p>
</td>
</tr>
<tr>
<td width="400">
<p>CPU</p>
</td>
<td colspan="3" width="500">
<p>Intel&nbsp;Xeon Scalable Gold 6152 22core 2.1GHz</p>
</td>
</tr>
<tr>
<td width="400">
<p>Memory</p>
</td>
<td colspan="3" width="500">
<p>256GB DDR4-2666</p>
</td>
</tr>
<tr>
<td width="400">
<p>Disk</p>
</td>
<td colspan="3" width="500">
<p>2x 480GB Intel DC3520 Series (Mirrored OS)</p>
</td>
</tr>
<tr>
<td width="400">
<p>Host Adapters</p>
</td>
<td colspan="3" width="500">
<p>LSI 9300-16E PCIe SAS 12.0Gb/s HBA;<br />100HFA016LS Intel Omni-Path PCIe x16</p>
</td>
</tr>
<tr>
<td width="400">
<p style="text-align: center;">&nbsp;</p>
</td>
<td colspan="3" width="500">
<p style="text-align: center;"><strong>Scratch Storage &nbsp;</strong><br /><strong>Direct-attached storage drives in each </strong>compute<strong>, application, </strong>head<strong> node</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>SSDs (Mirrored OS)</p>
</td>
<td colspan="3" width="500">
<p>2x 480GB Intel DC3520 Series</p>
</td>
</tr>
<tr>
<td width="400">
<p>HDDs</p>
</td>
<td colspan="3" width="500">
<p>2x Seagate Enterprise Capacity 10TB</p>
</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td colspan="3" width="500">
<p style="text-align: center;"><strong>Object Storage Target</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>Storage Pool</p>
</td>
<td width="500">
<p>Lustre OST 264-440TB</p>
</td>
<td width="500">
<p>Lustre OST 528-880TB</p>
</td>
<td width="500">
<p>Lustre OST 528-880TB</p>
</td>
</tr>
<tr>
<td width="400">
<p>Chassis</p>
</td>
<td width="500">
<p>1x Colfax CX4270-JBOD 44x Drive w/ Dual<br />Expanders</p>
</td>
<td width="500">
<p>2x Colfax CX4270-JBOD 44x Drive w/ Dual<br />Expanders</p>
</td>
<td width="500">
<p>2x Colfax CX4270-JBOD 44x Drive w/ Dual<br />Expanders</p>
</td>
</tr>
<tr>
<td width="400">
<p>Drives</p>
</td>
<td colspan="3" width="500">
<p>44x Seagate Enterprise Capacity 6TB-10TB</p>
</td>
</tr>
<tr>
<td width="400">
<p>File System</p>
</td>
<td colspan="3" width="500">
<p>Lustre</p>
</td>
</tr>
<tr>
<td width="400">
<p>RAID</p>
</td>
<td colspan="3" width="500">
<p>ZFS-on-RAID</p>
</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td colspan="3" width="500">
<p style="text-align: center;"><strong>Lustre Meta-Data Target</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>Chassis</p>
</td>
<td colspan="3" width="500">
<p>JBOD2224S2DP 2U Dual-Port</p>
</td>
</tr>
<tr>
<td width="400">
<p>SAS SSDs</p>
</td>
<td colspan="3" width="500">
<p>4x HGST SAS 400GB</p>
</td>
</tr>
</tbody>
</table>

With a large amount of traffic you need a network that meets the bandwidth and latency requirements of BIGstack. These reference racks provide a high-performance network using the Intel Omni-Path architecture. Omni-Path can provide up to 100 Gbps bandwidth for optimized software (such as Lustre and MPI) and extremely low communication latency. Two 100Mbps Ethernet networks are provided for management of servers.

<table style="width: 809px;"><caption><strong><em>Table 5 BIGstack Multi-Server Network Infrastructure</em></strong></caption>
<tbody>
<tr>
<th style="width: 90px;">&nbsp;</th>
<th style="width: 220px;">Small Flexible 4 Compute Node Stack</th>
<th style="width: 244.533px;">Medium Flexible 8 Compute Node Stack</th>
<th style="width: 243.467px;">High Flexible 24 Compute Node Stack</th>
</tr>
<tr>
<td style="width: 90px;">Data</td>
<td style="width: 220px;" colspan="3">Intel 100Gbps Omni-Path 48x port switch</td>
</tr>
<tr>
<td style="width: 90px;">Management</td>
<td style="width: 220px;" colspan="3">1Gbps 48x port switch</td>
</tr>
</tbody>
</table>

#### NEXT: [BIGstack Deployment](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment)