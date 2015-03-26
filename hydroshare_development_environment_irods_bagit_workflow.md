# HydroShare iRODS Bagit Workflow
HydroShare uses the [Bagit specification](https://github.com/LibraryOfCongress/bagit-python/blob/master/README.md) to the store HydroShare Resources in iRODS. The following is the iRODS Bagit Workflow:

 1 User creates HydroShare Resource

 2 User uploads file

 3 Django puts the following folder and contents associated with a HydroShare Resource in the HydroShare iRODS zone in bag-compliant (but non-zipped) format:


```
data/
bag-info.txt
bagit.txt
manifest-md5.txt
tagmanifest-md5.txt
data/Contents/
data/Visualization/
data/resourcemap.xml
data/resourcemetadata.xml
```
iRODS maintains an ACL flag that says bag does not exist:

```
iRODS_bag_exists=False
```

 4 User executes one of the following:
  * Snapshot
  * Publish
  * Download Full


5 Additional files are added to bag directory for HydroShare resource on iRODS.  
iRODS updates manifest and checksum with variation of Rule :: LibraryOfCongress :: rulegenerateBagIt.r

 6 iRODS then zips the HydroShare Resource bag directory using ibun:
```
ibun -c irods_path_plus_filename.zip HydroShare_irods_resource
```


 7 iRODS changes the iROSD_bag_extist ACL to say bag now exists and points to it:
```
iRODS_bag_exists=True
```

 8 iRODS follows up on original request

 9 If any change is made by a user to the contents of a HydroShare Resource bag, the following commands are executed:

```
iRODS_bag_exists=False
{User updates file(s) within HydroShare Resource using HydroShare Django that uses iRODS iput}
irods postprocforput is used to update checksums to be bagit-compliant
ibun -c irods_path_plus_filename.zip HydroShare_irods_resource
iRODS_bag_exists=True
```

```