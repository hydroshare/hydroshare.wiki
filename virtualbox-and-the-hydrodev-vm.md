# DEPRECATED
The use of virtualbox for hydroshare development has been deprecated in favor of using docker on your OS of choice.  Refer to getting started documentation in hydroshare's [README](https://github.com/hydroshare/hydroshare/blob/develop/README.md#install) for instructions to get started


This document is part of the [Hydroshare Developers' Guide](developers-guide).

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
    
    - Adapter 2: configured for **Host-only Adapter**. (If Host-only Adapter is not an option, refer to [fix missing vboxnet0](http://islandora.ca/content/fixing-missing-vboxnet0))
    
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

Determine IP of the Host-only network **vboxnet0** for the host (In VirutalBox for Windows this is named differently)
- Launch the terminal from within the guest and get the value of **eth1** using `ifconfig`
- In this example, it was found **eth1** is set to **192.168.56.102** (It may be something different for you)
		
```bash
hydro@hydro-VirtualBox:~$ ifconfig
docker0   Link encap:Ethernet  HWaddr 02:42:73:bb:8c:a0  
          inet addr:172.17.0.1  Bcast:0.0.0.0  Mask:255.255.0.0
          UP BROADCAST MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

eth0      Link encap:Ethernet  HWaddr 08:00:27:fe:94:af  
          inet addr:10.0.2.15  Bcast:10.0.2.255  Mask:255.255.255.0
          inet6 addr: fe80::a00:27ff:fefe:94af/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:40 errors:0 dropped:0 overruns:0 frame:0
          TX packets:47 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:8246 (8.2 KB)  TX bytes:4298 (4.2 KB)

eth1      Link encap:Ethernet  HWaddr 08:00:27:52:e2:50  
          inet addr:192.168.56.102  Bcast:192.168.56.255  Mask:255.255.255.0
          inet6 addr: fe80::a00:27ff:fe52:e250/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:8 errors:0 dropped:0 overruns:0 frame:0
          TX packets:9 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:2296 (2.2 KB)  TX bytes:1246 (1.2 KB)

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:158 errors:0 dropped:0 overruns:0 frame:0
          TX packets:158 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:16275 (16.2 KB)  TX bytes:16275 (16.2 KB)
```
	
Using the value found for **eth1**, ssh from the host to the guest (password is **hydro**)

```bash
$ ssh hydro@192.168.56.102

The authenticity of host '192.168.56.102 (192.168.56.102)' can't be established.
ECDSA key fingerprint is SHA256:9zHez/Y2Dbc9bfrcVYeO/JFEQsj1sJC7VhZM/PeSs5k.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '192.168.56.102' (ECDSA) to the list of known hosts.
hydro@192.168.56.102's password:
Welcome to Ubuntu 15.10 (GNU/Linux 4.2.0-22-generic x86_64)
...
hydro@hydro-VirtualBox:~$
```
**NOTE**
- If you've had other VMs that have used the same IP Address, you'll need to clear the entry in known hosts prior to being able to login
- Clear using `$ ssh-keygen -R IP_ADDRESS` from the host, and retry login

Once the local IP of the guest is known, there is no further need to interact with the guest directly if you don't want to. All necessary commands to run HydroShare can be issued from an ssh client logged into the guest.