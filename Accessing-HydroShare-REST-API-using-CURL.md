For Bash programmers, `curl` is a powerful library that most OS supports. This page illustrates how to interact with hydroshare REST API using curl.

Take an example: An external web app A, registered as both an OAuth client `Aoauth` at https://www.hydroshare.org/o/applications/ and an app resource `Aapp` at http://hydroshare.org . In hydroshare, A is associated with a type of data resource, when a user looks at a data resource of this type, A can be opened by clicking the "Open with" button and selecting app A. The URL of A is configured in the definition of Aapp. On OAuth side, registering Aoauth will return a client id and a client secret. The client secret should never be exposed.

# OAuth authorization
When A is invoked (as a new browser window), it receives some parameter values set by hydroshare, e.g., resource id, name of the hydroshare user who launched this app. A should redirect the web page to the OAuth authorization page with URL pattern like this:

`https://www.hydroshare.org/o/authorize/?response_type=code&client_id=YOUR_CLIENT_ID&state=ENCODED_CALLBACK_APP_URL`

User will see an authorization page and click "Authorize" to proceed. After user confirmation, the web page is redirected back to app A as `CALLBACK_APP_URL&code=abcdefg`. The code is `authorization code` with very short lifetime.

App A uses this code to fetch hydroshare access token which is required to access the REST API:

`curl -X POST --data "grant_type=authorization_code&code=abcdefg&client_id=YOUR_CLIENT_ID&client_secret=YOUR_CLIENT_SECRET&redirect_uri=REAL_WEBAPP_URL" https://www.hydroshare.org/o/token/`

REAL_WEBAPP_URL must be exactly the same string as you register Aoauth. This call will return a json string with several parameters such as access token, renewal token, expire time.

App A can store above properties in its web session. Do NOT store them in DB. The access token is what we need to access REST API.

# REST API access
## userInfo
`curl --header "Authorization: Bearer OAUTH_ACCESSTOKEN" https://www.hydroshare.org/hsapi/userInfo/`

## createResource
`curl -XPOST -F "title=pitremove_logan" -F "resource_type=GenericResource" -F "abstract=pitremove DEM created by TauDEM" -F "keywords=taudem,public" -F file=@/gpfs_scratch/gisolve/dev_jobsub/execpath/5096/1/0/results/output/afel.tif --header "Authorization: Bearer OAUTH_ACCESSTOKEN" https://www.hydroshare.org/hsapi/resource/`

This call returns a resource id.

TODO: I do not know how to create a raster resource. The REST API seems to need more information to create a raster resource. But I couldn't find the request parameter schema.

## scimeta
`curl -L -X GET --header "Authorization: Bearer OAUTH_ACCESSTOKEN" https://www.hydroshare.org/hsapi/scimeta/RES_ID/`

## addResourceFile
`curl -XPOST -F file=@/gpfs_scratch/gisolve/dev_jobsub/execpath/5097/1/0/results/output/a.tif --header "Authorization: Bearer OAUTH_ACCESSTOKEN" https://www.hydroshare.org/hsapi/resource/RES_ID/files/`

## Download resource using the asynchronous API
```bash
#!/bin/bash
ddir=/tmp/hsdata
dataid='8d3496cc15de49ddac07beb98eee46b3'
token='XXXXXXXXXXX'
resurl='https://www.hydroshare.org/hsapi/resource/8d3496cc15de49ddac07beb98eee46b3/'

# Send download request, it may or may not return the zip file
content_type=`curl --silent -w "%{content_type}" -o $ddir/$dataid.zip --create-dirs -L -X GET --header "Authorization: Bearer $token" $resurl`
[[ "$content_type" != "application/json" && "$content_type" != "application/zip" ]] && echo "ERROR: failed to fetch download url $resurl" && exit 1

# check return data type
if [ "$content_type" == "application/json" ]; then
    # extract 'bag_status' and 'task_id' from the json return
    bagstatus="`python $rdir/simplejsonget.py $ddir/$dataid.zip bag_status`" # you can use any json util to extract attr
    taskid=`python $rdir/simplejsonget.py $ddir/$dataid.zip task_id`
    if [ "$bagstatus" == "Not ready" ]; then # call task api to poll status
        taskurl="https://www.hydroshare.org/hsapi/taskstatus/$taskid/"
        status="null"
        maxPolls=1200 # 20min max for waiting
        while [[ $status != "True" && $maxPolls -gt 0 ]]; do
            sleep 5
            curl --silent -o $ddir/.status.json --create-dirs -L -X GET --header "Authorization: Bearer $token" $taskurl
            status=`python $rdir/simplejsonget.py $ddir/.status.json status`
            let "maxPolls-=5"
        done
        [ $status != "True" ] && echo "ERROR: server could not get data ready in time. Task URL: $taskurl" && exit 1
    fi
    echo "[`date`] Data ready. Downloading..." # download it again
    curl --silent -o $ddir/$dataid.zip --create-dirs -L -X GET --header "Authorization: Bearer $token" $resurl
fi
```