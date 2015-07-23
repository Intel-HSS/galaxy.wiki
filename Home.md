<a name="HEAD"> </a>
# CCC Galaxy
Quoting the [Galaxy](http://galaxyproject.org/) project: 'Galaxy is an open, web-based platform for data intensive biomedical research. Whether on the free public server or your own instance, you can perform, reproduce, and share complete analyses.'

Galaxy has been chosen for CCC PoC (June 2015) since it satisfies, either partially or fully, many of the UI requirements for running workflows on the CCC. Apart from providing a UI for managing workflows, tracking history, and sharing datasets and results among users, Galaxy provides back-ends to several popular job schedulers to run compute tasks on a cluster. In CCC, Galaxy will run at the central site and provide a UI to submit workflows and compute tasks to the institutions.

Extensive material is available on the [Galaxy website](https://wiki.galaxyproject.org/Learn) for learning how to use Galaxy. That website should be your first resource for information - kindly do NOT shoot off an email to the admins or the CCC mailing list without looking on the website.

## Central Galaxy
To serve Galaxy in a federation environment, specific changes have been made to Galaxy. 
### KARTHIK TO ADD DETAILS ON WHAT CHANGED
Requirements for this central instance are in [1. Requirements](1. Requirements) and setup instructions are in [2. Installing a Central Instance](2. Installing\ a\ Central\ Instance).  
  
## Adding a new tool to Galaxy
Adding a new tool to Galaxy involves a few steps. The detailed description of the procedure is at the Galaxy ['Add tool tutorial' wiki page](https://wiki.galaxyproject.org/Admin/Tools/AddToolTutorial). A very short summary is as follows:

    * Create an XML tool definition file for your tool
    * Add tool to Galaxy by editing the file tool_conf.xml
    * Restart Galaxy daemon

An issue that arises is that any user who wishes to add a custom tool would need permissions to edit the tool_conf.xml file and restart the Galaxy processes.  In short, any new tool must be tested on a standalone install first and then only will they be imported to the central instance by the admins (CCC).

#### Tool import policy
To ensure that the central Galaxy instance isn't 'corrupted', users can setup a standalone instance of Galaxy on one of the machines as described in [3. Installing a Stand-alone Instance](3. Installing\ a\ Stand-alone\ Instance). Debugging the addition of new tools in Galaxy requires frequent modifications of configuration files and restarting the Galaxy processes - hence, users will work on their own standalone instance. Note that standalone instances of Galaxy will still submit compute jobs to the HTCondor system. Once the tool has been tested and verified, users can submit a pull request to https://github.com/Intel-HSS/galaxy which will then be merged (after verification) to the central instance by admins (CCC). 



## Getting Started  
*  [1. Requirements](1. Requirements)  
*  [2. Installing a Central Instance](2. Installing\ a\ Central\ Instance)
*  [3. Installing a Stand-alone Instance](3. Installing\ a\ Stand-alone\ Instance)  