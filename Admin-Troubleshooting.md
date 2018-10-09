If you run into trouble with BIGstack, check the troubleshooting suggestions for a solution.

1. [Known Issues](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Troubleshooting#known-issues) 
   1. [Slowness Observed When Writing Java Temporary Files to a Shared File System](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Troubleshooting/#slowness-observed-when-writing-java-temporary-files-to-a-shared-file-system) 
   1. [Docker Unresponsive Results in Cromwell Reporting job Running for Ever](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Troubleshooting#docker-unresponsive-results-in-cromwell-reporting-job-running-for-ever)
1. [TroubleShooting](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Troubleshooting#troubleshooting) 
   1. [Workflow Task Running Indefinitely](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Troubleshooting#workflow-task-running-indefinitely) 
   1. [Workflows Stop Running](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Troubleshooting#workflows-stop-running) 
   1. [I/O Errors in Stderr Files](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Troubleshooting#io-errors-in-stderr-files) 
   1. [Out of Memory Errors](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Troubleshooting#out-of-memory-errors) 
   1. [Docker Containers Exiting Without Output](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Troubleshooting#docker-containers-exiting-without-output) 
   1. [Unresponsive Cromwell API](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Troubleshooting#unresponsive-cromwell-api)
1. [Reporting an Issue](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Troubleshooting#reporting-an-issue)

# Known Issues

## Slowness Observed When Writing Java Temporary Files to a Shared File System
The Picard and GATK toolkits use Java temporary directory to write temporary files when executing workflows. In the current version of Cromwell, we have observed that the temporary directory is set to the current working directory here: [https://github.com/broadinstitute/cromwell/blob/29_hotfix/backend/src/main/scala/cromwell/backend/standard/StandardAsyncExecutionActor.scala#L186](https://github.com/broadinstitute/cromwell/blob/29_hotfix/backend/src/main/scala/cromwell/backend/standard/StandardAsyncExecutionActor.scala#L186). 
 
This causes slowness in some cases when the workflow task is writing to a shared file system. 
A temporary workaround for this is to set up local scratch storage of at least a few TBs in each of the compute nodes and consistently name it (for example, /mnt/app_hdd). Use this path instead of $cwd in the file linked above. Since this change is made to the Cromwell source code, use sbt assembly to recompile the Cromwell jar. 
 
If the workflow is a dockerized workflow, make sure the scratch storage volume is mounted as part of the docker run command for the HTCondor backend (or any other backend that you are using). The docker run command can be modified in Cromwell's reference.conf configuration file.
 
For example, if your local storage is /mnt/app_hdd, then your docker run command looks like this:
`docker run --rm -i -v /mnt/app_hdd:/mnt/app_hdd ${cwd}:${docker_cwd} ${docker} /bin/bash ${script}`

## Docker Unresponsive Results in Cromwell Reporting job Running for Ever

In this particular case we have issues when trying to run 128 jobs in parallel (submitted either in parallel or sequentially in quick succession). Docker containers keep on running forever even though the task has completed (confirmed by observing the rc file and condor_q). As a result, the workflow in execution never advances and it is reported as running for ever. This applies to new submission of workflows as well.
 
After restarting Docker and killing the docker container manually, the state of the job is changed and we are able to submit other workflows to completion. 

# Troubleshooting

## Workflow Task Running Indefinitely
Rarely, users may find that workflows do not complete as expected due to a workflow task that runs indefinitely. The workflow task that this issue occurs within occurs at random, but is more prevalent when the compute node is under high load. This issue is under investigation, but the recommended way to work around this issue is restarting the Docker daemon on the affected compute node. 
`systemctl restart docker`

If that does not solve the problem, check if the corresponding HTCondor job is in running or idle state. if it is idle, you can use condor_q -better-analyze <condor-job-id> to find out why the job is in idle state.
 
## Workflows Stop Running
 
Workflows may occasionally stop running due to the HTCondor queue reaching its default total job capacity (100k jobs). Once you get permission from active BIGstack users, you can increase this limit (to 100 million) with the following commands:
 
`condor_q -all (see total jobs in lower left corner)`
`systemctl stop condor && echo "MAX_JOBS_PER_OWNER=100000000" >> /etc/condor/condor_config.local && systemctl start condor`

## I/O Errors in Stderr Files
 
If users contact you regarding I/O errors in the stderr files of their workflow tasks, we recommend debugging with the following steps:
 
1. Ask them for the path to their error file.
 
    Example: 
 
    `cluster_share/cromwell-executions/Exome_GenericPreProcessingToGVCFWorkflow/052dde03-55f4-46a4-bdbc-90cbc08f8082/call-SamToFastqAndBwaMem/execution/stderr`
 
1. Determine which host the job executed on from the workflow log and get errors from compute node system log.
 
    Example: 
 
    `comp_host=$(cat /cluster_share/cromwell-executions/Exome_GenericPreProcessingToGVCFWorkflow/052dde03-55f4-46a4-bdbc-90cbc08f8082/call-SamToFastqAndBwaMem/execution/SamToFastqAndBwaMem.log | grep -i execute | grep -o -E [0-9]{1\,3}\\.[0-9]{1\, 3}\\.[0-9]{1\,3}\\.[0-9]{1\,3} | head -n 1)`
    `ssh $comp_host "cat /var/log/messages | grep -i error"`
 
1. If you find LustreError in any of the last command's output, please contact your Intel representative to resolve the issue. Otherwise, we recommend restarting the workflow that was affected, and reporting your findings to Intel if the problem persists.
 
## Out of Memory Errors
 
Out-of-memory errors may occasionally be reported in a workflow tasks because Cromwell does not currently support passing memory limits to Docker. Please contact your Intel representative for more information and our best practices for working around this limitation.
 
## Docker Containers Exiting Without Output
 
Docker containers may occasionally exit without producing an RC output file that signals to the Condor executor that the job is complete. This is a known issue and results in workflow failure. Please contact your Intel representative for more information and our best practices for working around this limitation.
 
## Unresponsive Cromwell API
 
Users may occasionally report that the Cromwell API is unresponsive. This is a known issue and is typically observed when many jobs have been submitted to Cromwell simultaneously. If Cromwell does not become responsive after 10 minutes, restart Cromwell using the command here: [https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#cromwell](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#cromwell)
 
## Reporting an Issue

Cromwell and GATK are open source tools developed and published by the Broad Institute.  Both have strong community forums and support:
Cromwell:  []
GATK:  [https://gatkforums.broadinstitute.org/gatk]
 
Before reporting an issue, be sure to check the troubleshooting sections above to see if your issue is described there.
If it is not, contact Intel at [bigstack@intel.com](mailto:bigstack@intel.com).