# HydroShare iRODS Bagit Workflow
HydroShare uses the [Bagit specification](https://github.com/LibraryOfCongress/bagit-python/blob/master/README.md) to the store HydroShare Resources in iRODS. The following is the iRODS Bagit Workflow:

 1 User creates HydroShare Resource

 2 User uploads file

 3 Django puts the following folder and contents associated with a HydroShare Resource in the HydroShare iRODS zone in bag-compliant (but non-zipped) format.  The 4 top level bag files are derived using Rule :: LibraryOfCongress :: rulegenerateBagIt.r:


```
bag-info.txt
bagit.txt
manifest-md5.txt
tagmanifest-md5.txt
data/Contents/
data/Visualization/
data/resourcemap.xml
data/resourcemetadata.xml
```
iRODS maintains an ACL flag that holds the name of the current bag:

```
iRODS_current_bag=NULL
```

 4 User executes one of the following that requires a bag:
  * Snapshot
  * Publish
  * Download Full


 6 iRODS then zips the HydroShare Resource bag directory using ibun if necessary:
```
if iRODS_current_bag=NULL  # Create zip file if one does not exist.
  ibun -c irods_path_plus_filename.zip HydroShare_irods_resource
```


 7 iRODS changes the iRODS_current_bag ACL to the name of the current bag:
```
iRODS_current_bag=Bagzip_<date>.zip
```

 8 iRODS follows up on original request.  If the user command that created the zipped bag was a snapshot request tag the bag with an ACL zipbag_retain=true  

 9 If any change is made by a user to the contents of a HydroShare Resource bag, the following commands are executed:

```
iRODS_current_bag=NULL
{User updates file(s) within HydroShare Resource using HydroShare Django that uses iRODS iput}
irods postprocforput is used to update checksums to be bagit-compliant

```
  9 If at any time there are more that two zipped bags without zipbag_retain=true, delete the older ones.  This retains one level of backup plus snapshots that a user may make.
```