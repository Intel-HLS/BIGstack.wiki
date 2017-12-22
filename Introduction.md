Broad-Intel Genomics Stack (BIGstack) is an end-to-end, optimized solution on Intel® hardware for analyzing genomic data. It provides an efficient way to run pre-packaged, optimized workflows, including the GATK Best Practices workflow from the Broad Institute of MIT and Harvard. These complex workflows target scientific questions in the genomics community where the data analysis is done by running commonly available analysis tools.

BIGstack’s software stack includes two components developed by Intel for efficient and scalable execution of genomics workflows: GenomicsDB and the Genomics Kernel Library (GKL). GenomicsDB is a data store for genomic variants. It is based on the TileDB array storage manager, a system for efficiently storing, querying, and accessing sparse and dense matrix/array data. GKL is a collection of common, compute-intensive kernels used in genomic analysis tools. Intel and The
Broad Institute worked together to identify these kernels in GATK, and experts across Intel optimized the kernels for Intel architecture.

BIGstack also includes support to run other open-source libraries of genomic analysis tools: Picard, BWA, and Samtools. These tools perform a wide variety of tasks, from sorting and fixing tags to generating recalibration models. Users specify the files to be analyzed, what tools they want to use, and the order in which the execution engine (Cromwell) performs the tasks using Workflow Description Language (WDL) files. WDL is a standard developed by the Broad Institute specifically for genomic analysis and is designed to be easily read and written by humans.

## Text Notation

This guide uses the following text notations:

* Code, filenames, file paths, and command-line commands are denoted with monospace font, like this: `git --version`
* In code and commands, variables are indicated by angle brackets <> around the variable in question. For example, if a command is written: `usermod -aG docker <username>`, you enter that text but with your username in place of `<username>`. 
In this example, if your username is j.schmoe, enter the command like this: `usermod -aG docker j.schmoe`
* Screen text is indicated by italics. For example, a step might read “Click _Save_.” This means clicking the button or link that reads “Save” on the screen.

#### NEXT: [Architecture](https://github.com/Intel-HLS/BIGstack/wiki/Architecture)