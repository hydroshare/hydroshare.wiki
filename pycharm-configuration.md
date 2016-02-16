This document is part of the [Hydroshare Developers' Guide](developers-guide).

The following has been written with the assumption that you're using the [hydrodev VM](virtualbox-and-the-hydrodev-vm) and have shared the **hydroshare** and **pycharm-debug** folders from your host machine as outlined in [virtualbox shared folders](virtualbox-shared-folders).

## PyCharm configuration and debugging

Ensure that you already have a running instance of HydroShare and that it is up and ready to receive connections.

### Configure the Deployment server

From the PyCharm Preferences Panel (Settings on Windows)

- Preferences > Build, Execution, Deployment > Deployment
    - Add Deployment server
        - Name: **hydrodev_1338**
        - Type: **SFTP**
        - Press "OK"
        
        <img src="images/hs-dev-pycharm-debug/deployment-server-1.png" width="700" style="float:left">
        
    - Connection tab
        - SFTP host: **192.168.59.101** (IP of the hydrodev VM)
        - Port: **1338**
        - Root path: **/home/docker/hydroshare**
        - Username: **docker**
        - Auth type: **password**
        - Password: **docker**
        - Save password: **checked**
        - Web server root URL: **http://192.168.59.101:8000**
        - Press "Test SFTP Connection"
        
        <img src="images/hs-dev-pycharm-debug/test-connection.png" width="300" style="float:left">
        
        - Choose the "Mappings" tab
        
        <img src="images/hs-dev-pycharm-debug/deployment-server-2.png" width="700" style="float:left">
        
    - Mappings tab
        - Local Path: **/PATH/TO/LOCAL/REPOSITORY** (should already be correct)
        - Deployment Path: **/home/docker/hydroshare**
        - Apply
        
        <img src="images/hs-dev-pycharm-debug/deployment-server-3.png" width="700" style="float:left">
 
### Configure the Project Interpreter        

Adding remote option from the small gear icon in the upper right corner of the panel
        
- Preferences > Project: > Project Interpreter > Add Remote
    - Deployment configuration: checked
    - Press the highlighted "Create" option
    
    <img src="images/hs-dev-pycharm-debug/project-interpreter-1.png" width="700" style="float:left">
    
    - Press "OK"
    
    <img src="images/hs-dev-pycharm-debug/project-interpreter-2.png" width="600" style="float:left">
    
    - Press "OK"
    
    <img src="images/hs-dev-pycharm-debug/project-interpreter-3.png" width="700" style="float:left">

    - Should now observe the Python packages being loaded from the running hydroshare container on the VM

### Configure Python Remote Debugger

From the "**Run**" menu select "**Edit Configurations**". 

    - In the "**Run/Debug Configurations**" window click on the "**+**" toolbar button to create a new debug configuration. 
    - From the "**Add New Configuration**" dropdown menu, select "**Python Remote Debug**" option
    
    <img src="images/hs-dev-pycharm-debug/python-remote-debug-1.png" width="700" style="float:left">
    
    - Name: **hydroshare_debug**
    - Local host name: **HOST_IP_ADDRESS** (can get this from [https://www.whatismyip.com](https://www.whatismyip.com))
    - Port: **21000**
    - Path Mappings: Add new
        - Local path: **/PATH/TO/LOCAL/REPOSITORY**
        - Remote path: **/home/docker/hydroshare**
    - Share: **checked**
    - Single instance only: **checked**
    - Redirect output to console: **unchecked**
    - Suspend after connect: **unchecked**
    - Press "OK"
    
    <img src="images/hs-dev-pycharm-debug/python-remote-debug-2.png" width="700" style="float:left">
