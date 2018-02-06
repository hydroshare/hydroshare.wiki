This document is part of the [Hydroshare Developers' Guide](developers-guide).

**NOTE** Screenshots may not exactly match with current settings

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
        - Root path: **/hydroshare**
        - Username: **hydro-service** (previously this was username:docker)
        - Auth type: **password**
        - Password: **docker**
        - Save password: **checked**
        - Web server root URL: **http://192.168.59.101:8000** (your IP may vary)
        - Press "Test SFTP Connection"
        
        <img src="images/hs-dev-pycharm-debug/test-connection.png" width="300" style="float:left">
        
        - Choose the "Mappings" tab
        
        <img src="images/hs-dev-pycharm-debug/deployment-server-2.png" width="700" style="float:left">
        
    - Mappings tab
        - Local Path: **/PATH/TO/LOCAL/REPOSITORY** (should already be correct)
        - Deployment Path: **/hydroshare**
        - Apply
        
        <img src="images/hs-dev-pycharm-debug/deployment-server-3.png" width="700" style="float:left">
 
### Configure the Project Interpreter        

Adding remote option from the small gear icon in the upper right corner of the panel
        
- Preferences > Project: > Project Interpreter > Add Remote
    - Deployment configuration: checked
    - Press the highlighted "Create" option
    
    <img src="images/hs-dev-pycharm-debug/project-interpreter-1.png" width="700" style="float:left">
    
    - TODO - update image to reflect new paths
    - Python interpreter path = "/usr/local/bin/python"
    - PyCharm helpers path = "/hydroshare/.pycharm_helpers"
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
        - Remote path: **/hydroshare**
    - Share: **checked**
    - Single instance only: **checked**
    - Redirect output to console: **unchecked**
    - Suspend after connect: **unchecked**
    - Press "OK"
    
    <img src="images/hs-dev-pycharm-debug/python-remote-debug-2.png" width="700" style="float:left">

### Editing Hydroshare Code to Activate Debugging

- Open the "\__init\__.py" located under the 'hs_core/views/' in PyCharm. Insert the following 4 lines of code as first 4 lines of code inside the function "my_resources". Use your discovered IP Address for **HOST_IP_ADDRESS**.

```python
import sys
sys.path.append("/home/docker/pycharm-debug")
import pydevd
pydevd.settrace('HOST_IP_ADDRESS', port=21000, suspend=False)
```

- Put a breakpoint (this is only to test that debugging works) inside the "my_resources" function on the following line:

```python
user = request.user
```

- Open the "docker-compose.template" file in PyCharm. Uncomment the line of code for pycharm debugging" `# - "/home/hydro/pycharm-debug:/pycharm-debug"`.

```bash
  volumes:
    # hydroshare repository
    - "HS_PATH:/hydroshare"
    # pycharm debugging
    - "/home/hydro/pycharm-debug:/home/docker/pycharm-debug"
    # log files
    - "HS_LOG_FILES:/var/log/hydroshare"
    # shared location for uwsgi.sock between containers
    - "/hs_tmp"
    # temp directory shared with celery workers
    - /shared_tmp
```

- Save the changes to the files

### Running the debugger

- From the PyCharm "Run" menu, select option "Debug 'hydroshare_debug'"  At this point within PyCharm console window you should see the following output:

```
Starting debug server at port 21000
Waiting for process connection...
Use the following code to connect to the debugger:
import pydevd
pydevd.settrace('HOST_IP_ADDRESS', port=21000, suspend=False)
```

### Rebuild Docker Containers to pick up changes

- From a terminal, issue a rebuild call to pick up the changes made to the docker-compose.template file. The rebuild call is only required once to establish the newly shared directory. Subsequent calls to re-ren the debugger can use `./hsctl restart`.

```bash
./hsctl rebuild
```

- Once rebuilt, click the my-resources tab of the running HydroShare instance in the browser and log in using built in admin user

<img src="images/hs-dev-pycharm-debug/browser.png" width="700" style="float:left">

- Upon signing in the PyCharm console should now display the debugging information for the chosen breakpoint

<img src="images/hs-dev-pycharm-debug/debug.png" width="700" style="float:left">