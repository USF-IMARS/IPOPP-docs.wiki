IPOPP controls the main satellite image processing pipeline.

* IMARS-docs/ipopp_monitors.sh contains a list of important ipopp scripts.

# Tools
## SLS console
* ~/drl/nsls/bin/nsls_console.sh
* Click box on left of error to show details.

## services.sh
* [ stop || start || restart] services
* ~/drl/ncs/configs/default_config.file

## IPOPP Dashboard
* Layout is defined by ~drl/nsls/config/processingMonitor.xml (IMARS layout is @ IMARS-docs/processingMonitor.xml)

# Data
* Default values below can be changed in the IPOPP dataflow config: ~/drl/site.properties
* IPOPP default data output is something like:
    - ~/drl/data/pub/gsfcdata/terra/modis/level1
* IPOPP default Ingest data dir is 
    - ~/drl/data/dsm/nisfes_data
* Old default IPOPP port was 3306 (mysql std), new one: 3666
* can access db using:
    - mysql -P 3666 -u <USERNAME>
* Useful db management scripts are in ~/drl/dsm/database

# Stations
Each Station Directory has these files:
* cfgfile	-	XML-format file describing an NCS station actions,
* lockfile-	lock file to prevent multiple execution of NCS in a station,
* cmdfile	- polled file containing commands controlling station actions,
* logfile - holds log messages if NCS cannot contact NISGS Event Log Server.

# SPAs (Science Processing Algorithms)
* Gmt 
    - program does mercator projection and is old program from U of Hawaii
* SPA python deps for (gmt, imars, seadas, crefl; aka thing1@2017-02-17) are at most:
```
backports.ssl-match-hostname==3.4.0.2
beautifulsoup4==4.4.1
bs4==0.0.1
configobj==4.7.2
decorator==3.4.0
DenyHost==2.9
h5py==2.6.0
iniparse==0.4
IPy==0.75
javapackages==1.0.0
lxml==3.2.1
mysql-connector-python==2.2.0
MySQL-python==1.2.3
nose==1.3.7
numpy==1.11.1
perf==0.1
policycoreutils-default-encoding==0.1
pycurl==7.19.0
pygobject==3.14.0
pygpgme==0.3
pyhdf==0.9.0
pyliblzma==0.5.3
pypng==0.0.18
pyudev==0.15
pyxattr==0.5.1
requests==2.10.0
scipy==0.18.1
seobject==0.1
sepolicy==1.1
six==1.10.0
slip==0.4.0
slip.dbus==0.4.0
urlgrabber==3.10
yum-metadata-parser==1.1.4
```

## Debugging SPAs
* SPA not running? Don't worry, it's probably just failing silently! ;) 
* `drl/ncs/stations/<SPA service name>/jsw/bin/wrapper.sh console` useful for debugging SPAs or `start`ing a particular SPA. 
    - to re-run a failed marker, open markers.sh and delete the failed marker. It should re-run automatically. 
* Failed SPA logs go to drl/ncs/stations/<SPA service name>/FAIL*
* Do not assume that SPAs are independent. Installation of one can affect the others. For instance, installing gbad will break modisl1db.l0l1aqua and you will need to re-copy modisl1db from your original source.

# Troubleshooting
## Errors:
* ERROR 2003 (HY000): Can't connect to MySQL server on 'localhost' (111 "Connection refused")
    - May be caused by corrupted database 
    - Eg from ctrl+c in middle of a restart_ipopp.sh (DONT DO THIS)

## Warnings: 
* IS/retriever “No remote FTP files in dir: ancillary/*
    - This is because nasa recently changed their protocol from http to https. And they did not update their software. Solution in this gist.
    -Could also be that ancillary files are not published yet.
* Cloud filter : Parameter output_file: ~/drl/data/pub/gsfcdata/terra/modis/level2/terra.SST.FILTERED.16047230000.hdf does not exist
    - probably missing python dependency
* "Not the initial granule" - "initial granule" is first file in 30min set of files. This file is used to help process the other files in each 30min chunk.

