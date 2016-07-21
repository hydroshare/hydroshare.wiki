## Introduction

This page documents methods for overcoming the filesize limit in HydroShare by uploading files to iRods userspace and then attaching them to new or existing resources.

## Create HydroShare Userspace

**todo**

## Upload file to Hydroshare Userspace

The HydroShare userspace is located on an iRods file server that supports high-throughput and parallel data transfer capabilities which enables fast file uploads for large files.  There are two options for uploading large files to this userspace:

1. Cyberduck
2. iCommands


### Option 1: CyberDuck Gui  <img src="https://media.cyberduck.io/img/cyberduck-icon-384.png" width="30" height="30" />

Cyberduck is a libre FTP, SFTP, WebDAV, S3, Backblaze B2, Azure & OpenStack Swift browser for Mac and Windows.  We will use this application connect to the HydroShare userspace to browse and transfer large files.

1. Download and install the [Cyberduck](https://cyberduck.io/?l=en) gui.