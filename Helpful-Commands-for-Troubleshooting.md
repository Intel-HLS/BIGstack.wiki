Use these commands to troubleshoot cromwell and condor:

# Cromwell:

1. **List all running Cromwell workflows**: curl -vXGET localhost:8000/api/workflows/v1/query?status=Running
1. **Abort a specific workflow**: curl -vXPOST localhost:8000/api/workflows/v1/{WFID}/abort

# Condor:

1. List all running HTCondor jobs: condor_q --all