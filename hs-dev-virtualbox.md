## VirtualBox and the hydrodev VM

The screenshots provided were taken using OS X. Some sections may appear differently on Windows, but the options shown should be the same.

### Install VirtualBox

VirtualBox is used to provide developers' a platform to run a pre-built virtual machine (VM) named hydrodev in their local environment.

Install the latest revision of VirtualBox as outlined for your platform: [https://www.virtualbox.org](https://www.virtualbox.org)

### Download the hydrodev VM

The HydroShare code is meant to be run by developers in a local Linux development environment making use of [Docker](https://docs.docker.com) and [docker-compose](https://docs.docker.com/compose/install/).

A pre-built Lubuntu image has been created for VirtualBox and is available for download here: [hydrodev-lubuntu-MM-DD-YYYY-vbox.ova](http://distribution.hydroshare.org/public_html/). 

- Use the most recent MM-DD-YYY image if there are multiples listed
- This image is updated from time to time, but it is the developer's responsibility to keep the VM in good running order once they've installed it locally.

### Setup and Configure the hydrodev VM

The **hydrodev** VM is distributed as a *VirtualBox Appliance* and can be installed by choosing `File > Import Appliance` from the VirtualBox menu.

- Navigate to the downloaded hydrodev image and select it
- Check the **Reinitialize the MAC address of all network cards** box
- Press **Import**

<img src="https://raw.githubusercontent.com/wiki/hydroshare/hydroshare/images/hs-dev-virtualbox/vb-reinit-mac.png" width="600" style="float:left">
    
- Select the VM from the VirtualBox Manager and press the **Settings** icon

<img src="https://raw.githubusercontent.com/wiki/hydroshare/hydroshare/images/hs-dev-virtualbox/vm-import.png" width="600" style="float:left">


- From the Settings dialogue, check the **Network** configuration
    - Adapter 1: configured for **NAT**
    
    <img src="https://raw.githubusercontent.com/wiki/hydroshare/hydroshare/images/hs-dev-virtualbox/adapter-1.png" width="600" style="float:left">
    
    - Adapter 2: configured for **Host-only Adapter**. (If Host-only Adapter is not an option, refer to [fix missing vboxnet1](http://islandora.ca/content/fixing-missing-vboxnet0))
    
    <img src="https://raw.githubusercontent.com/wiki/hydroshare/hydroshare/images/hs-dev-virtualbox/adapter-2.png" width="600" style="float:left">

- From the VirtualBox manager select **Start** and allow the VM to boot up
    A predefined user named `hydro` with sudo rights has been designated as the default user, and should auto-login on boot.

    - User: **hydro**
    - Password: **hydro**
    
    <img src="https://raw.githubusercontent.com/wiki/hydroshare/hydroshare/images/hs-dev-virtualbox/hydrodev.png" width="600" style="float:left">

- With the VM up, open the **LXTerminal** and check the network connections using `ifconfig`

    <img src="https://raw.githubusercontent.com/wiki/hydroshare/hydroshare/images/hs-dev-virtualbox/ifconfig.png" width="600" style="float:left">
    
### SSH from the host to the guest

**Prerequisite** - You must have an SSH client installed on your local machine to perform the following
- OS X: the built in **Terminal** is capable of this
- Windows: [Git-bash](https://git-for-windows.github.io) has SSH capabilities as does [PowerShell](https://msdn.microsoft.com/en-us/powershell/mt173057.aspx)

- determine IP of the Host-only network **vboxnet0** for the host (In VirutalBox for Windows this is named differently)
	- Launch the terminal from within the guest and get the value of **eth1** using `ifconfig`
	- In this example, it was found **eth1** is set to **192.168.56.102** (It may be something different for you)
		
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

The authenticity of host '192.168.56.102 (192.168.56.102)' can't be established.
ECDSA key fingerprint is SHA256:9zHez/Y2Dbc9bfrcVYeO/JFEQsj1sJC7VhZM/PeSs5k.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '192.168.56.102' (ECDSA) to the list of known hosts.
hydro@192.168.56.102's password:
Welcome to Ubuntu 15.10 (GNU/Linux 4.2.0-22-generic x86_64)
...
```
**NOTE**
- If you've had other VMs that have used the same IP Address, you'll need to clear the entry in known hosts prior to being able to login
- Clear using `$ ssh-keygen -R IP_ADDRESS` from the host, and retry login

Once the local IP of the guest is known, there is no further need to interact with the guest directly if you don't want to. All necessary commands to run HydroShare can be issued from an ssh client logged into the guest.