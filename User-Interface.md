Broad-Intel Genomics Stack (BIGstack) includes several services, like Workflow Platform Frontend, Workflow Platform User Data, Cromwell, and others. The services all receive their instructions through the Workflow Platform Front End’s APIs.
 
For complete information about these APIs, ask your Intel representative for access to https://github.com/Intel-HLS/workflow-platform-frontend/blob/master/docs/api/api.md 

## Quick Curl Command Reference
 
* Retrieve workflow outputs: \
`curl -u -XGET USERNAME:PASSWORD 'http://HOSTNAME:PORT/api/v1/workflows/WORKFLOW_IDENTIFIER/outputs'`
* Retrieve workflow metadata: \
`curl -u -XGET USERNAME:PASSWORD 'http://HOSTNAME:PORT/api/v1/workflows/WORKFLOW_IDENTIFIER/metadata'`
* Retrieve workflow logs: \
    `curl -u -XGET USERNAME:PASSWORD`
    `'http://HOSTNAME:PORT/api/v1/workflows/WORKFLOW_IDENTIFIER/logs'`
* List workflow collection tags: \
`curl -u -XGET USERNAME:PASSWORD 'http://HOSTNAME:PORT/api/v1/tags'`
* Submit a workflow: \
`curl -XPOST -u USERNAME:PASSWORD http://HOSTNAME:PORT/api/v1/workflowcollections -F wdlSource=@FILENAME.wdl -F workflowInputs=@FIRST_FILENAME.json -F workflowInputs=@SECOND_FILENAME.json`
* List workflow collections: \
`curl -XGET -u USERNAME:PASSWORD http://HOSTNAME:PORT/api/v1/workflowcollections`
* List workflows: \
`curl -XGET -u USERNAME:PASSWORD` `http://HOSTNAME:PORT/api/v1/workflowcollections/WORKFLOW_COLLECTION_IDENTIFIER/workflows`
* Retrieve overall status: \
`curl -XGET -u USERNAME:PASSWORD`
`http://localhost:8080/api/v1/workflowcollections/overallstatus`
* Retrieve overall status for given workflow collections:\
`curl -XGET -u USERNAME:PASSWORD 'http://localhost:8080/api/v1/workflowcollections/WORKFLOW_COLLECTION_IDENTIFIER/overalls`
`tatus'` 
* Retrieve task summary: \
`curl -XGET -u USERNAME:PASSWORD http://localhost:8080/api/v1/workflows/WORKFLOW_IDENTIFIER/tasksummary`
* List tasks: \
`curl -XGET -u USERNAME:PASSWORD http://localhost:8080/api/v1/workflows/WORKFLOW_IDENTIFIER/tasks`
* Abort a workflow: \
`curl -XPUT -u USERNAME:PASSWORD http://localhost:8080/api/v1/workflows/abort -d 'WORKFLOW_IDENTIFIER'`
 
## Using the Graphical User Interface
 
This section describes how to perform tasks with BIGstack using the graphical user interface (GUI).

### Logging In

To log in to the BIGstack GUI, follow these steps:
 
1. In a web browser, go to the URL provided by your administrator.\
The login screen appears.
    <p align="center">
       <strong><em>Figure 1 The BIGstack GUI Login Screen</em></strong>
       <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Screen_BIGstack_GUILoginScreen2.png">
    </p>
1. Enter your username and password. To check your password, click the eye icon below the Password text box. This makes the text visible.
1. Click _Login_. \
The BIGstack GUI appears.
    <p align="center">
       <strong><em>Figure 2 The BIGstack GUI Home Page</em></strong>
       <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Screen_BIGstack_GUIMainScreen.png">
    </p>
  
### The Header
 
The Header is the blue bar across the top of the screen.
    <p align="center">
       <strong><em>Figure 3 The BIGstack GUI Header</em></strong>
       <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Screen_BIGstack_GUIHeader.png">
    </p>
The header contains different buttons depending on what actions are available to you. When you are looking at the workflow overview page, your options are (from left to right):
 
* _Home_: Returns you to the Home page.
* _Launch workflow collection_: Opens the Launch a _Workflow Collection_ dialog.
* _User Profile_: Opens the _User Profile_ dialog.
 
### Workflow Overview Page
 
The Workflow Overview page includes several sections:
 
* **Workflow collection status summary:** Displays the number and status of your workflow collections. These are color coded:
    * **Green:** Complete
    * **Yellow:** In progress
    * **Red:** Failed
* **Main panel:** Displays details about a selected workflow.
* **Left panel:** Displays a list of your launched workflow collections, with color-coded bars showing their status.
* **Right panel:** Displays the details of the workflows in the workflow collection currently selected in the left panel.\
To filter the workflows displayed in the right pane by status, click the corresponding status above the list of workflows. For example, click Failed to see only the workflows that are in the failed state. These are boxed in red in the figure below.
    <p align="center">
       <strong><em>Figure 4 Filtering the Workflow List by Status</em></strong>
       <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Screen_BIGstack_GUIFilterWorkflowByStatus.png">
    </p>

### Launching a Workflow Collection
 
A workflow collection is a grouping of instances of a particular workflow. For example, if you launch a workflow collection containing the WDL file myworkflow.wdl and several JSON files titled input1.json, input2.json, input3.json, and so on, instances of the workflow launch with one instance per JSON file. So, you would have an instance consisting of myworkflow.wdl and input1.json, an instance consisting of myworkflow.wdl and input2.json, and so on.
 
To launch a workflow collection, follow these steps:
 
1. From the Workflow Overview page, click Launch workflow collection in the header.\
    The _Launch workflow collection_ dialog appears (see Figure 5 below).
        <p align="center">
           <strong><em>Figure 5 The _Launch workflow collection_ Dialog</em></strong>
           <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Screen_BIGstack_GUILaunchWorkflowCollection.png">
        </p>
    **Note:** All fields marked with an asterisk (*) are required.
1. Enter the workflow collection’s name in the Workflow collection name field.\
    **Note:** You can add workflow instances to an existing workflow collection by using the collection’s exact name.
1. Use the Workflow collection tags drop-down menu to select from existing tags, or enter a new tag and press Tab to add it to the drop-down.
1. Upload your WDL file by dragging it from your computer desktop into the corresponding gray box in the Launch workflow collection dialog, or by clicking browse and selecting it in the _Browse_ dialog.\
    **Note:** Only one WDL file can be submitted.
1. Upload one or more JSON input files by dragging it from your computer desktop into the gray box in the Launch workflow collection dialog or by clicking browse and selecting it in the Browse dialog.\
Any number of JSON input files can be submitted.
1. If necessary, upload a WDL option file by dragging it from your computer desktop into the corresponding gray box in the Launch workflow collection dialog or by clicking _Browse_ and selecting it in the _Browse_ dialog.
1. Click _Submit_.\
If the submission is successful, a short message appears in a green box in the upper right corner of the screen and the new workflow collection appears in the left panel.\
If the submission is unsuccessful, a short message appears in a red box in the upper right corner of the screen. Make any required corrections and try again, or contact your administrator
 
### Filtering Workflow Collections
 
By default, the workflow collections listed in the left panel are sorted by date, from newest to oldest.
 
To filter the workflow collections listed in the left panel, follow these steps:
 
1. Click the Filter icon at the top of the list (see Figure 6 below).\
The _Filter By_ dialog appears (see Figure 7below).
    <p align="center">
       <strong><em>Figure 6 The Filter Icon </em></strong><br>
       <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Screen_BIGstack_GUIFilter.jpg">
    </p>
    <p align="center">
       <strong><em>Figure 7 The <I>Filter By</I> Dialog</em></strong><br>
       <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Screen_BIGstack_GUIMainScreenFilterBy.png">
    </p>
1. To filter by tags, select _Tags_ from the drop-down menu, then click _Done_.
1. To filter by date, select a start date and/or end date using the date selection boxes and the calendar dialog, then click _Done_.
 
### Searching Workflow Collections
 
To search for a workflow collection by name, follow these steps:
 
1. Click in the Search workflow collections text box in the upper left corner of the screen\
**NOTE:** The Filter icon changes to black to indicate that a filter is in use.
    <p align="center">
       <strong><em>Figure 8 The Search Workflow Collections Text Box</em></strong>
       <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Screen_BIGstack_GUIMainScreenSearch.png">
    </p>
1. Type part or all of the name of the workflow collection you want to find.
1. Press Enter.\
A list of all matching workflow collections appears in the left panel.
 
### Aborting a Workflow Collection
 
Workflow instances that are in progress can be aborted.
 
To abort one or more workflows, follow these steps:
 
1. In the left panel, find and click the workflow collection containing the workflow instance(s) you
want to abort.
The workflow collection’s workflow instances appear in the right panel.
    <p align="center">
       <strong><em>Figure 9 Abort Options</em></strong>
       <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Screen_BIGstack_GUIMainScreenAbortWorkflow.png">
    </p>
1. If the workflow collection has any in-progress workflow instances, the Abort options indicated
in Figure 9 are available. These options are:
    * **Abort:** Click to abort the selected workflow instances.
    * **Select In Progress:** Select all in-progress workflow instances in the collection.
    * **Top checkbox:** Select all workflow instances in the collection.
    You can also select individual workflow instances by clicking their respective checkboxes.
1. Once you have selected all the workflow instances you want to abort, click _Abort_.\
A confirmation dialog appears.
1. Click _Abort_.
 
### Tasks
 
To view the tasks of an individual workflow instance, follow these steps:
 
1. In the left panel, click the workflow collection containing the workflow instance whose tasks you
want to view.
The workflow instances in the selected workflow collection appear in tiles in the right panel.
1. In the right panel, click the tile for the workflow instance whose tasks you want to view.
The workflow instance tile expands to display the order, name, elapsed time, and status of all
tasks in the workflow.
1. Click the expanded tile to collapse it, or click an individual task to view its task report.
The task report pop-up appears.
1. Click _Done_ to close the report pop-up.

## Logging Out
 
To log out, click your name in the upper right corner of the screen and click _Logout_.
 
    <p align="center">
       <strong><em>Figure 10 Logging Out</em></strong>
       <img src="https://github.com/Intel-HLS/BIGstack/wiki/images/Screen_BIGstack_GUILogOut.png">
    </p>
 
#### NEXT: [User Troubleshooting](https://github.com/Intel-HLS/BIGstack/wiki/User-Troubleshooting)