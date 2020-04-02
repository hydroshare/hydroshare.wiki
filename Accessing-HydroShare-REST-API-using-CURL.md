For Bash programmers, `curl` is a powerful library that most OS supports. This page illustrates how to interact with hydroshare REST API using curl.

Take an example: An external web app A, registered as both an OAuth client `Aoauth` at https://www.hydroshare.org/o/applications/ and an app resource `Aapp` at http://hydroshare.org . In hydroshare, A is associated with a type of data resource, when a user looks at a data resource of this type, A can be opened by clicking the "Open with" button and selecting app A. The URL of A is configured in the definition of Aapp. On OAuth side, registering Aoauth will return a client id and a client secret. The client secret should never be exposed.

# Developing HS OAuth-enabled web app
The HS OAuth feature is particularly useful for developing external HydroShare web applications, which follows this pipeline (terminology: parameters specified with `$` prefix means it is a variable):
* Create a web app resource on http://HydroShare.org . The most important part is to specify a redirect URL to your web app URL. For example, `https://gwdev8.cigi.illinois.edu/home/oauth/redirect.php?app=taudem&res_id=${HS_RES_ID}&usr=${HS_USR_NAME}&src=hs` points to the TauDEM HS app at NCSA. The `$` sign here means it is a variable whose value is populated by HS before actually redirecting the user to this URL. When you develop a HS-enabled web app, you often specify a redirect page for OAuth purpose. The configuration of the example URL as a HS web app means that once a user clicks this app in HS, pop up a browser window that points to `https://gwdev8.cigi.illinois.edu/home/oauth/redirect.php?app=taudem`, which understands which HS resource this app is associated with (`${HS_RES_ID}`), which HS user invoked the app (`${HS_USR_NAME}`), and some other URL parameter values you can set by yourself for your own use in the redirect URL. 
* Register your web app at https://www.hydroshare.org/o/applications/ if you want to auth HS users using OAuth 2.0. A common config selects client type to be `confidential`, authorization grant type to be `authorization code`. It is very **important** that you specify the same URL part in the redirect URIs part (only the URL part, you can ignore the URL parameter part). The registration step, if successful, gives you `client_id` and `client_secret` which you will need next.
* Write your OAuth web page which redirects user to the OAuth page of HS. You need to refer to [HS REST API](https://github.com/hydroshare/hydroshare/wiki/HydroShare-REST-API) on how to do it. Basically, the following steps occur in this order:
*  * From your web page, you need to redirect the user back to [HS OAuth page](https://www.hydroshare.org/o/authorize/) for she/he to agree to authorize the web app to access HS on her/his behalf. You need to pass a redirect URL on your web site to the HS OAuth page so that it knows how to come back after the user approves the authorization. The `HTTP GET` call to HS OAuth page requires the following parameters: `response_type=code`, `client_id=$client_id`, `redirect_uri=$your_redirect_page_url`. After you get a response from HS OAuth page, you get three return variables `state`, `code`, and `error`. The `state` part is a JSON string with these parameters: `src` (your app url), `usr` (HS user id), `app` (your app name). 
*  * If no `error`, then take the `code` part. The `$code` is a temporary code needed to retrieve a HS access token. The HS access token can then be used to access HS resources on user's behalf. To get the access token, call HS's token service endpoint https://www.hydroshare.org/o/token/ . The parameters that go with this HTTP POST call include `grant_type=authorization_code`, `code=$code` (the temp code mentioned earlier), `client_id=$client_id`, `client_secret=$client_secret`, `redirect_uri=$your_redirect_page_url`. 
*  * The call, if successful, returns the following parameters in JSON format: `access_token`, `token_type`, `expires_in` (num seconds to expiration), `refresh_token`, `scope`. You might want to store HS user id and access token in a cookie session so that you don't need to ask user to approve OAuth again and again when the web app is invoked by the same user for multiple times.
*  * Now that you get the access token, you can redirect to the actual web app page you want user to access. You can pass the token as a URL parameter when calling the web app.

# OAuth authorization
When A is invoked (as a new browser window), it receives some parameter values set by hydroshare, e.g., resource id, name of the hydroshare user who launched this app. A should redirect the web page to the OAuth authorization page with URL pattern like this:

`https://www.hydroshare.org/o/authorize/?response_type=code&client_id=YOUR_CLIENT_ID&state=ENCODED_CALLBACK_APP_URL`

User will see an authorization page and click "Authorize" to proceed. After user confirmation, the web page is redirected back to app A as `CALLBACK_APP_URL&code=abcdefg`. The code is `authorization code` with very short lifetime.

App A uses this code to fetch hydroshare access token which is required to access the REST API:

`curl -X POST --data "grant_type=authorization_code&code=abcdefg&client_id=YOUR_CLIENT_ID&client_secret=YOUR_CLIENT_SECRET&redirect_uri=REAL_WEBAPP_URL" https://www.hydroshare.org/o/token/`

REAL_WEBAPP_URL must be exactly the same string as you register Aoauth. This call will return a json string with several parameters such as access token, renewal token, expire time.

App A can store above properties in its web session. Do NOT store them in DB. The access token is what we need to access REST API.

# Group Authentication
You may limit access to your web app to vetted members of a HydroShare group. When a group is authorized with your app, it provides a "whitelist," granting access to all group members. In this manner, you can moderate access if you have limited resources, if the app should not be available to all HydroShare users, or to prevent abuse of your system.

To implement group authentication, register an application following the instructions above. Identify the HydroShare group to authorize (you may need to create a group and add trusted users). On the url of the group landing page, note the group id in the last path parameter (e.g., for https://www.hydroshare.org/group/83, the group id would be 83).  

Now replace the Oauth url: 

`https://www.hydroshare.org/o/authorize/?response_type=code&client_id=YOUR_CLIENT_ID&state=ENCODED_CALLBACK_APP_URL`

with the url below, replacing GROUP_ID with the id of the group you created.

`https://www.hydroshare.org/o/groupauthorize/GROUP_ID?response_type=code&client_id=YOUR_CLIENT_ID&state=ENCODED_CALLBACK_APP_URL`

Once the group authorization is added, when a user authenticates within the webapp, HydroShare will check whether the user belongs to the group. If so, the authentication will complete as before. If the user does not belong to the group, they will be redirected to the group home page, where they may request to join. Visit the Group help pages to learn how to manage a group. https://help.hydroshare.org/participation-and-collaboration/group-membership/

# REST API access
## userInfo
`curl --header "Authorization: Bearer OAUTH_ACCESSTOKEN" https://www.hydroshare.org/hsapi/userInfo/`

## createResource
`curl -XPOST -F "title=pitremove_logan" -F "resource_type=GenericResource" -F "abstract=pitremove DEM created by TauDEM" -F "keywords=taudem,public" -F file=@/gpfs_scratch/gisolve/dev_jobsub/execpath/5096/1/0/results/output/afel.tif --header "Authorization: Bearer OAUTH_ACCESSTOKEN" https://www.hydroshare.org/hsapi/resource/`

This call returns a resource id.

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