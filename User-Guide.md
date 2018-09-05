To run your first WDL workflow, we recommend starting with one of the Intel-Optimized Broad Best Practice workflows. Step-by-step instructions for running these workflows are listed below, followed by an expanded section that details how to run custom workflows on Broad-Intel Genomics Stack (BIGstack). Please contact your Intel representative for access to all the WDLs and the necessary configurations in the tutorial below.
 
## Tutorial
Pre-requisites:
* **Local mode:**
  * All local mode requirements in the BIGstack Administrator’s Guide
  * At least 50Gb available disk space
* **Cluster mode**
  * All pre-requisites have already been completed by your local administrator
 
Estimated Time for This Tutorial:

* **Level 1: 20k Single Sample Workflow (Recommended)**
  * Data Download time: 3-12 hours (this only needs to be done once per environment)
  * Active time: 15 minutes
  * Workflow Runtime / Output Evaluation: 30 minutes
* **Level 2: Exome Single Sample Workflow**
  * Data Download time: 3-12 hours (this only needs to be done once per environment)
  * Active time: 15 minutes
  * Workflow Runtime / Output Evaluation: 1 hours +/- 1 hour on BIGstack in cluster mode, depending on cluster load
* **Level 2: WGS Single Sample Workflow**
  * Data Download time: 3-12 hours (this only needs to be done once per environment)
  * Active time: 15 minutes
  * Workflow Runtime / Output Evaluation: 11 hours +/- 2 hours on BIGstack in cluster mode, depending on cluster load
* **Level 3: Exome Joint Discovery Workflow**
  * Data Download time: 3-12 hours (this only needs to be done once per environment)
  * Active time: 15 minutes
  * Workflow Runtime / Output Evaluation: 30 minutes

* **Level 1:** Simple scripts are available for running this workflow from start to finish, and data is downloaded automatically as part of those scripts.
* **Level 2:** Data must be downloaded separately (contact your Intel representative for more information), and path changes must be made to the workflow WDL/JSON files.
* **Level 3:** Requires the use of one of the Level 2 workflow outputs (WGS or Exome Single Sample output `vcf.gz` and `vcf.gz.tbi` files) as workflow input. Requires the user to navigate the workflow output directories, and modify the workflow JSON file with this path information.
 
## 20k Single Sample Workflow
To submit, monitor, and receive output from these workflows, follow these steps:
1. **Get access to the 20k_Tutorial** \
   The WDL and JSON files, datasets and tools needed to run the Germline Single-Sample Variant Calling workflow with a test dataset (20k) for this tutorial are available in https://github.com/Intel-HLS/BIGstack repository. If you have any issues working off this repository, contact your Intel representative.
   
   To clone the repository, run these commands:
    1. `git clone https://github.com/Intel-HLS/BIGstack.git`
    1. `cd 20k_Tutorial`

1. **Download genomic datasets** \
   If you are running this tutorial in cluster mode, run the script `step02_Download_Single_Sample_20k_Data.sh` in the `20k_Tutorial` folder to download all the files you need to run the workflow on the shared file system. \
   If another user has already followed this tutorial, this data may already be present on the shared file system, and you can proceed to step 3. \
   If you are following the tutorial in development mode, all data is downloaded to your local disk.

   **NOTE:** Modify the `DATA_PATH` variable in this script based on your shared file system path.

1. **Run the 20k Single Sample workflow** \
   You can submit the workflow to the Cromwell workflow engine using this script: `step03_Cromwell_Run_20k_Single_Sample_Workflow.sh`. 

   Before running this step, ensure that:
   * In the WDL file, modify https://github.com/Intel-HLS/BIGstack/blob/master/20k_Tutorial/PairedSingleSampleWf_noqc_nocram_optimized.wdl#L1265 to point to the path where the input files for this test datasets were downloaded to. 
   * In the JSON file, modify the paths to the input files if necessary if you modified the `DATA_PATH` above. 
   * In the JSON file, modify https://github.com/Intel-HLS/BIGstack/blob/master/20k_Tutorial/16T_PairedSingleSampleWf_optimized.inputs.20k.json#L48 to point to the path where your tools are downloaded.

   After running this script, the HTTP response and workflow submission information are written to `20k_submission_response.txt` in your home directory. Additionally, the workflow identifier (for example: `"id": "6ec0643c-1ea1-42bf-b60c-507cd1e3e96c"`), is written to the file `20k_WF_ID.txt`, which is used by the next couple of steps.

1. **Monitoring the 20k Single Sample Workflow** \
   To monitor the 20k Single Sample workflow, use the script `step04_Cromwell_Monitor_Single_Sample_20k_Workflow.sh`. 

   **_NOTE: This workflow takes ~20 minutes to complete. Once the workflow shows status of Succeeded, proceed to step 5._**

1. **View 20k Single Sample Workflow Output** \
To view the output of this tutorial 20k Single Sample workflow, execute `step05_Single_Sample_20k_Workflow_Output.sh`.

The above tutorial was enabled with GATK4 Germline Single Sample Variant Calling Workflow with a test dataset - 20k. The additional workflows discussed below have instructions in each section to get started.
 
## GATK4 Single Sample Workflow with WES or WGS datasets
 
Due to high compute and space requirements for this workflow (16+ cores, > 750 Gb available disk space), we only endorse running this workflow in cluster mode. This workflow is identical to the 20k Single Sample workflow in the previous section, but uses real exome data instead of test data.
 
The workflow and the JSON configurations are available at <https://github.com/gatk-workflows/intel-gatk4-germline-snps-indels> repository. The `README` file contains instructions on what changes to make to the WDL and JSON files, along with instructions on how to download and set up the tools needed for this workflow. 
 
There are multiple WDL/JSON files: each configured for a specific case of running WGS/WES - Latency/Throughput. To obtain access to the WES/WGS data to run these workflows, please contact your Intel or Broad representative.

## GATK4 Somatic Workflow with WGS datasets
 
Similar to the prior workflow, due to high compute and space requirements for this workflow (16+ cores, > 2TB available disk space), we only endorse running this workflow in cluster mode. 

The workflow and the JSON configurations are available at <https://github.com/gatk-workflows/intel-gatk4-somatic-with-preprocessing> repository. The `README` file contains instructions on what changes to make to the WDL and JSON files, along with instructions on how to download the datasets and set up the tools needed for this workflow. 
 
## Joint Discovery Workflow

This workflow requires at least 3 samples of WGS or 30 samples of WES to be processed and the VCF files generated from the single sample workflow before executing this workflow. After the Single Sample workflow has completed, locate the **.vcf.gz** and corresponding **.vcf.gz.tbi** files in its workflow execution directory (for example, `/cluster_share/cromwellexecutions/SingleSampleExome/WF-ID/call-MergeVCFs/execution`). These are the files that are used as input for the Joint Discovery Workflow. In addition to these inputs, contact your Intel representative to get the WDL/JSON files, along with tools and datasets, and a GenomicsDB intervals file that is required for the workflow, along with the open-source GenomicsDB docker image that is available at <https://hub.docker.com/r/intelhlsgenomicsdb/vcf_combiner/>. If you are running this workflow in cluster mode, please request that your local administrator install this if the requirement is not already satisfied.
 
## Creating Custom Workflows with docker images
 
Due to scalability issues observed with Docker when running with BIGstack for cluster scaling, we recommend non-docker workflows. However, you can also run your own workflows that use other Docker images as well. If this is your first time using an existing Docker image, we recommend following Broad's tutorial for creating a new Docker image using an existing Docker image as a base image. Because developing these workflows is frequently an iterative process, we recommend starting with local mode or developer mode, and testing your workflow / Docker images locally first. Once you have tested your workflow locally and verified that it is working as expected, you are ready to push your new Docker image to Docker Hub (this step is referenced in the Broad's tutorial). When you want to run your workflow on the BIGstack cluster in cluster mode, make sure that the Docker image name referenced in your WDL task's runtime block matches the string that was pushed to Docker Hub. For example, if you had previously pushed my-docker-image to Docker Hub with the command: docker push `bigstack_user/my_docker_image:latest`
 
Then your WDL should use the fully qualified image name (including username), so that it is pulled automatically when your workflow is run:
 
```
task task_1 {
   ...
   Runtime {
      ...
      docker: bigstack_user/my_docker_image:latest
      ...
      }
   }
...
```
 
For more information about creating your own WDL and JSON input files, see the Broad Institute's
WDL documentation here: <https://software.broadinstitute.org/wdl/documentation/>

#### NEXT: [User Troubleshooting](https://github.com/Intel-HLS/BIGstack/wiki/User-Troubleshooting)