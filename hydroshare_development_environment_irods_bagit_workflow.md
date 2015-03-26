# HydroShare iRODS Bagit Workflow
HydroShare uses the [Bagit specification](https://github.com/LibraryOfCongress/bagit-python/blob/master/README.md) to the store HydroShare Resources in iRODS. The following is the iRODS Bagit Workflow:

 1 User creates HydroShare Resource

 2 User uploads file

 3 Django puts the following folder and contents associated with a HydroShare Resource in the HydroShare iRODS zone (i.e. in non-zipped format):


```
Contents/
Visualization/
resourcemap.xml
resourcemetadata.xml

```
iRODS maintains an ACL flag that says bag does not exist:

```
iRODS_bag_exists=False

```

 4 User executes one of the following:
  * Snapshot
  * Publish
  * Download Full


5 Microservice on iRODS iCAT Server uses bagit.py to create bagit-formatted folder. This creates a new folder called data/ within the original folder and addes bagit-specific files as follows:
```
data/
bag-info.txt
bagit.txt
manifest-md5.txt
tagmanifest-md5.txt
```
Underneath the hood, the following combination of iRODS and native linux commands are used to accomplish this step:
```
iget -r {<GUID> of HydroShare Resource} some_temp_directory
irm -rf {everything underneath <GUID>-named iRODS directory, but leaving <GUID>-named directory in tact}
irule {name of rule with C microservice that exec's bagit.py on contents of some_temp_directory thus making some_temp_directory bagit-compliant and also forming a .zip bag file}
iput {contents of some_temp_directory in bagit-compliant format back into <GUID>-named directory in iRODS}
iput .zip bag file
```

 6 iRODS then executes microservice that executes bagit.py to put folder into a .zip bag within the HydroShare iRODS zone

 7 iRODS changes the iROSD_bag_extist ACL to say bag now exists and points to it:
```
iRODS_bag_exists=True

```

 8 iRODS follows up on original request



