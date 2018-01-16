Broad-Intel Genomics Stack (BIGstack) was tested using best practices workflows, tools, and datasets from the Broad Institute that were optimized to run on Intel hardware. This section provides information about how to download these files and what to change to make them compatible to run in a BIGstack environment.
 
Intel obtained the best practices WDL workflows for the Germline Single-Sample Variant Calling and Joint Discovery workflows from the Broad Institute and modified the WDL and JSON files to create a pipeline optimized in terms of application threads and using Intel’s Genomics Kernel Library (GKL) and GenomicsDB where applicable.
 
The user can also write their own workflows using Workflow Description Language (WDL) and run them on their own datasets. See [User Interface](https://github.com/Intel-HLS/BIGstack/wiki/User-Interface) for details on running workflows and related tasks.
 
## Best Practice Workflows
 
In the Broad-Intel Genomics Stack (BIGstack), a workflow is a set of instructions for the Cromwell execution engine. The workflow describes each task you want the execution engine to perform, the datasets you want to analyze, and the tools you want to use. Cromwell is an open-source platform created by the Broad Institute that accepts instructions written in the Broad Institute’s Workflow Description Language (WDL).
 
Each WDL file has an associated JSON file that lists the locations of the datasets used by the workflow. It also defines any complex or unusual tasks that are part of the workflow. This can help keep your workflow uncluttered and simplify editing it in the future.
 
For detailed information on writing your own WDL files, see <https://software.broadinstitute.org/wdl/>. The Broad Institute provides step-by-step recommendations for their best practices workflows at <https://software.broadinstitute.org/gatk/best-practices/>.

Intel obtained two versions of the best practices WDL workflows for the Germline Single-Sample Variant Calling as shown in Figure 1 and Figure 2 below:
* A purely GATK v3.8-based workflow that was tested on Whole Exome Sequencing (WES) data.
* A hybrid pipeline that uses both GATK v.3.8 and GATK v4.0 as well as additional workflow step optimizations. This hybrid pipeline was tested on the Whole Genome Sequencing (WGS) data.

Both versions of the Single-Sample Germline Variant Calling pipeline effectively stream the per-sample input data to pre-processing and variant calling segments of the workflow to produce a single gVCF file. These workflows have been tested with the [tools](https://github.com/Intel-HLS/BIGstack/wiki/Workflows-and-Data#tools) and [datasets](https://github.com/Intel-HLS/BIGstack/wiki/Workflows-and-Data#datasets) mentioned in their respective sections below. If you have any questions or issues with the instructions provided for the WDL/JSONs, accessing tools or datasets, please contact your Intel representative.

<p align="center">
   <strong><em>Figure 1 GATK3.8 Single Sample Germline Variant Calling Workflow</em></strong>
   <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Diag_BIGstack_GATK3.8_workflow.png">
</p>

<p align="center">
   <strong><em>Figure 2 Hybrid Single Sample Germline Variant Calling Workflow</em></strong>
   <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Diag_BIGstack_HybridPipeline_workflow.png">
</p>


For both versions of the Germline Variant Calling Pipeline workflows obtained from the Broad Institute, we have optimized the workflows and their configurations for latency and throughput. Some steps in the workflows, such as SamToFastqAndBwaMem and SortSampleBam, effectively parallelize across processor cores, so for the latency configuration, we set these tools to take advantage of all the processor cores in the system so that a single workflow finishes as quickly as possible. By default, this configuration is set to 56 (2 x 28 core Intel Xeon Platinum 8180), but we recommend adjusting this to match the cores available on your target system. Increasing these parameters beyond the number of available cores in the system is possible, but results in contention for processor cores and slower execution. In the throughput configuration, the goal is to maximize the number of workflows that can run simultaneously, so the threads assigned to SamToFastqAndBwaMem and SortSampleBam are reduced to 2 threads. For additional details, see Table 1-Table 4 below.

<table width="0">
<caption><strong><em>Table 1 Latency Optimized Tool Settings for GATK 3.8 Paired Single Sample Workflow</em></strong></caption>
<tbody>
<tr>
<td width="250">
<p><strong>Tool </strong></p>
</td>
<td width="150">
<p><strong>Source </strong></p>
</td>
<td width="500">
<p><strong>Optimized Settings</strong></p>
</td>
</tr>
<tr>
<td width="127">
<p>SamToFastqAndBwaMem</p>
</td>
<td width="131">
<p>GATK</p>
</td>
<td width="261">
<p>Runtime cpu = 56 (maximum cores available)<br /> Application Threads: BWA: 52, SamToFastq: 2 and Samtools: 2</p>
</td>
</tr>
</tbody>
</table>

<table width="0">
<caption><strong><em>Table 2 Throughput Optimized Tool Settings for GATK 3.8 Paired Single Sample Workflow</em></strong></caption>
<tbody>
<tr>
<td width="250">
<p><strong>Tool </strong></p>
</td>
<td width="150">
<p><strong>Source </strong></p>
</td>
<td width="500">
<p><strong>Optimized Settings</strong></p>
</td>
</tr>
<tr>
<td width="127">
<p>SamToFastqAndBwaMem</p>
</td>
<td width="131">
<p>GATK</p>
</td>
<td width="261">
<p>Runtime cpu = 2 <br /> Application Threads: BWA: 2, SamToFastq and Samtools: timeshare</p>
</td>
</tr>
</tbody>
</table>

<table width="0">
<caption><strong><em>Table 3 Latency Optimized Tool Settings for Hybrid Paired Single Sample Workflow</em></strong></caption>
<tbody>
<tr>
<td width="250">
<p><strong>Tool </strong></p>
</td>
<td width="150">
<p><strong>Source </strong></p>
</td>
<td width="500">
<p><strong>Optimized Settings</strong></p>
</td>
</tr>
<tr>
<td width="250">
<p>SamToFastqAndBwaMemAndMba</p>
</td>
<td width="150">
<p>GATK</p>
</td>
<td width="500">
<p>Runtime cpu = 56 (maximum cores available)<br /> Application Threads: BWA: 54, SamToFastq: 1 and MergeBamAlignment: 1</p>
</td>
</tr>
<tr>
<td width="250">
<p>SortSampleBam</p>
</td>
<td width="150">
<p>Samtools</p>
</td>
<td width="500">
<p>Runtime cpu = 56 (maximum cores available)<br /> Application Threads: 56 (maximum cores available)</p>
</td>
</tr>
</tbody>
</table>

<table width="0">
<caption><strong><em>Table 4 Throughput Optimized Tool Settings for Hybrid Paired Single Sample Workflow</em></strong></caption>
<tbody>
<tr>
<td width="250">
<p><strong>Tool </strong></p>
</td>
<td width="150">
<p><strong>Source </strong></p>
</td>
<td width="500">
<p><strong>Optimized Settings</strong></p>
</td>
</tr>
<tr>
<td width="250">
<p>SamToFastqAndBwaMemAndMba</p>
</td>
<td width="150">
<p>GATK</p>
</td>
<td width="500">
<p>Runtime cpu = 2<br /> Application Threads: BWA: 2, SamToFastq and MergeBamAlignment: timeshare</p>
</td>
</tr>
<tr>
<td width="250">
<p>SortSampleBam</p>
</td>
<td width="150">
<p>Samtools</p>
</td>
<td width="500">
<p>Runtime cpu = 2<br /> Application Threads: 2</p>
</td>
</tr>
</tbody>
</table>

**Note**: This guide primarily supports in-depth help for the understanding and executing single-sample variant calling workflows. If you have any questions or issues with the instructions provided for the WDL/JSONs, accessing tools or datasets, please contact your Intel representative.
 
## Datasets

Table 5 describes the test data and all the reference files provided by the Broad Institute to test the Single-Sample Variant Calling and Joint Discovery workflows.

The 24 read group NA12878 Whole Genome Sequences, The Solexa-Trio Whole Genome Sequences, and 50 Exome Sequences from 1000Genomes can be made available by Intel upon request. If any tests/benchmarking is done using these datasets, Intel requests users to acknowledge the Broad Institute for use of this data and when publishing any results.

To use your own datasets, you need access to the datasets’ location and the path and filename of each dataset. You also need to update the workflow you are planning to run so that the datasets referred to are the ones you want to use

<table width="0">
<caption><strong><em>Table 5 Datasets Recommended for Initial Setup and Testing of BIGstack</em></strong></caption>
<tbody>
<tr>
<td colspan="2" width="396">Data Type&nbsp;</td>
<td width="247">Filename&nbsp;</td>
<td width="278">File Path</td>
</tr>
<tr>
<td rowspan="9" width="198">Reference<br />Genome</td>
<td width="198">ref_dict&nbsp;</td>
<td width="247">Homo_sapiens_assembly38.dict</td>
<td rowspan="27" width="278"><a href="https://console.cloud.google.com/storage/browser/genomics-public-data/resources/broad/hg38/v0/">https://console.cloud.google.com/storage/browser/genomics-public-data/resources/broad/hg38/v0/</a></td>
</tr>
<tr>
<td width="198">ref_fasta&nbsp;</td>
<td width="247">Homo_sapiens_assembly38.fasta</td>
</tr>
<tr>
<td width="198">ref_fasta_index&nbsp;</td>
<td width="247">Homo_sapiens_assembly38.fasta.fai</td>
</tr>
<tr>
<td width="198">ref_alt&nbsp;</td>
<td width="247">Homo_sapiens_assembly38.fasta.64.alt</td>
</tr>
<tr>
<td width="198">ref_sa&nbsp;</td>
<td width="247">Homo_sapiens_assembly38.fasta.64.sa</td>
</tr>
<tr>
<td width="198">ref_amb&nbsp;</td>
<td width="247">Homo_sapiens_assembly38.fasta.64.amb</td>
</tr>
<tr>
<td width="198">ref_bwt&nbsp;</td>
<td width="247">Homo_sapiens_assembly38.fasta.64.bwt</td>
</tr>
<tr>
<td width="198">ref_ann&nbsp;</td>
<td width="247">Homo_sapiens_assembly38.fasta.64.ann</td>
</tr>
<tr>
<td width="198">ref_pac&nbsp;</td>
<td width="247">Homo_sapiens_assembly38.fasta.64.pac</td>
</tr>
<tr>
<td rowspan="18" width="198">Resource<br />Files</td>
<td width="198">dbSNP_vcf&nbsp;</td>
<td width="247">Homo_sapiens_assembly38.dbsnp138.vcf</td>
</tr>
<tr>
<td width="198">dbSNP_vcf_index&nbsp;</td>
<td width="247">Homo_sapiens_assembly38.dbsnp138.vcf.idx</td>
</tr>
<tr>
<td rowspan="2" width="198">known_indels_sites_VCFs</td>
<td width="247">Mills_and_1000G_gold_standard.indels.hg38.vcf.gz</td>
</tr>
<tr>
<td width="247">Homo_sapiens_assembly38.known_indels.vcf.gz</td>
</tr>
<tr>
<td rowspan="2" width="198">known_indels_sites_indices</td>
<td width="247">Mills_and_1000G_gold_standard.indels.hg38.vcf.gz.tbi</td>
</tr>
<tr>
<td width="247">Homo_sapiens_assembly38.known_indels.vcf.gz.tbi</td>
</tr>
<tr>
<td rowspan="4" width="198">SNP_resource_files</td>
<td width="247">hapmap_3.3.hg38.vcf.gz</td>
</tr>
<tr>
<td width="247">1000G_omni2.5.hg38.vcf.gz</td>
</tr>
<tr>
<td width="247">1000G_phase1.snps.high_confidence.hg38.vcf.gz</td>
</tr>
<tr>
<td width="247">Homo_sapiens_assembly38.dbsnp138.vcf</td>
</tr>
<tr>
<td rowspan="4" width="198">SNP_resource_indices</td>
<td width="247">hapmap_3.3.hg38.vcf.gz.tbi</td>
</tr>
<tr>
<td width="247">1000G_omni2.5.hg38.vcf.gz.tbi</td>
</tr>
<tr>
<td width="247">1000G_phase1.snps.high_confidence.hg38.vcf.gz.tbi</td>
</tr>
<tr>
<td width="247">Homo_sapiens_assembly38.dbsnp138.vcf.idx</td>
</tr>
<tr>
<td rowspan="2" width="198">INDEL_resource_files</td>
<td width="247">Mills_and_1000G_gold_standard.indels.hg38.vcf.gz</td>
</tr>
<tr>
<td width="247">Homo_sapiens_assembly38.dbsnp138.vcf</td>
</tr>
<tr>
<td rowspan="2" width="198">INDEL_resource_indices</td>
<td width="247">Mills_and_1000G_gold_standard.indels.hg38.vcf.gz.tbi</td>
</tr>
<tr>
<td width="247">Homo_sapiens_assembly38.dbsnp138.vcf.idx</td>
</tr>
<tr>
<td rowspan="3" width="198">Small Test<br />Input<br />Datasets</td>
<td rowspan="3" width="198">flowcell_unmapped_bams</td>
<td width="247">H06HDADXX130110.1.ATCACGAT.20k_reads.bam&nbsp;</td>
<td rowspan="3" width="278">
<p><a href="https://console.cloud.google.com/storage/browser/genomics-public-data/test-data/dna/wgs/hiseq2500/NA12878/">https://console.cloud.google.com/storage/browser/genomics-public-data/test-data/dna/wgs/hiseq2500/NA12878/</a></p>
</td>
</tr>
<tr>
<td width="247">H06HDADXX130110.2.ATCACGAT.20k_reads.bam</td>
</tr>
<tr>
<td width="247">H06JUADXX130110.1.ATCACGAT.20k_reads.bam</td>
</tr>
<tr>
<td width="198">Interval<br />Files</td>
<td width="198">scattered_calling_intervals<br />_list&nbsp;</td>
<td width="247">hg38_wgs_scattered_calling_intervals.txt</td>
<td width="278">
<p><a href="https://console.cloud.google.com/storage/browser/gatk-test-data/intervals/">https://console.cloud.google.com/storage/browser/gatk-test-data/intervals/</a></p>
<p><br />Along with&nbsp;hg38_wgs_scattered_calling_intervals.txt,&nbsp;the following 50 scatter files&nbsp;need to be downloaded from:</p>
<p><a href="https://console.cloud.google.com/storage/browser/genomics-public-data/resources/broad/hg38/v0/scattered_calling_intervals">https://console.cloud.google.com/storage/browser/genomics-public-data/resources/broad/hg38/v0/scattered_calling_intervals</a></p>
</td>
</tr>
</tbody>
</table>

**NOTE:** For the Interval file hg_38_wgs_scattered_calling_intervals.txt, replace all occurences of `gs://` with the path to where you downloaded the additional 50 scatter files. 

## Tools
Broad-Intel Genomics Stack (BIGstack) makes use of several tools to analyze data. These tools are described below. BIGstack can also make use of other tools, if you have access to them and update your workflows accordingly.
 
Both workflows have been modified to use non-dockerized tools for BIGstack. The exact versions of the tools we use as part of these workflows are listed in Table 6 below.

<table width="0">
<caption><strong><em>Table 6 Tools and Technologies Versions</em></strong></caption>
<tbody>
<tr>
<td width="200">
<p><strong>Tool </strong></p>
</td>
<td width="400">
<p><strong>Version for WES GATK 3.8 Pipeline</strong></p>
</td>
<td width="400">
<p><strong>Version for WGS Hybrid Pipeline</strong></p>
</td>
</tr>
<tr>
<td width="200">
<p>BWA</p>
</td>
<td width="400">
<p>0.7.15-r1140</p>
</td>
<td width="400">
<p>0.7.15-r1140</p>
</td>
</tr>
<tr>
<td width="200">
<p>PICARD</p>
</td>
<td width="400">
<p>2.8.3-SNAPSHOT</p>
</td>
<td width="400">
<p>2.12.0-SNAPSHOT</p>
</td>
</tr>
<tr>
<td width="200">
<p>SAMTOOLS</p>
</td>
<td width="400">
<p>1.3.1, using htslib 1.3.1</p>
</td>
<td width="400">
<p>1.3.1, using htslib 1.3.1</p>
</td>
</tr>
<tr>
<td width="200">
<p>GATK</p>
</td>
<td width="400">
<p>3.8-1</p>
</td>
<td width="400">
<p>3.8-1 / 4.0 beta 5</p>
</td>
</tr>
<tr>
<td width="200">
<p>Python</p>
</td>
<td width="400">
<p>2.7</p>
</td>
<td width="400">
<p>2.7</p>
</td>
</tr>
<tr>
<td width="200">
<p>Genomic Kernel Library</p>
</td>
<td width="400">
<p>0.6.0</p>
</td>
<td width="400">
<p>0.6.0</p>
</td>
</tr>
<tr>
<td width="200">
<p>Java</p>
</td>
<td width="400">
<p>OpenJDK build 1.8.0.400-b12</p>
</td>
<td width="400">
<p>OpenJDK build 1.8.0.400-b12</p>
</td>
</tr>
</tbody>
</table>
 
Due to the licensing agreement in place with the GATK3.x toolkit, please contact Broad for a license for GATK 3.8.

If you are going to operate in local mode, please obtain the license before using the tutorial workflow and any additional GATK workflows as part of BIGstack. 

If you are on the BIGstack environment in cluster mode basic or cluster mode accelerated, the licensing agreement must have been satisfied by your administrator on your behalf for you to use the docker images.
 
## GenomicsDB
 
One of the tools used by the Broad-Intel Genomics Stack (BIGstack) is GenomicsDB, a data store for variants based on the TileDB array storage manager. TileDB is a system for efficiently storing, querying, and accessing sparse and dense matrix/array data. It is developed by researchers at the Intel Science and Technology Center for Big Data (see <http://istc-bigdata.org/tiledb/> for more information on TileDB).
 
Variant data is sparse by nature (sparse relative to the whole genome), which makes TileDB a great fit. Genomics DB adds on to the TileDB platform, making it even more specialized and maximizing efficiency for handling genomic data.
 
GenomicsDB stores variant data in a 2D TileDB array where:
 
* Each column corresponds to a genomic position (chromosome and position).
* Each row corresponds to a sample in a VCF (“CallSet” in GA4GH terminology).
* Each cell contains data for a given sample/CallSet at a given position; data is stored in the form of TileDB cell attributes.
* Cells are stored in column major order - this speeds up accessing cells with the same column index (i.e. data for a given genomic position over all samples).
* Variant interval/gVCF interval data is stored in a cell at the start of the interval. The END is stored as a cell attribute. When queried for a given genomic position, the query library performs an efficient sweep to determine all intervals that intersect with the queried position.
 
GenomicsDB can be set up to store variant data across multiple partitions of an array. All the data belonging to one partition of an array is stored in a single file system. Thus, by creating multiple partitions, users can store data across multiple hosts/nodes in a cluster. Array partitioning is useful when the data to be stored and queried is very large and cannot fit within a single machine/node. Alternatively, the user might wish to store array partitions in different nodes so that downstream queries and analysis can be run in a distributed manner for scalability and/or performance.

You can download GenomicsDB here: <https://github.com/Intel-HLS/GenomicsDB>
 
## Genomics Kernel Library
 
The Genomics Kernel Library (GKL) is a collection of common, compute-intensive kernels used in genomic analysis tools. Intel and the Broad Institute worked together to identify these kernels in GATK. Experts across Intel optimized the kernels for Intel architecture and released them in GKL. Intel and Broad worked together to update GATK to use GKL.

The kernels provided by the GKL include:
<table width="0">
<caption><strong><em>Table 7 GKL Kernels</em></strong></caption>
<tbody>
<tr>
<td width="132">
<p><strong>Kernel </strong></p>
</td>
<td width="500">
<p><strong>Description </strong></p>
</td>
<td width="200">
<p><strong>Tools That Use It</strong></p>
</td>
</tr>
<tr>
<td width="132">
<p>PairHMM</p>
</td>
<td width="500">
<p>AVX, AVX-512, and FPGA optimized versions of the PairHMM algorithm, which is used to perform pairwise alignment of reads vs. haplotypes in GATK HaplotypeCaller and MuTect2</p>
</td>
<td width="200">
<p>HaplotypeCaller and MuTect2</p>
</td>
</tr>
<tr>
<td width="132">
<p>ISA-L igzip compression</p>
</td>
<td width="500">
<p>High performance level 1 compression dynamically optimized for genomic data</p>
</td>
<td width="200">
<p>All GATK tools that write BAM files</p>
</td>
</tr>
<tr>
<td width="132">
<p>OTC zlib compression</p>
</td>
<td width="500">
<p>Optimized zlib compression for level 2 through 9</p>
</td>
<td width="200">
<p>All GATK tools that write BAM files</p>
</td>
</tr>
<tr>
<td width="132">
<p>INFLATE decompression</p>
</td>
<td width="500">
<p>Optimized decompression for data compressed in the DEFLATE format</p>
</td>
<td width="200">
<p>All GATK tools that read BAM or block-gzipped VCF files</p>
</td>
</tr>
</tbody>
</table>

The GKL currently supports optimized native libraries for Linux and OSX and contains Java wrappers for GATK and HTSJDK. The compression and decompression kernels in the GKL provide a high level of acceleration for compression and decompression of BAM and block-gzipped VCF file formats used within the GATK suite.
 
GATK also supports the standard C/C++ applications through an optimized libz.so, a zlib drop-in replacement for optimized compression in a native C/C++ framework. 

GKL is open source and is available in Intel GitHub: <https://github.com/Intel-HLS/GKL>.  

For end users, these are integrated into GATK using the precompiled release on Maven Central.

#### NEXT: [Deploying BIGstack in Local Mode](https://github.com/Intel-HLS/BIGstack/wiki/Deploying-BIGstack-in-Local-Mode)