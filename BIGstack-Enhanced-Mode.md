This document contains additional information to set up BIGstack cluster in enhanced mode. This setup consists of everything in cluster mode basic plus the various Workflow Platform BIGstack components to provide a GUI as well as an authentication mechanism. 

Figure 1 shows the software architecture of a typical BIGstack cluster mode enhanced installation.

<p align="center">
  <strong><em>Figure 1 BIGstack Cluster Mode Enhanced Architecture</em></strong><br />
  <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Diag_BIGstack_Architecture-rearranged.png">
</p>

In cluster mode enhanced, users communicate with BIGstack through their choice of interface: command line or graphical user interface (GUI). Local LDAP authentication is used to verify the user’s credentials, then the user can submit workflows and perform other tasks.

Cluster mode enhanced is similar to cluster mode basic (see https://github.com/Intel-HLS/BIGstack/wiki/Architecture), with the addition of:
* **Local LDAP Authentication**: LDAP authentication ensures that only users who have been granted access can interact with BIGstack.
* **Workflow Platform User Interface**: Users can choose between a GUI and a command-line interface.
* **Workflow Platform Frontend**: The Workflow Platform Frontend runs commands submitted through a user interface. It interacts with the local LDAP authentication server to authenticate users, retrieves user information from the Workflow Platform User Data module, and passes workflows submitted by an authenticated user on to Cromwell.
* **Workflow Platform User Data**: This component stores information about users.

The command-line and graphic user interfaces are described in detail in the BIGstack User Guide.

## Enhanced Mode Deployment
### Pre-Requisites
In addition to the Basic Mode install of BIGstack, the additional pre-requisites and software components needed for the Enhanced mode install of BIGstack are mentioned in the table below. Enhanced mode uses GUI or Frontend CLI (this involves authentication). 

<table width="0">
  <caption><strong><em>Table 1 Additional pre-requisites for configuring BIGstack Deployment in Enhanced Mode</em></strong></caption>
<tbody>
<tr>
<td width="190">
<p><strong>Pre-Requisite </strong></p>
</td>
<td width="190">
<p><strong>Version </strong></p>
</td>
<td width="400">
<p><strong>Function </strong></p>
</td>
<td width="400">
<p><strong>Notes</strong></p>
</td>
</tr>
<tr>
<td width="190">
<p><a href="https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Enhanced-Mode#npm">NPM</a></p>
</td>
<td width="190">
<p>3.10.10</p>
</td>
<td width="400">
<p>used by Workflow Platform User Interface.</p>
</td>
<td rowspan="3" width="400">
<p>Pre-requisite services using standard installation and configuration, to be installed on the application node of the appliance.</p>
</td>
</tr>
<tr>
<td width="190">
<p><a href="https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Enhanced-Mode#mongodb">MongoDB</a></p>
</td>
<td width="190">
<p>3.4.4</p>
</td>
<td width="400">
<p>Used by the Workflow Platform Frontend for caching.</p>
</td>
</tr>
<tr>
<td width="190">
<p><a href="https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Enhanced-Mode#elasticsearch">ElasticSearch</a></p>
</td>
<td width="190">
<p>2.4.1</p>
</td>
<td width="400">
<p>Used by Workflow Platform User Data as a data store.</p>
</td>
</tr>
<tr>
<td width="190">
<p><a href="https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Enhanced-Mode#openldap">OpenLDAP</a></p>
</td>
<td width="190">
<p>2.4</p>
</td>
<td width="400">
<p>Used by Workflow Platform Frontend and UI to authenticate users.</p>
</td>
<td width="400">
<p>Pre-requisite services using customized installation and configuration.</p>
</td>
</tr>
</tbody>
</table>

### NPM
To install NPM, run these commands:
1. `curl --silent --location https://rpm.nodesource.com/setup_6.x | bash -`
1. `yum install nodejs`

**Smoke Test** \
To confirm that your installation of NPM was successful, run this command: `npm -version` \
If it returns the installed version of NPM (`3.10.x`), the installation was successful.

### MongoDB
To install and configure MongoDB, follow these steps:
1. Create a file `/etc/yum.repos.d/mongodb-org-3.4.repo` with the following content:
    ```
    [mongodb-org-3.4]
    name=MongoDB Repository
    baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.4/x86_64/
    gpgcheck=1
    enabled=1
    gpgkey=https://www.mongodb.org/static/pgp/server-3.4.asc
    ```
1. Run these commands: 
    1. `yum install mongodb-org` 
    1. `systemctl start mongod` 
    1. `systemctl enable mongod`

**Smoke Test** \
To confirm that your installation of MongoDB was successful, run these commands:
1. `mongo -version` \
If MongoDB is running correctly, the system returns the MongoDB instance version.
1. `systemctl status mongod` \
If MongoDB is running correctly, the system returns the status of the MongoDB daemon.
1. Check the file `/var/log/mongodb/mongod.log` \
If MongoDB is running correctly, it has the line `[initandlisten]` waiting for connections on port. The port is configured in `/etc/mongod.conf` and is `27017` by default. 

### ElasticSearch
To install and start ElasticSearch, follow these steps:
1. Create a file `/etc/yum.repos.d/elasticsearch.repo` with the following content:
    ```
    [elasticsearch-2.x]
    name=Elasticsearch repository for 2.x packages
    baseurl=https://packages.elastic.co/elasticsearch/2.x/centos
    gpgcheck=1
    gpgkey=https://packages.elastic.co/GPG-KEY-elasticsearch
    enabled=1
    ```
1. Run these commands: 
    1. `yum install elasticsearch` 
    1. `systemctl start elasticsearch` 
    1. `systemctl enable elasticsearch`
 
**Smoke Test** \
To confirm that your installation of ElasticSearch was successful, run these commands:
1. `curl http://localhost:9200` \
If ElasticSearch is running correctly, the system returns data about the ElasticSearch instance.
1. `systemctl status elasticsearch` \
If ElasticSearch is running correctly, the system returns its status.

### OpenLDAP
This containerized instance of LDAP manages internal BIGstack users, and operates only within the BIGstack installation. It does not interact with or offer single-sign-on (SSO) with any non-BIGstack installations or networks.
 
To install OpenLDAP, follow these steps:
1. Run this command: `docker run -d -p 389:389 -e SLAPD_PASSWORD=<password> -e SLAPD_DOMAIN=cluster.local dinkel/openldap`\
This runs LDAP in a container. Use the password of your choice in place of `<password>`).\  
    **Note**: You also use this password to configure the Workflow Platform Frontend in [Workflow Platform User Interface](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Deployment#workflow-platform-user-interface).
1. Create a file called `data.ldiff` with the following content: \
    **Note**: Make sure the blank lines between the users are preserved in your copy of the file. \
    **Note**: The passwords for Bob and Alice are set to `bob` and `alice` respectively. You can change them by editing the file below.
    ```
    dn: ou=users,dc=cluster,dc=local
    ou: users
    objectClass: top
    objectClass: organizationalUnit
    
    dn: uid=admin,ou=users,dc=cluster,dc=local
    objectClass: top
    objectClass: account
    objectClass: posixAccount
    objectClass: shadowAccount
    cn: admin
    uid: admin
    uidNumber: 1000
    gidNumber: 1000
    homeDirectory: /home/admin
    loginShell: /bin/bash
    gecos: admin
    shadowExpire: -1
    shadowMax: 999999
    
    dn: uid=alice,ou=users,dc=cluster,dc=local
    objectClass: top
    objectClass: account
    objectClass: posixAccount
    objectClass: shadowAccount
    objectClass: extensibleObject
    cn: alice
    uid: alice
    uidNumber: 1010
    gidNumber: 1010
    homeDirectory: /home/alice
    loginShell: /bin/bash
    gecos: alice
    userPassword: alice
    
    dn: uid=bob,ou=users,dc=cluster,dc=local
    objectClass: top
    objectClass: account
    objectClass: posixAccount
    objectClass: shadowAccount
    objectClass: extensibleObject
    cn: bob
    uid: bob
    uidNumber: 1010
    gidNumber: 1010
    homeDirectory: /home/bob
    loginShell: /bin/bash
    gecos: bob
    userPassword: bob
    ```
    **Note**: The sample LDAP configuration file above creates three users, `admin`, `alice`, and `bob`. All the users are part of one organizational unit (`ou`), users.
1. Run these commands: 
    1. `yum install openldap-clients` 
    1. `ldapadd -h localhost -p 389 -c -x -D cn=admin,dc=cluster,dc=local -W -f data.ldiff` \
    Use the password you selected in step 1.
 
**Smoke Test** \
To confirm that your installation of OpenLDAP was successful, run this command: `ldapwhoami -vvv -h localhost -p 389 -D uid=alice,ou=users,dc=cluster,dc=local -x -w alice` \
If the system returns the following, the installation was successful:
```
ldap_initialize( ldap://localhost:389 )
dn:uid=alice,ou=users,dc=cluster,dc=local
Result: Success (0)
```


## BIGstack Enhanced Setup
Once all the appropriate pre-requisites and Cromwell have been installed, you can install the BIGstack components on the application node:
 
1. [Workflow Platform Frontend](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Enhanced-Mode#workflow-platform-frontend)
1. [Workflow Platform User Data](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Enhanced-Mode#workflow-platform-user-data)
1. [Workflow Platform User Interface](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Enhanced-Mode#workflow-platform-user-interface)

These components help add more functionality and flexibility for users and administrators to access BIGstack.

### Workflow Platform Frontend
To install the Workflow Platform Frontend, follow these steps: 
1. Run these commands: 
    1. `git clone https://github.com/Intel-HLS/workflow-platform-frontend` \
   This creates a directory named `workflow-platform-frontend` in the current working directory. 
    1. `cd workflow-platform-frontend` 
1. In `src/main/resources/application.conf`, make the following changes: 
    1. To enable authentication, set `enabled = true` in L26 
    1. To enable cors, set `enabled = true` in L40 
    1. To enable Frontend caching, set `enabled = true` in L47 
    1. Provide the password used while setting up LDAP in [this section](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Enhanced-Mode#openldap) in L33.
    **Note**: It may be necessary to set proxies before running the next step. To set proxies, run this command:
```
export JAVA_OPTS="$JAVA_OPTS -Dhttp.proxyHost=<proxy_host> -Dhttp.proxyPort=<proxy_port> -Dhttps.proxyHost=<proxy_host> -Dhttps.proxyPort=<proxy_port>"
```
1. Run this command: `sbt assembly` \
   If the command fails, run this command to try removing the cache: `rm -rf ~/.m2 ~/.ivy2 ~/.sbt`
1. Copy and rename the jar file from `target/scala-2.11/application.jar` to `/var/frontend/frontend.jar`
1. Run Workflow Platform Frontend in the background using this command, making sure that the log file is writable by the cromwell user: 
    ```bash
    nohup java -jar /var/frontend/frontend.jar server 2>&1 >> /var/frontend/frontend.log & 
    ```
**Note**: To run Workflow Platform Frontend in the foreground, run this command: `java -jar /var/frontend/frontend.jar` or this command: `java -jar /var/frontend/frontend.jar -Dconfig.file=app.conf`

### Workflow Platform User Data
To install Workflow Platform User Data, follow these steps:
1. Run these commands: 
    1. `git clone https://github.com/Intel-HLS/workflow-platform-user-data` 
    1. `cd workflow-platform-user-data`
1. Check that in this configuration file src/main/resources/application.conf, the following values are set correctly: 
    1. `workflowplatform_uidata.db.host` is the hostname where ElasticSearch runs (typically localhost). 
    1. `workflowplatform_uidata.api.port` is the port where Workflow Platform User Data runs (typically 8001).\
    **Note:** It may be necessary to set proxies before running the next step. To set proxies, run this command:
    ```
    export JAVA_OPTS="$JAVA_OPTS -Dhttp.proxyHost=<proxy_host> -Dhttp.proxyPort=<proxy_port>     -Dhttps.proxyHost=<proxy_host> -Dhttps.proxyPort=<proxy_port>"
    ```
1. Run this command: `sbt assembly` \
   If the command fails, run this command to try removing the cache: `rm -rf ~/.m2 ~/.ivy2 ~/.sbt`
1. Copy and rename the jar file from `target/scala-2.11/application.jar` to `/var/user-data/user-data.jar`
1. Run Workflow Platform User Data in the background using this command, making sure that the log file is writable by the cromwell user: 
    ```bash
    nohup java -jar /var/user-data/user-data.jar server 2>&1 >> /var/user-data/user-data.log &
    ```
    **Note**: To run Workflow Platform User data in foreground, run this command: `java -jar /var/user-data/user-data.jar`
1. If this is your first time following this procedure, continue to step 7. Otherwise, skip to step 8.
1. Create a file named `userDataIndex.json` with the following content:
    ```json
    {
	"mappings": {
		"user": {
			"properties": {
				"id": {
					"type": "string",
					"index": "not_analyzed"
				},
				"name": {
					"type": "string",
					"index": "not_analyzed"
				},
				"tags": {
					"type": "string",
					"index": "not_analyzed"
				},
				"startedDate": {
					"type": "date",
					"format": "yyyy-MM-dd'T'HH:mm:ss.SSSZZ"
				},
				"createdDate": {
					"type": "date",
					"format": "yyyy-MM-dd'T'HH:mm:ss.SSSZZ"
				},
				"updatedDate": {
					"type": "date",
					"format": "yyyy-MM-dd'T'HH:mm:ss.SSSZZ"
				}
			}
		},
		"project": {
			"_parent": {
				"type": "user"
			},
			"properties": {
				"name": {
					"type": "string",
					"index": "not_analyzed"
				},
				"tags": {
					"type": "string",
					"index": "not_analyzed"
				},
				"startedDate": {
					"type": "date",
					"format": "yyyy-MM-dd'T'HH:mm:ss.SSSZZ"
				},
				"createdDate": {
					"type": "date",
					"format": "yyyy-MM-dd'T'HH:mm:ss.SSSZZ"
				},
				"updatedDate": {
					"type": "date",
					"format": "yyyy-MM-dd'T'HH:mm:ss.SSSZZ"
				}
			}
		},
		"uiworkflow": {
			"_parent": {
				"type": "project"
			},
			"properties": {
				"name": {
					"type": "string",
					"index": "not_analyzed"
				},
				"tags": {
					"type": "string",
					"index": "not_analyzed"
				},
				"description": {
					"type": "string",
					"index": "not_analyzed"
				},
				"wdlFile": {
					"type": "string",
					"index": "not_analyzed"
				},
				"startedDate": {
					"type": "date",
					"format": "yyyy-MM-dd'T'HH:mm:ss.SSSZZ"
				},
				"createdDate": {
					"type": "date",
					"format": "yyyy-MM-dd'T'HH:mm:ss.SSSZZ"
				},
				"updatedDate": {
					"type": "date",
					"format": "yyyy-MM-dd'T'HH:mm:ss.SSSZZ"
				}
			}
		},
		"workflowinstance": {
			"_parent": {
				"type": "uiworkflow"
			},
			"properties": {
				"id": {
					"type": "string",
					"index": "not_analyzed"
				},
				"name": {
					"type": "string",
					"index": "not_analyzed"
				},
				"tags": {
					"type": "string",
					"index": "not_analyzed"
				},
				"description": {
					"type": "string",
					"index": "not_analyzed"
				},
				"json": {
					"type": "string",
					"index": "not_analyzed"
				},
				"options": {
					"type": "string",
					"index": "not_analyzed"
				},
				"startedDate": {
					"type": "date",
					"format": "yyyy-MM-dd'T'HH:mm:ss.SSSZZ"
				},
				"createdDate": {
					"type": "date",
					"format": "yyyy-MM-dd'T'HH:mm:ss.SSSZZ"
				},
				"updatedDate": {
					"type": "date",
					"format": "yyyy-MM-dd'T'HH:mm:ss.SSSZZ"
				}
			}
		}
	}
    }
    ```
1. Run these commands: 
    1. `curl -v -H "Content-Type: application/json" -X PUT http://127.0.0.1:9200/userdata -d <path_to_userDataIndex.json>` \
    This uses the JSON above to create an index in the ElasticSearch instance. 
    1. `curl -v -X GET http://127.0.0.1:9200/_cluster/health` \
   This checks the status of ElasticSearch. Make sure it is green (yellow is also acceptable when no replication is set) 
   before proceeding.

### Workflow Platform User Interface
To install Workflow Platform User Interface, follow these steps: 
1. Run these commands
    1. `git clone https://github.com/Intel-HLS/workflow-platform-user-interface` \
       This creates a directory named workflow-platform-user-interface in the current working directory. \
    1. `cd workflow-platform-user-interface/UI`
1. In `src/constants/index.js`, L77 - Change URL to `http://{IP address}:{frontend_port}`
    **Note**: It may be necessary to set proxies before running the next step. To set proxies, run these commands:
    ```npm
    npm config set strict-ssl false
    npm config set registry "http://registry.npmjs.org/"
    ```
1. Run these commands: 
    1. `npm --proxy <proxy-host:port> install` 
    1. `npm run build` 
    1. `npm install forever -g` \
      This installs Forever to run NPM in the background.
    1. `forever start -c node_modules/.bin/babel-node tools/distServer.js` \
      This runs the UI in the background.
1. To stop the UI, run this command: `forever stop tools/distServer.js`

#### Launching Workflow Platform User Interface
Launch web browser and navigate to the URL from step 2 above (default host is `localhost `and default port is `4000`). \
You can set the port to use by modifying this configuration file: 
`https://github.com/Intel-HLS/workflow-platform-user-interface/blob/master/UI/tools/distServer.js#L16`.

When the Workflow Platform User Interface launches, the login screen below appears. To log in, enter your LDAP username and password and click _Login_.

<p align="center">
    <strong><em>Figure 2 The BIGstack GUI Login Screen</em></strong>
    <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Screen_BIGstack_GUILoginScreen2.png">
</p>

For further details on the graphical user interface, see [Using the Graphical User Interface](https://github.com/Intel-HLS/BIGstack/wiki/User-Interface#using-the-graphical-user-interface).

### E2E Smoke Test (Hello World Workflow)
Once you have installed all the components necessary for your BIGstack configuration, test your system by following these steps:
1. Create a file named `HelloWorld.wdl` with the following content:
    ```
    task hello {
    	String name
    	command {
    		echo 'Hello ${name}!'
    	}
    	output {
    		File response = stdout()
    	}
    	runtime {
    		docker: "ubuntu"
    		memory: "2MB"
    		disk: "2MB"
    	}
    }
    workflow helloWorld {
    	call hello
    }
    ```
1. Create a file called HelloWorld.json with the following content:
    ```json
    {
       "helloWorld.hello.name": "World"
    }
    ```
1. Run the workflow:
    1. If authentication is disabled, provide a username in the header of the request. It can be any name: 
       ```bash
       curl -v -u <username>:<password> <frontend_host>:<frontend_port>/api/v1/workflowcollections –F wdlSource=@HelloWorld.wdl –F workflowInputs=@HelloWorld.json
       ```
    1. If authentication is enabled, provide an authentication header (or -u parameter) in the request: 
       ```bash
       curl -v <frontend_host>:<frontend_port>/api/v1 -H "Authorization: Basic <base64hash_of_string_username>:<password>" -F wdlSource=@HelloWorld.wdl -F workflowInputs=@HelloWorld.json
       ```
1. To check the status of a workflow, run this command: 
    ```bash
    curl -v -u <username>:<password> http://<frontend_host>:frontend_port>/api/v1/workflowcollections/<workflow_collection_identifier>/workflows
    ```
For further details on the command line interface, see [Frontend Quick Curl Command reference](https://github.com/Intel-HLS/BIGstack/wiki/User-Interface#quick-curl-command-reference).

## Troubleshooting
1. OpenLDAP Docker Container Exited Unexpectedly. \
   We have observed that once in a while, the OpenLDAP docker container exits unexpectedly. If Frontend endpoints' response come back with a 401 Unauthorized **“The supplied authentication is invalid”** error, then check to see if the OpenLDAP docker container is still running using a `docker ps -a`. If the OpenLDAP container has exited for some reason, request your Administrator to restart using the instructions provided in [OpenLDAP](https://github.com/Intel-HLS/BIGstack/wiki/BIGstack-Enhanced-Mode#openldap). 


## User Guide Addendum
The steps in the [BIGstack User Guide](https://github.com/Intel-HLS/BIGstack/wiki/BIGstackGuides_sidebar#user-guide) help users to get started on the Best Practices test workflows. In [20k workflow](https://github.com/Intel-HLS/BIGstack/wiki/Getting-Started#20k-single-sample-workflow), use the steps below in place of Steps 4 and 5 to submit and monitor workflows to the Workflow Platform Frontend instead of Cromwell.
 
1. For submitting to the workflow platform frontend in enhanced mode, modify the `USERNAME` and `PASSWORD` variables in `step04_Frontend_Run_20k_Single_Sample_Workflow.sh` with the OpenLDAP username and password provided to your administrator for configuring the OpenLDAP Authentication before submitting.

1. `step05_Frontend_Monitor_Single_Sample_20k_Workflow.sh` monitors the workflow submitted to the Workflow Platform Frontend. Modify the `USERNAME` and `PASSWORD` variables with the OpenLDAP username and password before submitting this script. 