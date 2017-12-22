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
  <strong>Small Flexible 8 Compute Node Rack</strong><br />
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
<p>2 x Intel&reg; Xeon&reg; Scalable Processors</p>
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
<p><br /> 1 x Intel&reg; Arria 10 FPGA PCIe Card</p>
</td>
<td width="400">
<p><br /> 8 x Intel&reg; Arria 10 FPGA PCIe Card</p>
</td>
<td width="400">
<p><br /> 24 x Intel&reg; Arria 10 FPGA PCIe Card</p>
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
<p>112TB (28 x Intel&reg; SSD DC P4600 4TB)</p>
</td>
<td width="400">
<p>224 TB (56 x Intel&reg; SSD DC P4600 4TB)</p>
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
<p>NFS<br /> ~ 200TB Storage Pool</p>
</td>
<td width="400">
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
<td colspan="2" width="318">
<p>Data Network: 100Gbps Intel Omni-Path Fabric<br /> Management Network: 1Gbps</p>
</td>
</tr>
</tbody>
</table>

## BIGstack Single Node Server

The BIGstack Single Node Server is ideal for use with the cluster mode basic setup described in [Deployment - Cluster Mode Basic ](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#bigstack-basic-setup) when low cost and lower compute resources are required.

<table>
  <caption><strong><em>Table 2 BIGstack Single Node Server Compute System</em></strong></caption>
  <tr>
    <td>Chassis</td> <td>R2308WFTZS</td>
  </tr>
  <tr>
    <td>Server Board</td> <td>Intel® S2600WFT (Wolf Pass)</td>
  </tr>
  <tr>
    <td>CPU</td> <td>Intel® Xeon Scalable 8180 28core 2.5GHz</td>
  </tr>
  <tr>
    <td>Memory</td> <td>Micron 2666 ECC 512GB</td>
  </tr>
  <tr>
    <td>Expansion Cards</td> <td>x1 Intel® Arria 10 FPGA PCle Card</td>
  </tr>
  <tr>
    <td>Local Storage</td> <td>x7 Intel® SSD DC P4600 4TB PCIe HHHL</td>
  </tr>
  <tr>
    <td>OS Drive</td> <td>x2 Intel® SSD DC S4500 480GB</td>
  </tr>
</table>

## BIGstack Multi-Server Racks
There are two multi-server reference racks provided by Intel for use with BIGstack: 
* S small flexible (8-node) rack
* S high flexible (24-node) rack

The architecture of these racks is described below. 

The multi-server reference racks include a head node, an application node, and compute nodes in a high-density chassis. The head node is the terminal into the reference rack. The application node hosts the authentication service(s), job scheduler (HTCondor or SLURM), monitoring tools, workflow manager (Cromwell), and other tools and services. The application node does not run compute jobs requested by users. The high-density compute nodes are two-socket Xeon servers that are designed for maximum memory capacity and are ideal for a genomic HPC cluster.

<table width="0">
<caption><strong><em>Table 3 BIGstack Multi-Server Compute Infrastructure</em></strong></caption>
<tbody>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td width="500">
<p><strong>Small Flexible 8 Compute Node Stack </strong></p>
</td>
<td width="500">
<p><strong>High Flexible 24 Compute Node Stack</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td width="500">
<p><strong>Gateway / Application Node </strong></p>
</td>
<td width="500">
<p><strong>Head Node</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>Chassis</p>
</td>
<td width="500">
<p>R1304WFTYS</p>
</td>
<td width="500">
<p>R1304WFTYS</p>
</td>
</tr>
<tr>
<td width="400">
<p>Server Board</p>
</td>
<td width="500">
<p>S2600WFT (Wolf Pass)</p>
</td>
<td width="500">
<p>S2600WFT (Wolf Pass)</p>
</td>
</tr>
<tr>
<td width="400">
<p>CPU</p>
</td>
<td width="500">
<p>Xeon Scalable 8180 28core 2.5GHz</p>
</td>
<td width="500">
<p>Xeon Scalable 8180 28core 2.5GHz</p>
</td>
</tr>
<tr>
<td width="400">
<p>Memory</p>
</td>
<td width="500">
<p>128GB DDR4-2666</p>
</td>
<td width="500">
<p>128GB DDR4-2666</p>
</td>
</tr>
<tr>
<td width="400">
<p>Host Adapters</p>
</td>
<td width="500">
<p>100HFA016LS Intel Omni-Path PCIe x16</p>
</td>
<td width="500">
<p>100HFA016LS Intel Omni-Path PCIe x16</p>
</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p><strong>Application Node</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>Chassis</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>R1304WFTYS</p>
</td>
</tr>
<tr>
<td width="400">
<p>Server Board</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>S2600WFT (Wolf Pass)</p>
</td>
</tr>
<tr>
<td width="400">
<p>CPU</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>Xeon Scalable 8180 28core 2.5GHz</p>
</td>
</tr>
<tr>
<td width="400">
<p>Memory</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>512GB DDR4-2666</p>
</td>
</tr>
<tr>
<td width="400">
<p>Host Adapters</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>100HFA016LS Intel Omni-Path PCIe x16<br /> Riser 1x16 PCIe + 1x8 PCIe</p>
</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td width="500">
<p><strong>4x Compute Flexible Node </strong></p>
</td>
<td width="500">
<p><strong>8x Compute Flexible Node</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>Chassis</p>
</td>
<td width="500">
<p>R2308WFTZS</p>
</td>
<td width="500">
<p>R2308WFTZS</p>
</td>
</tr>
<tr>
<td width="400">
<p>Server Board</p>
</td>
<td width="500">
<p>S2600WFT</p>
</td>
<td width="500">
<p>S2600WFT</p>
</td>
</tr>
<tr>
<td width="400">
<p>CPU</p>
</td>
<td width="500">
<p>Xeon Scalable 8180 28core 2.5GHz</p>
</td>
<td width="500">
<p>Xeon Scalable 8180 28core 2.5GHz</p>
</td>
</tr>
<tr>
<td width="400">
<p>Memory</p>
</td>
<td width="500">
<p>256GB DDR4-2666</p>
</td>
<td width="500">
<p>256GB DDR4-2666</p>
</td>
</tr>
<tr>
<td width="400">
<p>Local Storage</p>
</td>
<td width="500">
<p>x7 Intel&reg; SSD DC P4600 4TB PCIe HHHL</p>
</td>
<td width="500">
<p>x7 Intel&reg; SSD DC P4600 4TB PCIe HHHL</p>
</td>
</tr>
<tr>
<td width="400">
<p>Host Adapters</p>
</td>
<td width="500">
<p>100HFA016LS Intel Omni-Path PCIe x16 Adapter</p>
</td>
<td width="500">
<p>100HFA016LS Intel Omni-Path PCIe x16 Adapter</p>
</td>
</tr>
<tr>
<td width="400">
<p>Add-in cards</p>
</td>
<td width="500">
<p>x1 Intel&reg; Arria 10 FPGA PCIe Card</p>
</td>
<td width="500">
<p>x1 Intel&reg; Arria 10 FPGA PCIe Card</p>
</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td width="500">
<p><strong>1x Compute High Density Node </strong></p>
</td>
<td width="500">
<p><strong>16x Compute High Density Node</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>Chassis</p>
</td>
<td width="500">
<p>H2204XXLRE</p>
</td>
<td width="500">
<p>H2204XXLRE</p>
</td>
</tr>
<tr>
<td width="400">
<p>Server Board</p>
</td>
<td width="500">
<p>HNS2600BPBSATAX (Buchanan Pass)</p>
</td>
<td width="500">
<p>HNS2600BPBSATAX (Buchanan Pass)</p>
</td>
</tr>
<tr>
<td width="400">
<p>CPU</p>
</td>
<td width="500">
<p>Xeon Scalable 8176 28core 2.1GHz</p>
</td>
<td width="500">
<p>Xeon Scalable 8176 28core 2.1GHz</p>
</td>
</tr>
<tr>
<td width="400">
<p>Memory</p>
</td>
<td width="500">
<p>256GB DDR4-2666</p>
</td>
<td width="500">
<p>256GB DDR4-2666</p>
</td>
</tr>
<tr>
<td width="400">
<p>Local Storage</p>
</td>
<td width="500">
<p>Intel&reg; SSD DC S4500 Series 4TB SATA<br /> Intel&reg; SSD DC P4501 Series 2TB PCIe M.2</p>
</td>
<td width="500">
<p>Intel&reg; SSD DC S4500 Series 4TB SATA<br /> Intel&reg; SSD DC P4501 Series 2TB PCIe M.2</p>
</td>
</tr>
<tr>
<td width="400">
<p>Host Adapters</p>
</td>
<td width="500">
<p>100HFA016LS Intel Omni-Path PCIe x16 Adapter</p>
</td>
<td width="500">
<p>100HFA016LS Intel Omni-Path PCIe x16 Adapter</p>
</td>
</tr>
<tr>
<td width="400">
<p>Add-in-cards</p>
</td>
<td width="500">
<p>x1 Intel&reg; Arria 10 FPGA PCIe Card</p>
</td>
<td width="500">
<p>x1 Intel&reg; Arria 10 FPGA PCIe Card</p>
</td>
</tr>
</tbody>
</table>

The storage available in the reference rack is made up of two parts: scratch storage and long-term storage. The scratch storage disks are attached directly to the front plane of each Intel Server Chassis and are used to provide compute- related storage for the intermediary files needed for specific workloads. Each compute node is fitted with a high-speed Intel solid state drive (SSD) and with at least 4TB of traditional hard disk storage.
 
The long-term storage disks reside on two JBOD (just a bunch of disks) arrays. All of this storage is spanned across the cluster via either NFS shared file system in the case of the 8 node rack configuration or the Intel Enterprise Edition for Lustre distributed file system in the case of the 24 compute node configuration. A Lustre implementation requires four additional dedicated servers: two for the Lustre Object Storage Server (Lustre OSS), and two for the Lustre Metadata Server (MDS), all of which are hosted. The Lustre Metadata Target (MDT) is connected to both the MDSs in a high-availability configuration. The Lustre OSS servers each host four OSTs, with disks located in the JBOD arrays.

<table width="0">
<caption><strong><em>Table 4 BIGstack Multi-Server Storage Infrastructure</em></strong></caption>
<tbody>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td width="500">
<p><strong>Small Flexible 8 Compute Node Stack</strong></p>
</td>
<td width="500">
<p><strong>High Flexible 24 Compute Node Stack</strong></p>
</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td width="500">
<p>NFS Storage</p>
</td>
<td width="500">
<p>2x Lustre Meta-Data Server</p>
</td>
</tr>
<tr>
<td width="400">
<p>Chassis</p>
</td>
<td width="500">
<p>R1304WFTYS</p>
</td>
<td width="500">
<p>R1304WFTYS</p>
</td>
</tr>
<tr>
<td width="400">
<p>Server Board</p>
</td>
<td width="500">
<p>S2600WFT (Wolf Pass)</p>
</td>
<td width="500">
<p>S2600WFT (Wolf Pass)</p>
</td>
</tr>
<tr>
<td width="400">
<p>CPU</p>
</td>
<td width="500">
<p>Xeon Scalable 8180 28core 2.5GHz</p>
</td>
<td width="500">
<p>Xeon Scalable 8180 28core 2.5GHz</p>
</td>
</tr>
<tr>
<td width="400">
<p>Memory</p>
</td>
<td width="500">
<p>256GB DDR4-2666</p>
</td>
<td width="500">
<p>256GB DDR4-2666</p>
</td>
</tr>
<tr>
<td width="400">
<p>Disk</p>
</td>
<td width="500">
<p>2x 480GB Intel DC3520 Series (Mirrored OS)</p>
</td>
<td width="500">
<p>2x 480GB Intel DC3520 Series (Mirrored OS)</p>
</td>
</tr>
<tr>
<td width="400">
<p>Host Adapters</p>
</td>
<td width="500">
<p>Intel RS3SC008 12Gbps JBOD Mode;<br /> 100HFA016LS Intel Omni-Path PCIe x16</p>
</td>
<td width="500">
<p>Intel RS3SC008 12Gbps JBOD Mode;<br /> 100HFA016LS Intel Omni-Path PCIe x16</p>
</td>
</tr>
<tr>
<td width="400">
<p>JBOD</p>
</td>
<td width="500">
<p>Colfax CX4270-JBOD 44x Drive</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="400">
<p>Drives</p>
</td>
<td width="500">
<p>44x Seagate Enterprise Capacity 6TB-10TB</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="400">
<p>RAID</p>
</td>
<td width="500">
<p>ZFS-on-RAID</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>2x Lustre Object Storage Server</p>
</td>
</tr>
<tr>
<td width="400">
<p>Chassis</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>R1304WFTYS</p>
</td>
</tr>
<tr>
<td width="400">
<p>Server Board</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>S2600WFT (Wolf Pass)</p>
</td>
</tr>
<tr>
<td width="400">
<p>CPU</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>Xeon Scalable 8180 28core 2.5GHz</p>
</td>
</tr>
<tr>
<td width="400">
<p>Memory</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>256GB DDR4-2666</p>
</td>
</tr>
<tr>
<td width="400">
<p>Disk</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>2x 480GB Intel DC3520 Series (Mirrored OS)</p>
</td>
</tr>
<tr>
<td width="400">
<p>Host Adapters</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>LSI 9300-16E PCIe SAS 12.0Gb/s HBA;<br /> 100HFA016LS Intel Omni-Path PCIe x16</p>
</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>Scratch Storage &nbsp;<br /> Direct-attached storage drives in each compute,<br /> application, head node</p>
</td>
</tr>
<tr>
<td width="400">
<p>SSDs (Mirrored OS)</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>2x 480GB Intel DC3520 Series</p>
</td>
</tr>
<tr>
<td width="400">
<p>HDDs</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>2x Seagate Enterprise Capacity 10TB</p>
</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>Storage Pool &nbsp;<br /> (Lustre OST) 528TB-880TB<br /> Object Storage Target</p>
</td>
</tr>
<tr>
<td width="400">
<p>Chassis</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>2x Colfax CX4270-JBOD 44x Drive w/ Dual<br /> Expanders</p>
</td>
</tr>
<tr>
<td width="400">
<p>Drives</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>44x Seagate Enterprise Capacity 6TB-10TB</p>
</td>
</tr>
<tr>
<td width="400">
<p>File System</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>Lustre</p>
</td>
</tr>
<tr>
<td width="400">
<p>RAID</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>ZFS-on-RAID</p>
</td>
</tr>
<tr>
<td width="400">
<p>&nbsp;</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>Lustre Meta-Data Target</p>
</td>
</tr>
<tr>
<td width="400">
<p>Chassis</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>JBOD2224S2DP 2U Dual-Port</p>
</td>
</tr>
<tr>
<td width="400">
<p>SAS SSDs</p>
</td>
<td width="500">
<p>&nbsp;</p>
</td>
<td width="500">
<p>4x HGST SAS 400GB</p>
</td>
</tr>
</tbody>
</table>

With a large amount of traffic you need a network that meets the bandwidth and latency requirements of BIGstack. These reference racks provide a high-performance network using the Intel Omni-Path architecture. Omni-Path can provide up to 100 Gbps bandwidth for optimized software (such as Lustre and MPI) and extremely low communication latency. Two 100Mbps Ethernet networks are provided for management of servers.

<table> 
  <caption><strong><em>Table 5 BIGstack Multi-Server Network Infrastructure</em></strong></caption>
  <tr>
    <th> </th> <th>Small Flexible 8 Compute Node Stack</th> <th>High Flexible 24 Compute Node Stack</th>
  </tr>
  <tr>
    <td>Data</td> <td>Intel 100Gbps Omni-Path 48x port switch</td> <td>Intel 100Gbps Omni-Path 48x port switch</td>
  </tr>
  <tr> 
    <td>Management</td> <td>1Gbps 48x port switch</td> <td>1Gbps 48x port switch</td>
  </tr>
</table>

#### NEXT: [BIGstack Deployment](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment)