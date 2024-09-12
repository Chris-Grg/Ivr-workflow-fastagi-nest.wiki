Welcome to the Ivr-workflow-fastagi-nest wiki!

###  What it is?
<p> It is a FastAGI server and CRUD NestJs app. </p>

### What is it for?
It is used in pair with asterisk telephony system. The FastAgi server is used for creating an interactive voice response when a call is received. For eg: You call a number you will get press 1 for English and press 2 for Other language then you might be greeted with press 1 for account, press 2 for support, etc.

### How it works?
You create the entry point and branches by using the CRUD denoting a level to each node. Root node is 1 it's children are 2 and so on.
FastAGI code then takes the data from the database and performs necessary functions based on the type of the node.
IVR-> Play the specified audio and take input
Queue-> Call Queue
Extension-> Call extension

### CRUD
*  Create Node, Edit Node, Delete Node or Delete all

### Creating Node important points
*  There can only be one root node
*  Each type has specific options field that are required: audio name for IVR, queue name for queue and extension number for extension

