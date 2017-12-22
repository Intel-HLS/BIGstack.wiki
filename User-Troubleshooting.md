Check for a solution to your issue here before reporting a defect. If you encounter any of the issues
below, contact your administrator for assistance.
 
# Known Issues
## Slowness Observed When Writing Java Temporary Files to a Shared File System
 
The Picard and GATK toolkits use java temporary directory to write temporary files when executing workflows. In the current version of Cromwell, we have observed that the temporary directory is set to the current working directory. This causes slowness in some cases when the workflow task is writing to a shared file system.
 
If you observe this issue, contact your Administrator for assistance. They might be able to set you up with a local scratch storage to bypass this issue.
 
## Cromwell Unable to Connect to Docker Daemon
 
Hello World workflow running forever because Cromwell is unable to talk to Docker (even though docker daemon is running).
 
```
docker: Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?.
See 'docker run --help'.
```
 
Bug - Cromwell should report that the workflow failed, but status stays at "Running" forever Launched dockerScript manually outside of Cromwell, and can confirm that workflow succeeded.
 
## Docker Containers Exiting Without Output
 
Docker containers may occasionally exit without producing an RC output file that signals to the Condor executor that the job is complete. This is a known issue and results in workflow failure. Please contact your Intel representative for more information and our best practices for working around this limitation.
 
## Unresponsive Cromwell API
 
Sometimes the Cromwell API is unresponsive. This is a known issue and is typically observed when many jobs have been submitted to Cromwell simultaneously. If Cromwell does not become responsive after 10 minutes, contact your local administrator.
 
# Troubleshooting
 
Check for a solution to your issue here before reporting a defect.
 
## Workflow Task Running Indefinitely
 
Rarely, users may find that workflows do not complete as expected due to a workflow task that runs indefinitely. The workflow task that this issue occurs within occurs at random, but is more prevalent when the compute node is under high load. This issue is under investigation, but the recommended way to work around this issue is restarting the Docker daemon on the affected compute node. If you encounter this issue, contact your administrator.
 
## Workflows Stop Running
 
Workflows may occasionally stop running due to the condor queue reaching its default total job capacity (100k jobs). Please contact your local administrator in order to clear the HTCondor queue.
 
## Workflow Fails
 
When a workflow fails, perform the following checks:
 
1. Query the cromwell metadata endpoint to see if there is a relevant error message for your workflow ID by running this command: `curl -XGET 'http://localhost:8000/api/workflows/v1/<workflow_identifier>/metadata` \
If the logs report failures due to workflow errors, try fixing them yourself. If the problem is due to lack of docker image availability, permissions to files, or lack of resources to run the workflow, please contact your administrator.
 
## Out of Memory Errors
 
Out-of-memory errors may occasionally be reported in a workflow tasks because Cromwell does not currently support passing memory limits to Docker. Please contact your Intel representative for more information and our best practices for working around this limitation.
 
# Reporting an Issue
 
Before reporting an issue, be sure to check the sections above to see if your issue is described there. If it is not, and your administrator is unable to help, contact bigstack@intel.com