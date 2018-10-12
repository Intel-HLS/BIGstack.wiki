Use these commands to troubleshoot Cromwell and HTCondor:

### Cromwell:
_More helpful commands available in the [Cromwell Documentation](https://cromwell.readthedocs.io/en/develop/api/RESTAPI/#get-workflow-and-call-level-metadata-for-a-specified-workflow)_

1. Check the cromwell log file: `cat /var/cromwell/cromwell.log`
1. List all running Cromwell workflows: `curl -vXGET localhost:8000/api/workflows/v1/query?status=Running`
1. Look at log file for a specific workflow:  `cat ./cromwell-execution-logs/{WFID}.log`
1. Abort a specific workflow: `curl -vXPOST localhost:8000/api/workflows/v1/{WFID}/abort`
1. Re-start cromwell:  
1. Check that Cromwell is running: `ps aux | grep jar`

### Condor:
_More helpful commands available in the [Condor Documentation](https://research.cs.wisc.edu/htcondor/manual/v7.8/2_6Managing_Job.html)_

1. Check that condor is running:  `condor_status`
1. List all running HTCondor jobs and their JOB_IDs:  `condor_q`
    1. `-all` : List all jobs
    1. `-long {JOB_ID}` : List details for specific JOB_ID
    1. `-better-analyze {JOB_ID}`:  List details for specific JOB_ID
1. Kill a specific HTCondor job:  `condor_rm {JOB_ID}`