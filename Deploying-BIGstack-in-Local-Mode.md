To use Broad-Intel Genomics Stack (BIGstack) in development mode, follow the steps listed below. These instructions are intended for Centos 7.x / RHEL 7.x, but expert users may follow other Docker and Cromwell deployment guides provided online for other Linux distributions. However, any other guides found elsewhere are not endorsed by Intel, and no support will be provided for these alternative deployment configurations.
 
Environment Prerequisites
* sudo permissions on your local development environment
* \> 50 Gb Available Disk Space
 
To deploy BIGstack in local mode or development mode, follow these steps: 
 
1. Install Docker 17.04.0-ce
    1. If necessary, install yum-utils by running this command: `yum install -y yum-utils device-mapper-persistent-data lvm2`
    1. Set up a Docker installation for yum by running this command: `yum-config-manager -- add-repo https://download.docker.com/linux/centos/docker-ce.repo`
    1. Run this command: `yum install docker-ce`
    1. Run this command: `systemctl start docker`
    1. Add the user who will run Cromwell to the Docker group by running this command: `usermod -aG docker <username>`
    1. Log out and log in again in order for the Docker group to take effect.
1. Install Cromwell v29 by running the following commands:
    1. `mkdir /cluster_share`
    1. `chmod -R 777 /cluster_share`
    1. `cd /cluster_share`
    1. `wget https://github.com/broadinstitute/cromwell/releases/download/29/cromwell -29.jar`
    1. `nohup java /cluster_share/cromwell-29.jar server &`
 
#### NEXT: [Getting Started](https://github.com/Intel-HLS/BIGstack/wiki/Getting-Started)