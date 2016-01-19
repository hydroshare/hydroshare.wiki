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
    
    