#Show that querying a model through UCVM returns same material properties as the models standard interface.

At least three of the supported CVM models (CVM-S4, CVM-H, and Cencal) have standard query interface. Users can query these models directly, or through the UCVM interface. We want to show that the UCVM interface returns the same material properties, for a given lat/lon/depth(elev) as the native interface for these models. We will show this by selecting a small set of query points for each model, building the models, querying them through their native interfaces, then querying them through the UCVM interface.

We have selected five test points in southern California, and four in Northern California. We will query these at the following depths (0,100,200,500,1k,5k,10k,50k,75k,100k).

The southern California points include:
<pre>
1. Pt Inside the CVM-S geotechnical region, inside the cvmh high resolution region.
2. Pt inside the CVM-S Salton sea geotech region, inside the cvmh low resolution region
3. Point in region that overlaps all cvm-s4, cvm-h, and low resolution cencal etree.
4. Point at elevation above 2000m.
5. Point outside the defined regions.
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
We query the CVM-H using the vx and vx_lite which are found in the installation_directory/model/cvmh1510/bin/. To use these, user must provide a path to the CVM-H data files. This provides only a query by elevation.

## Retrieving values from CVM-S4
We query the CVM-S model using the cvms_bin which is found in the installation_directory/model/cvms/src/cvms_bin. This provide only a query by depth

## Retrieving values from CVM-S4.26 (aka cvms5)
The CVM-S4.26 model was provided as data files, without its own query interface. UCVM provides a query interface for this model, that includes interpolation for points between the meshes points on which the tomography models is defined.

## Retrieving values from CVM-S4.26.M01 (aka cvmsi)
A native interface CVM-S4.26.M01 is provided in cvms426/bin

<pre>
scecadms-MacBook-Pro-2:bin maechlin$ ./cvmsi_query -h

     cvmsi_query - (c) SCEC
Extract velocities from SCEC CVM-SI. Accepts
geographic coordinates coordinates in lon,lat,dep columns.

	usage: cvmsi_query < file.in

Flags:
	-h This help message.
	-m Path to model files.

Output format is:
	lon lat dep(m) x y z vp(m/s) vs(m/s) rho

Notes:
	- If running interactively, type Cntl-D to end input coord list.
</pre>

#Show that each UCVM model returns values within its defined geographical region.

#Show that topography and vs30 values are defined in California area, and are not defined outside that region.

#Show that the effects of model tiling.

#Show impact of query by elevation

#Show that cvmh flags in ucvm.conf change behavior of cvmh queries

#Show that cvm-s4.26 configuration file flag defaults to no GTL.

#Compare the vs30 values returned by vs30_query (based on slowness of material properties in model) and vs30 values from ucvm topograhpy and vs30 values (based on vs30 values from wills-wald site types converted to vs30).