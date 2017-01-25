Tests showing 1D models query results### Show that the CVM-H USE_GTL model flag in ucvm.conf has effect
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
