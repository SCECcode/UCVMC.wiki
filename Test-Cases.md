1. ##Show that querying a model through UCVM returns same material properties as the models standard interface.
At least three of the supported CVM models (CVM-S4, CVM-H, and Cencal) have standard query interface. Users can query these models directly, or through the UCVM interface. We want to show that the UCVM interface returns the same material properties, for a given lat/lon/depth(elev) as the native interface for these models. We will show this by selecting a small set of query points for each model, building the models, querying them through their native interfaces, then querying them through the UCVM interface.

We have selected three test points in southern California, and three in Northern California. We will query these at 10 depths, 3 in top 500m, and then 1k, 5k, 10k, 50k, 75k, and 100k.

The southern California points include:
1. Pt Inside the CVM-S geotechnical region, inside the cvmh high resolution region.
1. Pt inside the CVM-S salton sea geotechincal region, inside the cvh low resolution region
1. Point in region that overlaps all cvm-s4, cvm-h, and low resolution cencal etree.
1. Point at elevation above 2000m.
1. Point outside the define region.

The Northern California points are:
1. Inside the high resolution etree
1. Inside the low resolution etree
1. Point in region that overlaps all cvm-s4, cvm-h, and low resolution cencal etree.
1. Point outside the two defined regions

### Retrieve Values from cencal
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

##Show that each UCVM model returns values within its defined geographical region.

##Show that topography and vs30 values are defined in California area, and are not defined outside that region.

##Show that tiling of models works.
