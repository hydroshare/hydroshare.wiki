## Introduction

This page documents methods for overcoming the file size limit in HydroShare by uploading files to iRods userspace and then attaching them to new or existing resources.

## Create HydroShare Userspace

1. Navigate to HydroShare.com and navigate to your user profile (top right corner of page)
![view-profile](http://i.imgur.com/YrA4b5o.png)
3. Select the edit button (pencil icon in the top right corner of the page)
4. You should see a link to activate your iRODs account.  You will need to provide a password for this account.
<br>
<img src="http://i.imgur.com/EcP2upL.png" width="700">
<br>
5. You can connect to this userspace by navigating to **MyResources**>**Create New**, and logging into iRODs.  If this is your first time logging into iRODs, your userspace will be empty.
<br><br>
<img src="http://i.imgur.com/XkO0DUT.png" width="800">

## Upload a large file to Hydroshare Userspace

The HydroShare userspace is located on an iRods file server that supports high-throughput and parallel data transfer capabilities which enables fast file uploads for large files.  

### 1. Install CyberDuck 

Cyberduck is a libre FTP, SFTP, WebDAV, S3, Backblaze B2, Azure & OpenStack Swift browser for Mac and Windows.  We will use this application connect to the HydroShare userspace to browse and transfer large files.

1. Download and install the [Cyberduck](https://cyberduck.io/?l=en) gui.
2. Download an iRODs template file [here](http://people.renci.org/~danb/FOR_DEMOS/cyberduck/irods.cyberduckprofile)
2. Open this file with a text editor and edit the **Default Hostname** and **Region** values to the following:
```        
<key>Default Hostname</key>
<string>users.hydroshare.org</string>
<key>Region</key>
<string>hydroshareuserZone</string>
```     
3. Next, double click on this file to open it with CyberDuck
4. The window below will appear, just close this without making any changes.
<br>
<img src="http://i.imgur.com/6afdBbR.png" width="400">
<br>
5. Click on the new bookmark, labeled `users.hydroshare.org - IRODS`. Cyberduck will prompt you for your iRods username and password.  
<br>
<img src="http://i.imgur.com/9fYd2La.png" width="800">
<br>
6. Drag a file into this window to upload it to HydroShare  
<br>
<img src="http://i.imgur.com/EdhUxNT.png" width="800">
<br>
7. Navigate back to HydroShare.org and you should see this file in your iRODs userspace.  Now you can add this file to new and existing resources!
<br>
<img src="http://i.imgur.com/imwozIQ.png" width="400">
<br>
