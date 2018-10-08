The Broad Institute provides a few options for installing GATK, including (1) a Docker image with the latest tools, (2) a gradle build and (3) downloading a zip file.  The instructions below are for the third option.  

Detailed instructions for all three options can be found on the Broad Institute's [Quick Start Guide](https://software.broadinstitute.org/gatk/documentation/quickstart.php).

Create a tools folder within the shared file system:
1. `mkdir /clustershare/tools`
1. `cd /clustershare/tools`

Pull GATK from the Broad Institute's github repo and unzip to the tools directory:
1. `wget https://github.com/broadinstitute/gatk/releases/download/4.0.8.1/gatk-4.0.8.1.zip`
1. `unzip gatk-4.0.8.1.zip`

To test the install, run either
1. `gatk --help` or 
1. `gatk --list` (Lists all installed tools)

Once GATK is installed, add the directory with gatk.exe to the path:
1. `cd /clustershare`
1. `export PATH=/clustershare/tools/gatk-4.0.8.1:$PATH`

Re-run `gatk --help` or `gatk --list` from any folder on the shared file system to test the path is set.

Once GATK is successfully installed, continue to the [User Guide](https://github.com/Intel-HLS/BIGstack/wiki/User-Guide)
