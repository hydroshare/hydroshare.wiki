## Shared Folders and Remote Debugging

### Terminology

- Host - This is your local platform, this document will only address Window's and Mac OS X platforms
- Guest - This is the hydrodev VM found [here](http://distribution.hydroshare.org/public_html/)
- HydroShare - The running docker instance of the HydroShare application

### Goals

1. Share the **hydroshare** and **pycharm-debug** folders from the host with the hydrodev guest VM.
2. Configure the PyCharm Remote Debugging tool to work with the HydroShare application.
3. Verify remote debugging from the host to the running HydroShare application within the hydrodev guest VM.

### Pre-requisites

Windows

- Git - installed from git-bash
- SSH Client - installed using putty or similar
- PyCharm - installed from jetbrains using the HydroShare license (Contact Ray if you require the license)

Mac OS X

- Git - installed from Xcode
- SSH Client - built into Terminal
- PyCharm - installed from jetbrains using the HydroShare license (Contact Ray if you require the license)

---

### Shared folders from host to guest in VirtualBox

After downloading the hydrodev image and importing it into your VirtualBox installation you will want to share two host folders with the guest VM.

1. Clone the hydroshare repository on your host from the [hydroshare repository](https://github.com/hydroshare/hydroshare) 
	- When finished you should have a folder named **hydroshare** on the host with the contents of the repository in it.
2. Create a folder named **pycharm-debug** on your host.
	- Locate and copy the file named **pycharm-debug.egg** from the PyCharm installation files into the newly created **pycharm-debug** folder.
	- We do this because as the versions of PyCharm update it is simple to replace the required pycharm debugging files from the host as opposed to installing something on the guest that can easily deprecate.
3. Configure two new folder shares in the VirtualBox settings for the hydrodev guest.
	- VirtualBox Manager > Settings > Shared Folders
	- Click the **Adds new shared folder** icon (**TODO** - add screenshots)
		- Folder Path: Navigate to the location of the **hydroshare** directory on the host
		- Folder Name: **hydroshare**
		- Read-only: **Unchecked**
		- Auto-mount: **Checked**
	- Click the **Adds new shared folder** icon
		- Folder Path: Navigate to the location of the **pycharm-debug** directory on the host
		- Folder Name: **pycharm-debug**
		- Read-only: **Unchecked**
		- Auto-mount: **Checked**
	- Click **OK** to save
4. On the next start up of the guest VM, a script will execute that mounts these two directories to preconfigured mount points within the guest VM.
	- Reference: `/etc/rc.local`
	
	```bash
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

On the next run of the guest VM, login as user **hydro** and verify that both of the shared folders contain the data that was populated by the host.

- `/home/hydro/hydroshare/`: Contains the contents of the hydroshare repository
- `/home/hydro/pycharm-debug/`: Contains the **pycharm-debug.egg** file

Once verified, cd into the `/home/hydro/pycharm-debug/` folder and unzip the egg files into the folder.

```bash
$ cd /home/hydro/pycharm-debug/
$ unzip pycharm-debug.egg
```

---

### SSH from the host to the guest

1. determine IP of **vboxnet0** for the host (on Window's this was called something different)
	- Launch the terminal from within the guest and get the value of **eth1** using `ifconfig`
	- In this exmaple, it was found the **eth1** is set to **192.168.56.102**
		
```bash
$ ifconfig
docker0   Link encap:Ethernet  HWaddr 02:42:9e:14:78:36
          inet addr:172.17.0.1  Bcast:0.0.0.0  Mask:255.255.0.0
          inet6 addr: fe80::42:9eff:fe14:7836/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:200591 errors:0 dropped:0 overruns:0 frame:0
          TX packets:235149 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:55700312 (55.7 MB)  TX bytes:52443369 (52.4 MB)

eth0      Link encap:Ethernet  HWaddr 08:00:27:89:a9:d7
          inet addr:10.0.2.15  Bcast:10.0.2.255  Mask:255.255.255.0
          inet6 addr: fe80::a00:27ff:fe89:a9d7/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:3701 errors:0 dropped:0 overruns:0 frame:0
          TX packets:3118 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:1379007 (1.3 MB)  TX bytes:316686 (316.6 KB)

eth1      Link encap:Ethernet  HWaddr 08:00:27:1f:97:a1
          inet addr:192.168.56.102  Bcast:192.168.56.255  Mask:255.255.255.0
          inet6 addr: fe80::a00:27ff:fe1f:97a1/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:243296 errors:0 dropped:0 overruns:0 frame:0
          TX packets:205466 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:53340222 (53.3 MB)  TX bytes:59266080 (59.2 MB)
```
	
- Using the value found for **eth1**, ssh from the host to the guest (password is **hydro**)

```bash
$ ssh hydro@192.168.56.102
hydro@192.168.56.102's password:
Welcome to Ubuntu 15.10 (GNU/Linux 4.2.0-22-generic x86_64)
```
**TODO**

- Add blurb about duplicate knownhost entries
- clear using `$ ssh-keygen -R IP_ADDRESS` from the host, and retry login

Once the local IP of the guest is known, there is no need to interact with it directly if you don't want to as all necessary commands can be issued from an ssh client logged into the guest.

---

### PyCharm configuration

**TODO** - screenshots for configuration

With the **hydroshare** and **pycharm-debug** folders now being shared from the host to the guest it is time to configure PyCharm to work with the codebase as it runs HydroShare on the guest.

It will be necessary to have the HydroShare applciaiton running on the guest in order to effectively configure PyCharm Remote Debugging. This can be accomplished by ssh-ing into the guest and running the application from the `hsctl` script.

```bash
$ ssh hydro@192.168.56.102
hydro@192.168.56.102's password:
Welcome to Ubuntu 15.10 (GNU/Linux 4.2.0-22-generic x86_64)

~$ cd /home/hydro/hydroshare/
~$ ./hsctl rebuild --db
```

Once the script completes, you can verify that the applciaiton is running by looking at the output of a `docker-compose ps` call, or by using a host browser and see the application.

```bash
 docker-compose ps
           Name                         Command               State                      Ports
------------------------------------------------------------------------------------------------------------------
hydroshare_defaultworker_1   celery worker -A hydroshar ...   Up
hydroshare_dockerworker_1    celery worker -A hydroshar ...   Up
hydroshare_hydroshare_1      /bin/bash init                   Up      0.0.0.0:1338->22/tcp, 0.0.0.0:8000->8000/tcp
hydroshare_postgis_1         /var/lib/postgresql/postgr ...   Up      5432/tcp
hydroshare_rabbitmq_1        /docker-entrypoint.sh rabb ...   Up      25672/tcp, 4369/tcp, 5671/tcp, 5672/tcp
hydroshare_redis_1           /entrypoint.sh redis-server      Up      6379/tcp
hydroshare_solr_1            /bin/bash -c /opt/solr/bin ...   Up      0.0.0.0:32771->8983/tcp
```

Goto URL: **http://192.168.56.102:8000/** (The URL is based on the IP Address issued to the guest by VirtualBox)

Launch PyCharm, and connect it to the **hydroshare** folder that you cloned the hydroshare repository to.

### Create SFTP connection to HydroShare

1. PyCharm Preferences > Build, Execution, Deployment > Deployment
2. Click the **Add Server** icon
	- Name: hydroshare_1338
	- Type: SFTP
	- Click **OK**
3. Connection
	- SFTP host: IP issued to guest (192.168.56.102)
	- Port: 1338
	- Root path: /
	- User name: docker
	- Auth type: Password
	- Password: docker
	- Web server root URL: http://192.168.56.102:8000
	- Test SFTP connection 
4. Mappings
	- Local path: path_to_your_host_hydroshare_repository
	- Deployment path: /home/docker/hydroshare
	- Web path on server: /
5. Excluded Paths
	- Not necessary to change anything here