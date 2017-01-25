### Show that SCEC 1D model returns interpolated values by default
We show this using a cross section plot, specifying the 1D model, for depths from 0-10km. We expect that the material properties will vary gradually between layers, showing interpolation. We use the following cross_section.py command to create the plots. This model has several layers between 0-10km, so the plot should show smooth values between each defined layer. We also use the smooth colormap scheme so the color scale is not discretized.

<pre>
-bash-4.2$ ./bin/ucvm_query -f ./conf/ucvm.conf -m 1d < 1d_pts.txt > 1d_res.txt
Using Geo Depth coordinates as default mode.
</pre>

We posted the test points input file. This is a list of lat/lon with depths from 0 to 11K at 100m steps.
* [Test points and depths for 1D default](http://hypocenter.usc.edu/research/ucvmc/1d_models/1d_pts.txt)

We expect to see the layers of the 1D model, with smoothly varying material properties values between layers
* [Test results for 1D default](http://hypocenter.usc.edu/research/ucvmc/1d_models/1d_res.txt)

### Show the the BBP 1D model returns interpolated values by default
We show this using a cross section plot, specifying the 1D model, for depths from 0-10km. We expect that the material properties will vary gradually between layers, showing interpolation. We use the following cross_section.py command to create the plots.

<pre>
-bash-4.2$ ./bin/ucvm_query -f ./conf/ucvm.conf -m bbp1d < 1d_pts.txt > bbp1d_res.tx
</pre>

We posted the results on a SCEC Website at:
* [Test results for BBP 1D default](http://hypocenter.usc.edu/research/ucvmc/1d_models/bbp1d_res.txt)

### Show that cvm-s4.26 configuration file flag defaults to no GTL.

### Compare the vs30 values returned by vs30_query (based on slowness of material properties in model) and vs30 values from ucvm topograhpy and vs30 values (based on vs30 values from wills-wald site types converted to vs30).