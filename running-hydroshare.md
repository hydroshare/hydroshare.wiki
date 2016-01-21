This document is part of the [Hydroshare Developers' Guide](developers-guide).

## Running HydroShare with the hsctl script

The hydroshare code is configured with the assumption that the developer is using the **hydrodev** VM and will be operating as user **hydro** from the `/home/hydro` directory.

A new installation would first require the cloning of the hydroshare repository as described in [VirtualBox Shared Folders](virtualbox-shared-folders). You do not need to repeat this step, but it appears here for reference.

```bash
$ git clone https://github.com/hydroshare/hydroshare.git
Cloning into 'hydroshare'...
remote: Counting objects: 15029, done.
remote: Compressing objects: 100% (169/169), done.
remote: Total 15029 (delta 76), reused 0 (delta 0), pack-reused 14856
Receiving objects: 100% (15029/15029), 50.64 MiB | 27.23 MiB/s, done.
Resolving deltas: 100% (10077/10077), done.
Checking connectivity... done.
$ cd hydroshare/
```

The developer should base any new work they do from a copy of the updated **develop** branch. Typically new branches will be named  using a prefix that corresponds to a [Github issue](https://github.com/hydroshare/hydroshare/issues) which the new branch will addresss. In this example, we use issue #123 as reference.

```bash
$ git checkout develop
Branch develop set up to track remote branch develop from origin.
Switched to a new branch 'develop'
$ git fetch origin
$ git pull
$ git checkout -b 123-my-development-branch
Switched to a new branch '123-my-development-branch'
```

At this point the developer could deploy the base hydroshare code in hydrodev using the `hsctl` script. Assuming the user is logged into a terminal session as user **hydro**, they could deploy a new build of the hydroshare code with a clean database as follows.

```bash
hydro@hydro-VirtualBox:~/hydroshare$ cd /home/hydro/hydroshare
hydro@hydro-VirtualBox:~/hydroshare$ ./hsctl rebuild --db
...
Operations to perform:
  Synchronize unmigrated apps: debug_toolbar, galleries, irods_browser_app, accounts, conf, rest_framework, forms, gis, generic, boot, comments, blog, jquery_ui, crispy_forms, core, hs_metrics, filebrowser_safe, sitemaps, pages, mobile, autocomplete_light, djcelery, widget_tweaks, django_extensions
  Apply all migrations: redirects, ref_ts, sessions, admin, hs_swat_modelinstance, hs_model_program, sites, auth, hs_geo_raster_resource, theme, contenttypes, hs_tools_resource, ga_resources, hs_app_netCDF, hs_core, django_docker_processes, ga_ows, django_irods, hs_modelinstance, hs_app_timeseries
Synchronizing apps without migrations:
  Creating tables...
  Installing custom SQL...
  Installing indexes...
Running migrations:
  No migrations to apply.
```

When the build is finished (aproximately 5 minutes) the developer would be able to access the running hydroshare site at [http://localhost:8000/](http://localhost:8000/) on the guest. The application can also be viewed from the host using [http://IP_ADDR_FOR_vboxnet0:8000/](http://IP_ADDR_FOR_vboxnet0:8000/) as described in [VirtualBox and the hydrodev VM](virtualbox-and-the-hydrodev-vm)

A single administrative user is included with the django deployment of HydroShare.

- username: **admin**
- password: **default**

### hsctl

The supplied HydroShare Control script named `hsctl` has been created to provide the most common deployment methods that a developer would use.

```bash
hydro@hydro-VirtualBox:~/hydroshare$ ./hsctl --help
*** HydroShare Control script ***
usage: ./hsctl loaddb          # loads database specified in hydroshare-config.yaml into running container
usage: ./hsctl managepy [args] # use the arguments in a manage.py [args] call from the hydroshare container
usage: ./hsctl maint_off       # removes maintenance page (only if USE_NGINX = true)
usage: ./hsctl maint_on        # displays maintenance page (only if USE_NGINX = true)
usage: ./hsctl rebuild         # deletes hydroshare container contents only and deploys using exsiting database
usage: ./hsctl rebuild --db    # deletes all database and container contents and deploys from scratch
usage: ./hsctl rebuild_index   # rebuild solr index in a non-interactive way
usage: ./hsctl reset_all       # remove all data, containers and images that were previously deployed
usage: ./hsctl restart         # restarts the hydroshare container without rebuilding
usage: ./hsctl start           # attempts to start all containers
usage: ./hsctl stop            # stops all running containers
usage: ./hsctl update_index    # update solr index in a non-interactive way to be run as a cron job
```

Functionality

- **loaddb:** Deletes existing database and reloads the database specified in the `hydroshare-config.yaml` file.
- **managepy [args]** Executes a `python manage.py [args]` call on the running hydroshare container.
- **maint_off** Removes the maintenance page from view (only if NGINX is being used).
- **maint_on** Displays the maintenance page in the browser (only if NGINX is being used).
- **rebuild:** Stops, removes and deletes only the hydroshare docker containers and images while retaining the database contents on the subsequent build as defined in the `hydroshare-config.yaml` file
- **rebuild --db:** Fully stops, removes and deletes any prior hydroshare docker containers, images and database contents prior to installing a clean copy of the hydroshare codebase as defined in the `hydroshare-config.yaml` file.
- **rebuild_index** Rebuilds the solr/haystack index in a non-interactive way.
- **reset_all** Attempts to remove all data, containers and images that were previously deployed.
- **restart:** Restarts the django server only (and nginx if applicable).
- **start:** Starts all containers as defined in the `docker-compose.yml` file (and nginx if applicable).
- **stop:** Stops all containers as defined in the `docker-compose.yml` file.
- **update_index** Updates the solr/haystack index in a non-interactive way.

### hydroshare-config.yaml

Located at `config/hydroshare-config.yaml` this file defines the local development environment and how the application should be run.

```yaml
### Local Configuration Variables ###
HS_PATH: /home/hydro/hydroshare
HOST_SSL_DIR: /home/hydro/hs-certs
HS_DATABASE: pg.development.sql
HS_LOG_FILES: /home/hydro/hydroshare/log

### Deployment Options ###
USE_NGINX: false
USE_SSL: false

### nginx Configuration Variables ###
FQDN_OR_IP: localhost
NGINX_DIR: /home/hydro/hydroshare/nginx

### SSL Configuration Variables ###
SSL_CERT_DIR: /home/hydro/hydroshare/nginx/cert-files
SSL_CERT_FILE: hydrodev-vb.example.org.cert
SSL_KEY_FILE: hydrodev-vb.example.org.key

### REQUIRES BLANK LINE AFTER LAST VARIABLE DEFINITION ###
```

Meaning of each entry:

**Local Configuration Variables**

- HS_PATH: Location of the hydroshare repository in development environment (default is `/home/hydro/hydroshare`).
- HOST_SSL_DIR: Location of SSL certificate files in the local environment (default is `/home/hydro/hs-certs`).
- HS_DATABASE: Which database to use for **rebuild --db** or **loaddb** calls (default is `pg.development.sql`).
- HS_LOG_FILES: Location where log files should be saved to (default is `/home/hydro/hydroshare/log`).

**Deployment Options**

- USE_NGINX: Use ngninx server to serve hydroshare files **true** or **false** (default is `false`)
- USE_SSL: Use SSL certificates to serve hydroshare application **true** or **false** (default is `false`)

**nginx Configuration Variables**

- FQDN_OR_IP: Fully Qualified Domain Name or IP Address of where the hydroshare application is served at (default is `localhost`)
- NGINX_DIR: Location of the nginx directory in development environment (default is `/home/hydro/hydroshare/nginx`)

**SSL Configuration Variables**

- SSL_CERT_DIR: Location of the self generated SSL certificate files directory in development environment (default is `/home/hydro/hydroshare/nginx/cert-files`)
- SSL_CERT_FILE: SSL cert file name (default is `hydrodev-vb.example.org.cert`)
- SSL_KEY_FILE: SSL key file name (default is `hydrodev-vb.example.org.key`)
