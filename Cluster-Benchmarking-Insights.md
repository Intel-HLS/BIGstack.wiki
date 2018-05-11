* **Linux limits on #processes and #open file descriptors** \
      Increase per process to a high value (~1M) on the Cromwell node and 100K on the compute nodes to be safe

* **Version lock packages which should not be updated** \
      ```yum versionlock mysql-community-libs mysql-community-client mysql-community-common mysql-community-server```

* **Update BIOS and firmware**

* **Set Linux frequency governor to performance** \
      ```cpupower -c all frequency-set -g performance```

* **Using Tmp space** \
      Ensure that the compute tasks use the local drive(s) for tmp files (not shared FS like Lustre) \
      Mount the high volume drives to `/tmp` and modify Cromwell to use the tmpDir as prescribed here. 

* **Reserve memory for non-compute tasks** \
      Currently, 8GiB seems to be working for us - lower values could possibly work (but untested) \
      Open `/etc/condor/config.d/compute` and add `RESERVED_MEMORY=8192`

* **Lustre** \
      Disable sync calls in the Cromwell scripts \
      In `/var/cromwell/reference*.conf`, add the following to the HtCondor Config section: \
          ```script-epilogue = ""```

* **Disable swappiness for Condor jobs only - after all the HTCondor setup is done** 
     1. Swap on HDD local storage based system causes a lot of job thrashing - so we propose to disable it. However, unless you are specifying the worst case memory requirement for jobs, you will see OOM errors. The idea is to specify a good enough value for memory (~80% of job instances) and then retry those instances which fail with double the amount of memory (and keep repeating till success or some threshold cutoff reached). 
     1. We have observed that this is also required for low memory systems where you might see the page cache and app memory competing for physical memory pages. It's not clear why but the kernel thinks it's beneficial to keep a large page cache (XFS) and swap out app memory.

* **Transient errors with Cromwell and Condor**
     1. Modified `condor_submit` and `condor_q` wrappers to avoid Cromwell to throw transient errors from missing/incomplete rc files. These wrappers allow Condor to retry jobs as well. 
     1. Added a cron job that checks condor status and updates memory/releases jobs if held state. This script runs every 5 minutes. 

* **HTCondor job event log and stderr/stdout files** 
     1. Moving the HTCondor job event log (`execution.log`), stderr and stdout files off the Lustre filesystem: 
           The HTCondor schedd daemon uses `fdatasync()` each time it updates the job event log file. Doing this on a shared file system adds a lot of bottleneck. Use a modified `condor_submit` wrapper script that moves the files off the Lustre filesystem. The directory where these files are moved to should be on a local FS on a local disk.


**NOTE: If you need access to any of these scripts, kindly contact your Intel representative.**
