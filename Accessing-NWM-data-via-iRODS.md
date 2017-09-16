This guide is designed to get users quickly up-to-speed on using basic iRODS icommands from the linux command line to access Nation Water Model forecasts.  


## Install and Initialize iRODs iCommands
HydroShare maintains a readonly archive of National Water Model forecasts (moving window of ~5 weeks) using an implementation of the iRODs distributed file system.  To access these data, you first need to install the iRODs iCommands, and then initialize them on your system.  Installation instructions for iCommands can be found [here](https://pods.iplantcollaborative.org/wiki/display/DS/Setting+Up+iCommands).

Create the iRODs environment directory and configure it to connect to HydroShare iRODs:  

```
$ cd ~
$ mkdir .irods
$ echo "{
     \"irods_host\": \"nwm.renci.org\",
     \"irods_zone_name\": \"nwmZone\",
     \"irods_port\": 1247,
     \"irods_user_name\": \"nwm-reader\",
     \"irods_home\": \"/nwmZone/home/nwm/data\"
    }" > .irods/irods_environment.json
     
# echo " this is line one
> this is line two
> this is line thre
> rats, spelling is off" > file.txt


```


Initialize iCommands

```
$ iinit
```

Enter your iRODS password when prompted (`nwmreader`). 


## Test the Configuration


Print our current directory  

```
$ ipwd 
```


List the files in iRODs  

```
$ ils
```


Change Directories  

```
$ icd /nwmZone/home/nwm/data/medium_range
  C- /nwmZone/home/nwm/data/analysis_assim
  C- /nwmZone/home/nwm/data/fe_analysis_assim
  C- /nwmZone/home/nwm/data/forcing_analysis_assim
  C- /nwmZone/home/nwm/data/forcing_medium_range
  C- /nwmZone/home/nwm/data/forcing_short_range
  C- /nwmZone/home/nwm/data/long_range
  C- /nwmZone/home/nwm/data/medium_range
  C- /nwmZone/home/nwm/data/short_range
  C- /nwmZone/home/nwm/data/usgs_timeslices
```

Copy a file to your local system  

```
$ iget /nwmZone/home/nwm/data/medium_range/20170806/nwm.t18z.medium_range.channel_rt.f240.conus.nc
```

Verify that the file exists on your local machine  

```
$ ls *.nc
nwm.t18z.medium_range.channel_rt.f240.conus.nc
```

## Inspect NWM data

The NWM forcast results are stored in a multidimensional binary file format call NetCDF.  There are many tools for manipulating and visualizing this file type, below is an example using Python:

```
$ python

>>> import netCDF4 as nc

# load the first NWM outut file into memory
>>> data = nc.Dataset("nwm.t18z.medium_range.channel_rt.f240.conus.nc")

# interrogate dimensions
>>> data.dimensions.keys()
odict_keys(['feature_id', 'time', 'reference_time'])

# look at the variables in the file
>>> variables = data.variables.keys()
>>> for var in variables: 
        print(var)
time
streamflow
nudge
q_lateral
velocity
feature_id
reference_time

```

## Visualize NWM Data

Use ncview (installation [here](http://meteora.ucsd.edu/~pierce/ncview_home_page.html)) to visualize the data we downloaded.

```
$ ncview nwm.t18z.medium_range.channel_rt.f240.conus.nc
```
