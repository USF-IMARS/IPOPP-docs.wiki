These terms are subject to change in order to better comply with existing docs, but here is what I'm using for now:

**SPAs** AKA **Station Packages** is a term referring to the collections of **Stations** found in the `~/drl/SPA/` directory. 

An SPA **Station** refers to the individual stations that are found in `~/drl/ncs/stations/` upon installation of a **SPA**. **Stations** are generally placed in the `/station/` directory within a **SPA**.

**Sub-station Programs** AKA **Algorithms*** are programs that can be called from within **Stations'** `.cfgfile` using `InitAlgorithm` to load the **Sub-station program** `installation.xml`. They are formally defined (in xml) in the **SPA**'s `wrapper` directory, with **algorithm** code in the `/algorithm/` directory within the **SPA**.

For a visual summary see `IMARS-docs/IPOPP-station-flow-overview.png`

## SPA Directory Structure 
```
|- README.md (or similar)
|- algorithm (algorithm code)
|    |-- docs
|    |-- run
|        |-- bin
|        |-- data
|        |-- scripts
|        |-- var
|- ancillary
|- ancillary_test
|- station
|     |-- Station1name
|         |--- station.cfgfile
|     |-- Station2name
|         |--- ... (see above)
|     |-- ...
|- wrapper
|     |-- substationProgram1name
|         |--- generic.xml
|         |--- installation.xml
|         |--- run (duplicate)
|     |-- substationProgram2name
|         |--- ... (see above)
|     |-- ...
|     |-- lib (duplicate)
|- NISGSinstall.xml 
|- NISGSinstall.sh (duplicate)
|- testdata
|    |-- input
|        |--- ...
|    |-- output
|        |--- ...
|- testscripts
|    |-- ... 
```


## Station files:
Files defining a station (generally) reside within the `/SPA/my-spa-name/station/` directory. The name of the subdirectory should match the name of the station. Within this directory are the files:

1. `station.cfgfile` - file which defines the behavior of the station 
2. `station.cfgfile.xml` - ???

## Substation Programs:
Within the `/SPA/my-spa-name/wrapper/` directory reside programs that are used by the stations. Files in a program dir are:

1. `generic.xml` - describes algorithm(s?) (like a prototype)
2. `installation.xml` - defines algorithm(s?), specifying their description (usually `generic.xml`) and  executable file(s?).
