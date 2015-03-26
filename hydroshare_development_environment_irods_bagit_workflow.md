# iRODS Bagit Workflow
The following is the iRODS Bagit Workflow:

1. User creates HydroShare Resource

2. User uploads file

3. Django puts the following in the HydroShare iRODS zone in non-zipped format:
```
<GUID>
Contents/
Visualization/
resourcemap.xml
resourcemetadata.xml
```
  iRODS maintains an ACL with <GUID> that says
```
  * Bag does not exist
```

4. User executes one of the following:
  * Snapshot
  * Publish
  * Download Full

5. Process on iRODS Resource Server creates unzipped bagit-formatted folder

6. iRODS then executes microservice that executes bagit.py to put folder into a bag within the HydroShare iRODS zone

7. iRODS changes ACL to say bag exists and points to it

8. iRODS follows up on original request.



