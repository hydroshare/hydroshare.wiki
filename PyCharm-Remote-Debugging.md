**Author:Pabitra Dash***

This document is part of the Hydroshare Developers' Guide. This guide describes how to configure PyCharm for remote debugging Hydroshare python code running inside docker container:

Step-1:
* Start PyCharm. 
* From Run menu select "Edit Configurations". 
* In the "Run/Debug Configurations" window click on the Plus (+) toolbar button to create a new debug configuration. * From the "Add New Configuration" dropdown menu, select "Python Remote Debug" option
* In the "Name" field type a name for the configuration (.e.g. HS_Remote_Debug).
* In the "Local host name" field type(the host IP address): 172.17.42.1
* In the "Port" field type: 21000
* Uncheck checkbox "Redirect output to console"
* Uncheck checkbox "Suspend after connection"
* Check checkbox "Single instance only"
* Click on the "Apply" button. Then click on "OK" button to close this window.

Step-2:
