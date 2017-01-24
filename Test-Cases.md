### Show that querying a model through UCVM returns same material properties as the native CVM interface.

At least three of the supported CVM models (CVM-S4, CVM-H, and Cencal) have standard query interface. Users can query these models directly, or through the UCVM interface. We want to show that the UCVM interface returns the same material properties, for a given lat/lon/depth(elev) as the native interface for these models. We will show this by selecting a small set of query points for each model, building the models, querying them through their native interfaces, then querying them through the UCVM interface.

We have selected five test points in southern California, and five in Northern California. We will query these at the following depths (0,100,200,500,1k,5k,10k,25k,50k,100k). One point is overlapping, where CVM-S, CVM-H, and Cencal all provide material properties for a point.

We query ucvm by depth for each point, so it returns its DEM-based elevation. We round down the elevation to the nearest meter, so our elevation query is not above the expected elevation for the point. If we query above the land, we expect the model to return no material, or undefined, material properties for the point.

Selected California points include:
<pre>
Lon	Lat	Elevation(m)  Site_Name	
Southern California Points
-118.0000     34.000    280.0   Whittier Narrows       1. Pt Inside the CVM-S geotechnical region, inside the cvmh high resolution region.
-115.4502	33.2589	 30.0    Slab city	        2. Pt inside the CVM-S Salton sea geotech region, inside the cvmh low resolution region
-119.7785	36.3121	 70.0    Lemoore, Ca	        3. Point in region that overlaps all cvm-s4, cvm-h, and low resolution cencal etree.
-116.6794	33.81147 3190.0  San Jacinto Peak	4. Point at elevation above 2000m.
-112.0749	33.4494	 330.0   Phoenix, AZ	        5. Point outside the define region.

Northern California Points
-122.40005	37.784	8.0    Moscone Center	       1. Inside the high resolution etree
-121.2901	37.957	4.0    Stockton	               2. Inside the low resolution etree
-119.7785	36.3121	70.0   Lemoore, CA	       3. Point in region that overlaps all cvm-s4, cvm-h, and low resolution cencal etree.
-123.0484	41.0006	2697.0  Thompson Peak	        4. Point at elevation above 2000m.
-122.3113	41.3144	1099.0  Mt. Shasta Town	        5. Point outside the two defined regions.
			
Depths
0,100,200,500,1k,5k,10k,25k,50k,100k
</pre>
A KML file showing coverage regions is posted here. [KML File with CVM coverage regions and test points.](http://hypocenter.usc.edu/research/ucvmc/UCVMC_Coverage_Region_v2.kml)

* Converting Test Points to Elevation Query

Two native models interface (CVM-H and cencal) input query points at lon,lat,elev. We create these models by querying UCVMC for the points, using query by depth. For each point, UCVMC returns an elevation value from its DEM. We then convert our query depth to elevation for these points, and use the converted values to query the CVM-H and Cencal models by elevation.

* Retrieving Values from cencal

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
We called cencal native interface like this:
<pre>
-bash-4.2$ ./cencalvmcquery -i /home/scec-00/maechlin/t1/tests/nocal_welev.txt -o cencal_results.txt -d /home/scec-00/maechlin/t1/model/cencal/model/USGSBayAreaVM-08.3.0.etree -e /home/scec-00/maechlin/t1/model/cencal/model/USGSBayAreaVMExt-08.3.0.etree
</pre>

We called ucvmc with elevation-based input points like this:
<pre>
-bash-4.2$ ./bin/ucvm_query -f ./conf/ucvm.conf -m cencal -c ge < ./tests/nocal_welev.txt > ucvm_nocal_elev_results.txt
</pre>
Results are posted here:
[UCVM_Cencal_Test_Results](http://hypocenter.usc.edu/research/ucvmc/compare_ucvm_cencal)

* Retrieving values from CVM-H

We query the CVM-H using the vx and vx_lite which are found in the installation_directory/model/cvmh1510/bin/. To use these, user must provide a path to the CVM-H data files. This provides only a query by elevation. We use the vx interface. The vx_lite provides some support for adding a GTL.

<pre>
-bash-4.2$ ./vx -h
     vx6.2 - Copyright M. Peter Suess 2006, A. Plesch 2009
Harvard University, University of Tuebingen
Extract velocities from a simple GOCAD voxet
     usage: vx < file.in
vx accepts geographic coordinates and 
UTM Zone 11, NAD27, coordinates in X Y Z columns.
Output is:
X Y Z utmX utmY elevX elevY topo mtop base moho hr/lr/cm cellX cellY cellZ tg vp vs rho
</pre>

We moved the vx, executable into the model directory, then ran the command this way:
<pre>
./vx < ../../../tests/socal_welev.txt > cvmh_vx_results.txt
</pre>

We called CVM-H through UCVM this way:
<pre>
-bash-4.2$ ./bin/ucvm_query -f ./conf/ucvm.conf -c ge -m cvmh < ./tests/socal_welev.txt > ucvm_cvmh_elev_results.txt
</pre>
Results are posted here:
[UCVM_CVMH_Test_Results](http://hypocenter.usc.edu/research/ucvmc/compare_ucvm_cvmh)

* Retrieving values from CVM-S4

We query the CVM-S model using the cvms_bin which is found in the installation_directory/model/cvms/src/cvms_bin. This provide only a query by depth. The format for the cvms native interface is different than the ucvm input file format, so we have converted the inputfile to cvms format.
<pre>
Two calls to test cvm-s4
./bin/ucvm_query -f ./conf/ucvm.conf -m cvms < ./tests/inputs/ucvm_socal_test_pts.txt > ucvm_cvms_socal_results.txt
-bash-4.2$ ./cvms_txt < file.in > cvms_socal_test_results.txt
 SCEC CVM-S 11.11.0 2011/11/
</pre>
Results are posted here:
[UCVM_CVMS4_Test_Results](http://hypocenter.usc.edu/research/ucvmc/compare_ucvm_cvms4)

* Retrieving values from CVM-S4.26 (aka cvms5)

The CVM-S4.26 model was provided as data files, without its own query interface. UCVM provides a query interface for this model, that includes interpolation for points between the meshes points on which the tomography models is defined.

* Retrieving values from CVM-S4.26.M01 (aka cvmsi)

A native interface CVM-S4.26.M01 is provided in cvms426/bin. We call the CVM-S4.26.M01 native interface like this: 
<pre>
Two calls to test cvms4.26.M01
./bin/ucvm_query -f ./conf/ucvm.conf -m cvmsi < ./tests/inputs/ucvm_socal_test_pts.txt > ucvm_cvmsi_socal_results.txt
./cvmsi_query -m ../model/i26 < ../../../tests/inputs/ucvm_socal_test_pts.txt
</pre>

Results from UCVM for test points are posted here:
[UCVM_CVMSI_Test_Results](http://hypocenter.usc.edu/research/ucvmc/compare_ucvm_cvmsi)

### Show that the CVM-H USE_GTL model flag in ucvm.conf has effect
The user can specify whether a geotechnical layer, based on Ely Vs30 technique is added to the top 300M of the cvm-h model, by editing a flag in the ucvm.conf file. We expect that Vs values in the top 300m will be lower for sites when the USE_GTL flag is set to true.
We called ucvm_query this way:
<pre>
./bin/ucvm_query -f ./conf/ucvm.conf -m cvmh -c gd < ./tests/inputs/ucvm_socal_test_pts.txt > ucvm_cvmh_depth_usegtl_false_results.txt
</pre>

We ran this query without USE_GTL by setting conf/ucvm.conf file flag this way:
<pre>
cvmh_param=USE_1D_BKG,False
cvmh_param=USE_GTL,False
</pre>

We ran this query with USE_GTL by setting conf/ucvm.conf file flag this way:
<pre>
cvmh_param=USE_1D_BKG,False
cvmh_param=USE_GTL,True
</pre>

We posted the results on a SCEC Website at:
[Test results for CVM-H USE_GTL model flag](http://hypocenter.usc.edu/research/ucvmc/cvmh_use_gtl_flag)

### Show that the CVM-H USE_1D background model flag in ucvm.conf has effect
The user can specify a CVM-H configuration flag that enables or disables use of a 1D background model. We run ucvm_query twice, for a point outside the cvm-h region, and show that the flag takes effect. The default CVM-H flag is not to use a 1D background model. We expect ucvm to return material properties for regions outside of the CVM-H region when the 1D background model is true.

We called ucvm_query this way:
<pre>
./bin/ucvm_query -f ./conf/ucvm.conf -m cvmh -c gd < ./tests/inputs/ucvm_socal_test_pts.txt > ucvm_cvmh_depth_1dtrue_results.txt
</pre>

We ran this query without 1D bkg by setting conf/ucvm.conf file flag this way:
<pre>
cvmh_param=USE_1D_BKG,False
cvmh_param=USE_GTL,False
</pre>

We ran this query with 1D bkg by setting conf/ucvm.conf file flag this way:
<pre>
cvmh_param=USE_1D_BKG,True
cvmh_param=USE_GTL,False
</pre>

We posted the results on a SCEC Website at:
[Test results for CVM-H 1d background model flag](http://hypocenter.usc.edu/research/ucvmc/cvmh_1d_bkg_flag)

### Show that ucvm_query returns that same values when query by depth and query by elevation.
CVM-H provides a native query by elevation interface. We have constructed a set of test points in two forms, lat,lon,depth and an equivalanet lat,lon, elevation. Compare results when you call ucvm_query.py, give it query by depth file, and set query by depth, and you call ucvm_query.py, give it query by elevation file, and set query by elevation.

We called CVM-H through ucvm_query by elevation this way:
<pre>
./bin/ucvm_query -f ./conf/ucvm.conf -m cvmh -c ge < ./tests/socal_welev.txt > ucvm_cvmh_elev_results.txt
</pre>

We called CVM-H through ucvm_query by depth this way:
<pre>
./bin/ucvm_query -f ./conf/ucvm.conf -m cvmh -c gd < ./tests/inputs/ucvm_socal_test_pts.txt > ucvm_cvmh_depth_results.txt
</pre>

We posted the resulting material properties file on a SCEC Website at:
[Compare UCVM/CVM-H Query by Elevation and Query by Depth](http://hypocenter.usc.edu/research/ucvmc/compare_ucvm_cvmh_ge_gd)

### Show that SCEC 1D model returns interpolated values by default
We show this using a cross section plot, specifying the 1D model, for depths from 0-10km. We expect that the material properties will vary gradually between layers, showing interpolation. We use the following cross_section.py command to create the plots. This model has several layers between 0-10km, so the plot should show smooth values between each defined layer. We also use the smooth colormap scheme so the color scale is not discretized.

<pre>
-bash-4.2$ ./bin/ucvm_query -f ./conf/ucvm.conf -m 1d < 1d_pts.txt > 1d_res.txt
Using Geo Depth coordinates as default mode.
</pre>

We posted the test points input file on a SCEC Website at:
[Test results for 1D default](http://hypocenter.usc.edu/research/ucvmc/1d_models/1d_pts.txt)

We posted the results on a SCEC Website at:
[Test results for 1D default](http://hypocenter.usc.edu/research/ucvmc/1d_models/1d_res.txt)

<pre>
-bash-4.2$ ./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 11000 -h 500 -v 50 -d vs -a s -c 1d
Using parameters:

starting_depth = 0
data_type = vs
ending_depth = 11000
vertical_spacing = 50
lat2 = 34.0
horizontal_spacing = 500
color = d
lon1 = -118.75
lat1 = 34.0
cvm_selected = 1d
lon2 = -117.5

Retrieving data. Please wait...
</pre>

We posted the results on a SCEC Website at:
[Test results for 1D default](http://hypocenter.usc.edu/research/ucvmc/1d_default_flag.png)

### Show the the BBP 1D model returns interpolated values by default
We show this using a cross section plot, specifying the 1D model, for depths from 0-10km. We expect that the material properties will vary gradually between layers, showing interpolation. We use the following cross_section.py command to create the plots.

<pre>
-bash-4.2$ ./bin/ucvm_query -f ./conf/ucvm.conf -m bbp1d < 1d_pts.txt > bbp1d_res.tx
</pre>

We posted the results on a SCEC Website at:
[Test results for BBP 1D default](http://hypocenter.usc.edu/research/ucvmc/1d_models/bbp1d_res.txt)

<pre>
-bash-4.2$ ./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 11000 -h 500 -v 50 -d vs -a s -c bbp1d
Using parameters:

starting_depth = 0
data_type = vs
ending_depth = 11000
vertical_spacing = 50
lat2 = 34.0
horizontal_spacing = 500
color = s
lon1 = -118.75
lat1 = 34.0
cvm_selected = bbp1d
lon2 = -117.5

Retrieving data. Please wait...

</pre>
We posted the results on a SCEC Website at:
[Test results for BBP 1D default](http://hypocenter.usc.edu/research/ucvmc/BBP1d_default_flag.png)


### Show that each UCVM model returns values within its defined geographical region.

### Show that topography and vs30 values are defined in California area, and are not defined outside that region.

### Show the effects of model tiling.

### Show that cvm-s4.26 configuration file flag defaults to no GTL.

### Compare the vs30 values returned by vs30_query (based on slowness of material properties in model) and vs30 values from ucvm topograhpy and vs30 values (based on vs30 values from wills-wald site types converted to vs30).


