# NISGS Control System

See also docs at `~/drl/ncs/doc`.

## Station files:
Files defining a station (generally) reside within the `/SPA/my-spa-name/station/` directory. The name of the subdirectory should match the name of the station. Within this directory are the files:

1. `station.cfgfile` - file which defines the behavior of the station 
2. `station.cfgfile.xml` - ???

## Substation Programs:
Within the `/SPA/my-spa-name/wrapper/` directory reside programs that are used by the stations. Files in a program dir are:

1. `generic.xml` - describes algorithm(s?) (like a prototype)
2. `installation.xml` - defines algorithm(s?), specifying their description (usually `generic.xml`) and  executable file(s?).

## Commands Not found in the Reference 

### Ncs_copy
(maybe?) Copies an object in the IPOPP JVM from `source` to `copy`.

Examples:
```xml
# imars/img_publisher:
<Ncs_copy copy="imars.{sat}.{sensor}.{product}.mapped.png.OBJ" source="cfg_wild.OBJ"/>

# modisl1db/l1atob:
<!--And put the product object where it belongs-->
<Ncs_log text="Putting reserved object where it belongs"/>
<Ncs_copy copy="drl.{sat}.modis.mxd01.OBJ" source="cfg_wild.OBJ"/>
<!-- Put the reserved product object into "reservedProduct" -->
<!-- (so NCS can find it to fail this job if needed) -->
<Ncs_copy copy="reservedProduct" source="drl.{sat}.modis.mxd01.OBJ"/>
#...
<!-- clean everything up - walk the outputs
     creating new Products, decorating them with Resources,
     and Ancillaries, and Storing them  -->
<Ncs_copy copy="drl.{sat}.modis.mxd021km" source="modis.mxd021km"/>
<Ncs_copy copy="drl.{sat}.modis.mxd02hkm" source="modis.mxd02hkm"/>
<Ncs_copy copy="drl.{sat}.modis.mxd02qkm" source="modis.mxd02qkm"/>
```