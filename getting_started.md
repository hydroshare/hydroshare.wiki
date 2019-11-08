# Setting up Local Developer Environment

The Official Setup is here:

https://docs.google.com/document/d/1_8ClNiIBVSEI3jY4UJKOWrV6uwKilKug-69LoVizezk/edit?ts=5d9e54b8#heading=h.7bjq8wfcap0

----------

LEGACY INFORMATION: (deprecated by above link, preserved for historical record):
the information below is deprecated and not functional in the current local developer setup. Some items may have been carried over, so this information can be a good starting point for troubleshooting and historical settings.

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

---

## Advanced Configuration

### VirtualBox Shared Volume

If you are developing on a Mac, you can share the hydroshare repository from your local host with the hydrodev guest virtual machine.

1. With the VM powered off, set up the share in the hydrodev settings
    - From the VirtualBox Manager choose `Settings` then `Shared Folders`
    - Choose to add a new folder and fill out the dialogue box
    <img src="images/virtualboxsharedfolder.png" width="400">
2. Create a mount directory on the hydrodev virtual machine
    - Start the VM and create an empty hydroshare directory at `/home/hydro`
    
    ```bash
    hydro@hydro-VirtualBox:~$ cd /home/hydro/
    hydro@hydro-VirtualBox:~$ mkdir hydroshare
    ```
3. Add the mount parameters to `/etc/rc.local` 
    - Edit the `/etc/rc.local` file to refect the folder that you want to bind
    
    ```bash
    hydro@hydro-VirtualBox:~$ sudo vim /etc/rc.local
    ```
    
    - The entries take the form of: `mount -t vboxsf -o uid=1000,gid=1000 sharename /path/to/mountpoint`
    
    ```vim
    #!/bin/sh -e
    #
    # rc.local
    #
    # This script is executed at the end of each multiuser runlevel.
    # Make sure that the script will "exit 0" on success or any other
    # value on error.
    #
    # In order to enable or disable this script just change the execution
    # bits.
    #
    # By default this script does nothing.
	
    ### Optional settling time based on user observation
    sleep 10s
	
    ### HydroShare repository
    mount -t vboxsf -o uid=1000,gid=1000 hydroshare /home/hydro/hydroshare
	
    ### PyCharm Debugging directory
    mount -t vboxsf -o uid=1000,gid=1000 pycharm-debug /home/hydro/pycharm-debug
	
    exit 0
    ```
4. Run the `rc.local` script call using sudo

    ```bash
    hydro@hydro-VirtualBox:~$ sudo /etc/rc.local
    ```
    - This script will be executed automatically on subseqent reboots during the start process
    - May want to allow a 10 second sleep to the `rc.local` script prior to the mount call being made to let the state of the VM settle. On occasion this script could be called prior to the system being ready to mount a shared volume.