### Show that SCEC 1D model returns interpolated values by default
The model/1d/1d.conf file defines the SCEC 1d model. That files states the 1d model is returned as interpolated. If so, we expect that the material properties will vary gradually between layers, showing interpolation.We use ucvm_query This model has several layers between 0-10km, so the plot should show smooth values between each defined layer.

<pre>
-bash-4.2$ ./bin/ucvm_query -f ./conf/ucvm.conf -m 1d < 1d_pts.txt > 1d_res.txt
Using Geo Depth coordinates as default mode.
</pre>

We posted the test points input file. This is a list of lat/lon with depths from 0 to 11K at 100m steps.
* [Test points and depths for 1D default](http://hypocenter.usc.edu/research/ucvmc/1d_models/1d_pts.txt)

We expect to see the layers of the 1D model, with smoothly varying material properties values between layers
* [Test results for 1D default](http://hypocenter.usc.edu/research/ucvmc/1d_models/1d_res.txt)

### Show the the BBP 1D model returns interpolated values by default
We query the bbp1d model, using the default model/1d/bbp1d.conf model file. We

We confirm that the model/1d/bbp1d.conf file contains the default setting:
<pre>
# Interpolation method. 
# Set interpolation=none to turn off interpolation
# Set interpolation=linear to turn on interpolation
interpolation=linear
</pre>

Then we call ucvm_query and specify the bbp1d model
<pre>
-bash-4.2$ ./bin/ucvm_query -f ./conf/ucvm.conf -m bbp1d < 1d_pts.txt > bbp1d_res.tx
</pre>

We posted the results on a SCEC Website at:
* [Test results for BBP 1D default](http://hypocenter.usc.edu/research/ucvmc/1d_models/bbp1d_res.txt)

### Show the the BBP 1D model returns non-interpolated values when the bb1d.conf interpolation flag is changed.
We change the bbp1d.conf file, and set interplation=none. Then we run ucvm.query, specifying the 1D model, for depths from 0-10km. We expect that the material properties will vary in steps between layers.

We confirm that the model/1d/bbp1d.conf file has changed the interpolation flag to none:
<pre>
# Interpolation method. 
# Set interpolation=none to turn off interpolation
# Set interpolation=linear to turn on interpolation
interpolation=none
</pre>

Then we run ucvm_query and specify the bbp1d model.
<pre>
-bash-4.2$ ./bin/ucvm_query -f ./conf/ucvm.conf -m bbp1d < 1d_pts.txt > bbp1d_interpolcation_none_res.tx
</pre>

We posted the results on a SCEC Website at:
* [Test results for BBP 1D interpolation=none](http://hypocenter.usc.edu/research/ucvmc/1d_models/bbp1d_interpolcation_none_res.tx)

### Show the the CVM-S4 model returns interpolated 1D background model when outside the defined region.
We will use a point outside of the define CVM-S4 region. We will use the Phoenix point defined earlier, input to ucvm_query, and expect CVM-S4 to return interpolated 1D values.

<pre>
-bash-4.2$ ./bin/ucvm_query -f ./conf/ucvm.conf -m cvms < cvms4_bkg_pts.txt > cvms4_bkg_res.txt
</pre>

We posted the input points file and results at:
* [Input Points Outside of CVM-S4 defined Region](http://hypocenter.usc.edu/research/ucvmc/1d_models/cvms4_bkg_pts.txt)
* [Results from CVM-S4 for Points outside of defined Region](http://hypocenter.usc.edu/research/ucvmc/1d_models/cvms4_bkg_res.txt)

### Show the CVM-S4.26 model has no background model
The CVM-S4.26 model does not have a background model. We define a point outside of the model region, and expect the model to return no values.

<pre>
-bash-4.2$ ./bin/ucvm_query -f ./conf/ucvm.conf -m cvms5 < cvms4_bkg_pts.txt > cvms5_bkg_res.txt
</pre>

* [Input Points Outside of CVM-S4 defined Region](http://hypocenter.usc.edu/research/ucvmc/1d_models/cvms4_bkg_pts.txt)
* [Results from CVM-S4.26 for Points outside of defined Region](http://hypocenter.usc.edu/research/ucvmc/1d_models/cvms5_bkg_res.txt)


### Show the the CVM-S4.26.M01 model returns interpolated 1D background model when outside the defined region.
We run ucvm.query, specifying the cvm-s4.26.m01 model (cvmsi), for depths from 0-10km. We expect that model will return interpolated values from a 1d background model

We will use a point outside of the define CVM-S4 region. We will use the Phoenix point defined earlier, input to ucvm_query, and expect CVM-S4.26.M01 to return interpolated 1D values.

<pre>
-bash-4.2$ ./bin/ucvm_query -f ./conf/ucvm.conf -m cvmi < cvms4_bkg_pts.txt > cvmsi_bkg_res.txt
</pre>

We posted the input points file and results at:
* [Input Points Outside of CVM-S4.26.M01 defined Region](http://hypocenter.usc.edu/research/ucvmc/1d_models/cvms4_bkg_pts.txt)
* [Results from CVM-S4 for Points outside of defined Region](http://hypocenter.usc.edu/research/ucvmc/1d_models/cvmsi_bkg_res.txt)

### Show that cvm-s4.26 configuration file flag defaults to no GTL.
### Compare the vs30 values returned by vs30_query (based on slowness of material properties in model) and vs30 values from ucvm topograhpy and vs30 values (based on vs30 values from wills-wald site types converted to vs30).