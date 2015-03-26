# iRODS Bagit Workflow
The following is the iRODS Bagit Workflow:

1. User creates HydroShare Resource.

2. User uploads file.

3. Django puts the following in the HydroShare iRODS zone in non-zipped format:
```
<GUID>
Contents/
Visualization/
resourcemap.xml
resourcemetadata.xml
```
iRODS maintains an ACL with <GUID> that says
- Bag does not exist



