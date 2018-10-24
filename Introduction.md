Broad-Intel Genomics Stack (BIGstack) is an end-to-end, optimized solution on Intel® hardware for analyzing genomic data. It provides an efficient way to run pre-packaged, optimized workflows, including the GATK Best Practices workflow from the Broad Institute of MIT and Harvard. 

<p align="center">
    <strong><em>Figure 1:  BIGstack Overview</em></strong><br />
    <img src="https://github.com/Intel-HLS/BIGstack/blob/master/images/Layer-Cake.png">
</p>

BIGstack consists of ****(1)** a high performance computing (HPC) reference design** for running secondary analysis workflows and ****(2)** instructions on how to install** and run Broad Best Practices Workflows on an existing HPC cluster.

### (1) HPC Reference Design:
Intel Select Solution for Genomics is a reference design for an HPC cluster optimized for running secondary analysis applications.  Intel has benchmarked GATK on this reference design, achieving a throughput of 5 whole genomes (WGS) per compute node per day.  For full details on these internal performance benchmarks, please see [Intel's white paper](https://www.intel.com/content/www/us/en/healthcare-it/solutions/documents/accelerate-genomics-research-white-paper.html).  The design is available through each customers’ preferred vendor.

### (2) Install Instructions:  
This wiki focuses on the instructions to install and run Broad Best Practices Workflows on an existing system.  The first half ([Admin Guide](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide)) provides step-by-step instructions to install pre-requisites, which include a job scheduler, Docker, and MySQL, as well as Cromwell and Broad Best Practices Workflows.  The second half ([User Guide](https://github.com/Intel-HLS/BIGstack/wiki/User-Guide)) provides instructions on how to run Broad Best Practices Workflows, or WDLs, on the system.  

### Get Started

To Get Started on an existing HPC system, navigate to the [Admin Guide Overview](https://github.com/Intel-HLS/BIGstack/wiki/Admin-Guide).

BIGstack also includes support to run other open-source libraries of genomic analysis tools: Picard, BWA, and Samtools. Users specify the files to be analyzed, what tools they want to use, and the order in which the execution engine (Cromwell) performs the tasks using Workflow Description Language (WDL) files. WDL is a standard developed by the Broad Institute specifically for genomic analysis and is designed to be easily read and written by humans.

### Text Notation

This guide uses the following text notations:

* Code, filenames, file paths, and command-line commands are denoted with monospace font, like this: `git --version`
* In code and commands, variables are indicated by angle brackets <> around the variable in question. For example, if a command is written: `usermod -aG docker <username>`, you enter that text but with your username in place of `<username>`. 
In this example, if your username is j.schmoe, enter the command like this: `usermod -aG docker j.schmoe`
* Screen text is indicated by italics. For example, a step might read “Click _Save_.” This means clicking the button or link that reads “Save” on the screen.

#### NEXT: [Admin Guide](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment)