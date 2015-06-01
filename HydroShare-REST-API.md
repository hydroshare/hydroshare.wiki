# HydroShare REST API

Contents:
- [Design document](#design-document)
- [Implemented REST end points](#implemented-rest-end-points)
- [Python client library](#python-client-library)

## Design document
The original design document for the REST API can be found [here](/hydroshare/hydroshare/blob/master/docs/DesignDocs/API/index.md). Note that the API implementation differs from the specification in several ways.  Firstly, the entire API has not yet been implemented.  Secondly, some minor details of the implementation differ from the specification for practical reasons (e.g. ease implementation given the current state of HydroShare).  Therefore, the [implemented REST end points](#implemented-rest-end-points) should be used as authoritative documentation.

## Implemented REST end points

- [getResourceTypes](http://dev.hydroshare.org/hsapi/resourceTypes/)
- [getResourceList](http://dev.hydroshare.org/hsapi/resourceList/)
- getSystemMetadata: http://dev.hydroshare.org/hsapi/sysmeta/RESOURCE_ID/
  - Return essential system metadata for a resource
- 

## Python client library