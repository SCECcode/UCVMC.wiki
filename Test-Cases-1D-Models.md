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