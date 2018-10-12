Use these commands to troubleshoot cromwell and condor:

1. Cromwell:
    1. List all running HTCondor jobs: condor_q --all
    1. List all running Cromwell workflows: curl -vXGET localhost:8000/api/workflows/v1/query?status=Running
    1. Check that no Cromwell workflows are running: curl -vXGET localhost:8000/api/workflows/v1/query?status=Running
    1. Abort a specific workflow: curl -vXPOST localhost:8000/api/workflows/v1/{WFID}/abort

1. Condor: