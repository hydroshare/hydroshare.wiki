## Introduction

This page documents methods for overcoming the file size limit in HydroShare by uploading files to iRods userspace and then attaching them to new or existing resources.

## Create HydroShare Userspace

1. Navigate to HydroShare.com and navigate to your user profile (top right corner of page)
![view-profile](http://i.imgur.com/YrA4b5o.png)
3. Select the edit button (pencil icon in the top right corner of the page)
4. You should see a link to activate your iRODs account.  You will need to provide a password for this account.
![irods-setup](http://i.imgur.com/EcP2upL.png)
5. You can connect to this userspace by navigating to **MyResources**>**Create New**  
<img src="http://i.imgur.com/XkO0DUT.png" width="800">



## Upload file to Hydroshare Userspace

The HydroShare userspace is located on an iRods file server that supports high-throughput and parallel data transfer capabilities which enables fast file uploads for large files.  There are two options for uploading large files to this userspace:

### 1. Install CyberDuck 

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
