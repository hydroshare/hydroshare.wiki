This document is part of the [Hydroshare Developers' Guide](developers-guide).

## PyCharm configuration and debugging

Ensure that you already have a running instance of HydroShare and that it is up.

## Configure SSH Connection

From the PyCharm Preferences Panel (Settings on Windows)

###Configure the Deployment server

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
        - Web server root URL: **http://192.168.59.103:8000**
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

