# HydroShare REST API

**Note: This documentation is deprecated in favor of the [interactive Swagger-basedAPI documentation](https://www.hydroshare.org/hsapi/#/hsapi).**

Contents:
- [Design document](#design-document)
- [Implemented REST end points](#implemented-rest-end-points)
- [Python client library](#python-client-library)
- [Accessing REST API using CURL](Accessing-HydroShare-REST-API-using-CURL)
- [OAuth 2.0 support](#oauth-20-support)

## Design document
The original design document for the REST API can be found [here](/hydroshare/hydroshare/blob/master/docs/DesignDocs/API/index.md). Note that the API implementation differs from the specification in several ways.  Firstly, the entire API has not yet been implemented.  Secondly, some minor details of the implementation differ from the specification for practical reasons (e.g. ease implementation given the current state of HydroShare).  Therefore, the [implemented REST end points](#implemented-rest-end-points) should be used as authoritative documentation.

## Implemented REST end points
The following REST end points are currently supported by HydroShare:

- getResourceTypes: GET http://www.hydroshare.org/hsapi/resource/types/
- getResourceList: GET http://www.hydroshare.org/hsapi/resource/
  - Supported filters:
    - creator (HydroShare user ID)
    - owner (HydroShare user ID)
    - user (HydroShare user ID)
    - group (HydroShare group ID)
    - type (HydroShare resource type)
    - from_date (created since date)
    - to_date (created after date)
- getSystemMetadata: GET http://www.hydroshare.org/hsapi/sysmeta/RESOURCE_ID/
  - Return essential system metadata for a resource
- getScienceMetadata: GET http://www.hydroshare.org/hsapi/scimeta/RESOURCE_ID/
  - Return XML+RDF serialization of science metadata for a resource
- getResource: GET http://www.hydroshare.org/hsapi/resource/RESOURCE_ID/
  - Get zipped BagIt archive representation of a resource
- createResource: POST http://www.hydroshare.org/hsapi/resource/
- deleteResource: DELETE http://www.hydroshare.org/hsapi/resource/RESOURCE_ID/
- setAcccessRules: PUT http://www.hydroshare.org/hsapi/resource/accessRules/RESOURCE_ID/
  - Supported rules:
    - public=true|false
- addResourceFile: POST http://www.hydroshare.org/hsapi/resource/RESOURCE_ID/files/
- getResourceFile: GET http://www.hydroshare.org/hsapi/resource/RESOURCE_ID/files/FILENAME
- getResourceFileList: GET http://www.hydroshare.org/hsapi/resource/RESOURCE_ID/files/
- deleteResourceFile: DELETE http://www.hydroshare.org/hsapi/resource/RESOURCE_ID/files/FILENAME
- getUserInfo: GET http://www.hydroshare.org/hsapi/userInfo/

HydroShare currently supports the following resource types (internal system names in parentheses):
- Composite (CompositeResource)
- Generic (GenericResource)
- Geographic Raster (RasterResource)
- HIS References Time Series (RefTimeSeriesResource)
- Time Series (TimeSeriesResource)
- Multidimentional (NetCDF) (NetcdfResource)
- Model Program (ModelProgramResource)
- Model Instance (ModelInstanceResource)
- Web App (ToolResource)
- SWAT Model Instance (SWATModelInstanceResource)
- Geographic Feature (ESRI Shapefiles) (GeographicFeatureResource)
- Script (ScriptResource)

## Python client library
Installation and usage instructions for the Python client library can be found [here](https://github.com/hydroshare/hs_restclient).

## OAuth 2.0 support

The HydroShare REST API supports OAuth 2.0, which allows third-party applications to securely perform actions on behalf of HydroShare users.  Application authors wishing to use OAuth with HydroShare must first register their application [here](https://www.hydroshare.org/o/applications/).  Make sure you select the following options when you register your application: 

    Client type: Confidential
    Authorization grant type: Authorization code 

You will also have to supply a redirect URL, which HydroShare will use to return an authorization code back to your application.  When you register your application, HydroShare will assign you a _client ID_ and a _client secret_.  You will need these to configure your OAuth 2.0 client.

> Note: the web server that hosts the redirect URL must be configured to use HTTPS

To integrate your application with HydroShare's OAuth 2.0 implementation, you will need to configure two URLs, the authorization URL, and the access token URL.  Your application makes a request to the authorization URL to identify itself as a valid OAuth client to HydroShare.  Once your client receives an authorization code, it can then make a request to the access token URL to obtain an access token.  Once the access token has been obtained, your application is then able to make REST API requests on behalf of a user.  Use the following URLs:

    Authorization URL: https://www.hydroshare.org/o/authorize/
    Access token URL: https://www.hydroshare.org/o/token/

To learn more about OAuth 2.0, please refer to [RFC 6749](https://tools.ietf.org/html/rfc6749).

Once you receive a valid access token for a user, you can query the userInfo API end point to learn about the user.  For example:

```
GET /hsapi/userInfo/

HTTP 200 OK
Content-Type: application/json
Vary: Accept
Allow: GET, HEAD, OPTIONS

{
    "username": "some_user_name",
    "first_name": "First",
    "last_name": "Last",
    "email": "some_user@domain.edu"
}
```