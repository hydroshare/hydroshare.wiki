# DEPRECATED
This document is part of the [Hydroshare Developers' Guide](developers-guide).

### Shared folders from host to guest in VirtualBox

After downloading the hydrodev image and importing it into your VirtualBox installation you will want to share two host folders with the guest VM. For this example we will use the terminal application in OS X as the host.

1. Clone the hydroshare repository on your host from the [hydroshare repository](https://github.com/hydroshare/hydroshare) 
	- When finished you should have a folder named **hydroshare** on the host with the contents of the repository in it.
	
	```bash
	git clone https://github.com/hydroshare/hydroshare.git
	```
	- This results in a folder named `hydroshare` containing the code for the HydroShare project.
2. Create a folder named **pycharm-debug** on your host.
	- Locate and copy the file named **pycharm-debug.egg** from the PyCharm installation files into the newly created **pycharm-debug** folder.
	- We do this because as the versions of PyCharm update it is simple to replace the required pycharm debugging files from the host as opposed to installing something on the guest that can easily deprecate.
	
	```bash
	mkdir pycharm-debug
	cp /Applications/PyCharm.app/Contents/debug-eggs/pycharm-debug.egg pycharm-debug
	```
	- This results in a folder named `pycharm-debug` containing the appropriate **pycharm-debug.egg** file.
3. Configure two new folder shares in the VirtualBox settings for the hydrodev guest.
	- VirtualBox Manager > Settings > Shared Folders
	
	<img src="https://raw.githubusercontent.com/wiki/hydroshare/hydroshare/images/hs-dev-shared-folders/shared-folders-empty.png" width="600" style="float:left">
	- Click the **Adds new shared folder** icon (**TODO** - add screenshots)
		- Folder Path: Navigate to the location of the **hydroshare** directory on the host
		- Folder Name: **hydroshare**
		- Read-only: **Unchecked**
		- Auto-mount: **Checked**
		
		<img src="https://raw.githubusercontent.com/wiki/hydroshare/hydroshare/images/hs-dev-shared-folders/share-hydroshare.png" width="400" style="float:left">
	- Click the **Adds new shared folder** icon
		- Folder Path: Navigate to the location of the **pycharm-debug** directory on the host
		- Folder Name: **pycharm-debug**
		- Read-only: **Unchecked**
		- Auto-mount: **Checked**
		
		<img src="https://raw.githubusercontent.com/wiki/hydroshare/hydroshare/images/hs-dev-shared-folders/share-pycharm-debug.png" width="400" style="float:left">
	- Click **OK** to save
	
	<img src="https://raw.githubusercontent.com/wiki/hydroshare/hydroshare/images/hs-dev-shared-folders/shared-folders-finish.png" width="600" style="float:left">
4. On the next start up of the guest VM, a script will execute that mounts these two directories to preconfigured mount points within the guest VM.
	- Reference: `/etc/rc.local`
	
	```vim
	#!/bin/sh -e
	#
	# rc.local
	#
	# This script is executed at the end of each multiuser runlevel.
	# Make sure that the script will "exit 0" on success or any other
	# value on error.
	#
	# In order to enable or disable this script just change the execution
	# bits.
	#
	# By default this script does nothing.
	
	### Optional settling time based on user observation
	sleep 10s
	
	### HydroShare repository
	mount -t vboxsf -o uid=1000,gid=1000 hydroshare /home/hydro/hydroshare
	
	### PyCharm Debugging directory
	mount -t vboxsf -o uid=1000,gid=1000 pycharm-debug /home/hydro/pycharm-debug
	
	exit 0
	```
	- The `/etc/rc.local` script can also be run manually from within the guest if the user wishes to update the folder mounts while the guest VM is running: `$ sudo /etc/rc.local`
	
	
### Populate the pycharm-debug folder

On the next run of the guest VM, login as user **hydro** (host SSH client or on guest directly) and verify that both of the shared folders contain the data that was populated by the host.

- `/home/hydro/hydroshare/`: Contains the contents of the hydroshare repository
- `/home/hydro/pycharm-debug/`: Contains the **pycharm-debug.egg** file

Once verified, cd into the `/home/hydro/pycharm-debug/` folder and unzip the egg files into the folder.

```bash
$ cd /home/hydro/pycharm-debug/
$ unzip pycharm-debug.egg
```
