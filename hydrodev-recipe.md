# Deprecated

This document is part of the [Hydroshare Developers' Guide](developers-guide).

## hydrodev image "recipe"

Updated: 12/22/2015

The hydrodev virtual machine is created as an .ova VirtualBox image file for use by HydroShare developers. It is preconfigured to coincide with the structure of the hydroshare repository and the defaults defined in `config/hydroshare-config.yaml`.

**VirtualBox**

- Version: 5.0.10
- Link: [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

**Lubuntu 15.10**

Image: [lubuntu-15.10-desktop-amd64.iso](http://cdimage.ubuntu.com/lubuntu/releases/15.10/release/lubuntu-15.10-desktop-amd64.iso)

Admin user

- user: hydro
- pass: hydro

### guest additions

From VirtualBox Menu: **Devices > Insert Guest Additions CD image**

From LXTerminal (for kernel 3.19.0-30-generic):

```bash
sudo su
apt-get install linux-headers-$(uname -r) build-essential
cd /media/hydro/VBOXADDITIONS_X.X.X_XXXXXX/
./VBoxLinuxAdditions.run
exit
```

### ssh

```bash
sudo apt-get install openssh-client openssh-server
sudo /etc/init.d/ssh restart
```

### git

```bash
sudo apt-get install git
```

### curl

```bash
sudo apt-get install curl
```

### expect

```bash
sudo apt-get install expect
```

### vim

```bash
sudo apt-get install vim-gtk
```

### docker

link: [https://docs.docker.com/installation/ubuntulinux/](https://docs.docker.com/installation/ubuntulinux/)

At the time of writing this version = 1.9.1

```bash
sudo apt-key adv --keyserver hkp://pgp.mit.edu:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
sudo vim /etc/apt/sources.list.d/docker.list
	--- Add the following
	# Ubuntu Wily
	deb https://apt.dockerproject.org/repo ubuntu-wily main
	---
sudo apt-get update
sudo apt-get purge lxc-docker*
sudo apt-cache policy docker-engine
sudo apt-get install linux-image-extra-$(uname -r)
sudo apt-get install docker-engine
	--- Add user to docker group
sudo usermod -aG docker hydro
sudo systemctl enable docker
sudo systemctl restart docker
```
Need to logout/login for changes to take effect

### docker-compose

link: [https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/)

At the time of writing this version = 1.5.2

As `root`

```bash
curl -L https://github.com/docker/compose/releases/download/1.5.2/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```
### java

link: [http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html)

```bash
sudo apt-get purge openjdk*
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install -y oracle-java8-installer
```
### vboxsf group

Add hydro user to vboxsf group for sharing folders from the host

```bash
sudo usermod -aG vboxsf hydro
```

### rc.local

Update the `/etc/rc.local` file to include optional external volume mounts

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


### Prepare for distribution

Perform final update as root

```bash
# apt-get update
# apt-get upgrade
```

Clear Bash history from each user recursively

```bash
# cat /dev/null > ~/.bash_history && history -c && exit
```