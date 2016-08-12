## Introduction

This page documents methods for overcoming the filesize limit in HydroShare by uploading files to iRods userspace and then attaching them to new or existing resources.

## Create HydroShare Userspace

1. Navigate to HydroShare.com
2. View your profile
3. Select the edit button (pencil icon in the top right corner of the page)
4. Activate your iRODS user account

## Upload file to Hydroshare Userspace

The HydroShare userspace is located on an iRods file server that supports high-throughput and parallel data transfer capabilities which enables fast file uploads for large files.  There are two options for uploading large files to this userspace:

1. [Cyberduck](#cyberduck)
2. [iCommands](#icommands) (incomplete)

<a name="cyberduck"/>
### CyberDuck 

Cyberduck is a libre FTP, SFTP, WebDAV, S3, Backblaze B2, Azure & OpenStack Swift browser for Mac and Windows.  We will use this application connect to the HydroShare userspace to browse and transfer large files.

1. Download and install the [Cyberduck](https://cyberduck.io/?l=en) gui.
2. Download an iRODs template file [here](http://people.renci.org/~danb/FOR_DEMOS/cyberduck/irods.cyberduckprofile)
2. Open this file and edit the **Default Hostname** and **Region** values to the following:
```        
<key>Default Hostname</key>
<string>users.hydroshare.org</string>
<key>Region</key>
<string>hydroshareuserZone</string>
```     
3. Open this file by simply double clicking on it.
4. 
4. Cyberduck will prompt you for your iRods username and password
5. You should now see a bookmark, which can be opened by double clicking on it.
6. Drag a large file into this window to upload it to HydroShare 

<a name="icommands"/>
### iCommands (OSX)  (incomplete)

1. Download and install [FUSE](https://osxfuse.github.io/) for OSX  

        $ brew install osxfuse

2. Install required libraries

        $ brew tap homebrew/dupes
        $ brew install autoconf automake curl wget libiconv help2man libtool mysql openssl pcre pkg-config shtool zlib bzip2 libxml2

2. Clone the irods source code

        git clone https://github.com/irods/irods.git

3. Build icommands 

        $ cd irods
        $ ./packaging/build.sh --run-in-place --ignore-prereqs icommands

