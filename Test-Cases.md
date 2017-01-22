* #Show that querying a model through UCVM returns same material properties as the models standard interface.

At least three of the supported CVM models (CVM-S4, CVM-H, and Cencal) have standard query interface. Users can query these models directly, or through the UCVM interface. We want to show that the UCVM interface returns the same material properties, for a given lat/lon/depth(elev) as the native interface for these models. We will show this by selecting a small set of query points for each model, building the models, querying them through their native interfaces, then querying them through the UCVM interface.

We have selected five test points in southern California, and four in Northern California. We will query these at the following depths (0,100,200,500,1k,5k,10k,50k,75k,100k).

The southern California points include:
<pre>
1. Pt Inside the CVM-S geotechnical region, inside the cvmh high resolution region.
2. Pt inside the CVM-S salton sea geotechincal region, inside the cvh low resolution region
3. Point in region that overlaps all cvm-s4, cvm-h, and low resolution cencal etree.
4. Point at elevation above 2000m.
5. Point outside the define region.
</pre>

The Northern California points are:
<pre>
1. Inside the high resolution etree
2. Inside the low resolution etree
3. Point in region that overlaps all cvm-s4, cvm-h, and low resolution cencal etree.
4. Point at elevation above 2000m.
5. Point outside the two defined regions.
</pre>

## Retrieving Values from cencal
We built an executable in the UCVMC/work/model/cencal/examples/query/c to query the cencal models natively.
<pre>
-bash-4.2$ ./cencalvmcquery
usage: cencalvmcquery [-h] -i fileIn -o fileOut -d dbfile
       [-l logfile] [-t queryType] [-r res] [-e dbextfile]
       [-c cacheSize] [-s squashlimit] 

  -i fileIn     File containing list of locations: 'lon lat elev'.
  -o fileOut    Output file with locations and material properties.
  -d dbfile     Etree database file to query.
  -e dbextfile  Etree extended database file to query.
  -t queryType  Type of query {'maxres', 'fixedres', 'waveres'}
  -r res        Resolution for query (not needed for maxres queries
  -c cacheSize  Size of cache in MB to use in query
  -s squashLim  Turn on squashing of topography and set limit
  -h            Display usage and exit.
  -l logfile    Log file for messages.
</pre>

## Retrieving values from CVM-H

## Retrieving values from CVM-S

#Show that each UCVM model returns values within its defined geographical region.

#Show that topography and vs30 values are defined in California area, and are not defined outside that region.

#Show that the effects of model tiling.

#Show impact of query by elevation

#Show that cvmh flags in ucvm.conf change behavior of cvmh queries