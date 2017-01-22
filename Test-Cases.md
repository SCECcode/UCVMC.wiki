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

Results from UCVM for test points:
<pre>

-bash-4.2$ ./bin/ucvm_query -f ./conf/ucvm.conf -m cvmsi < ./tests/inputs/ucvm_socal_test_pts.txt > ucvm_
Using Geo Depth coordinates as default mode.
 -118.0000    34.0000      0.000    280.896    390.000      cvmsi    696.491    213.000   1974.976       none      0.000      0.000      0.000      crust    696.491    213.000   1974.976
 -118.0000    34.0000    100.000    280.896    390.000      cvmsi   1683.174    603.470   2130.773       none      0.000      0.000      0.000      crust   1683.174    603.470   2130.773
 -118.0000    34.0000    200.000    280.896    390.000      cvmsi   2447.859    694.910   2251.517       none      0.000      0.000      0.000      crust   2447.859    694.910   2251.517
 -118.0000    34.0000    500.000    280.896    390.000      cvmsi   2701.217   1475.609   2354.105       none      0.000      0.000      0.000      crust   2701.217   1475.609   2354.105
 -118.0000    34.0000   1000.000    280.896    390.000      cvmsi   3330.909   1945.594   2443.042       none      0.000      0.000      0.000      crust   3330.909   1945.594   2443.042
 -118.0000    34.0000   5000.000    280.896    390.000      cvmsi   5129.966   2691.636   2633.222       none      0.000      0.000      0.000      crust   5129.966   2691.636   2633.222
 -118.0000    34.0000  10000.000    280.896    390.000      cvmsi   6912.163   4042.716   2900.828       none      0.000      0.000      0.000      crust   6912.163   4042.716   2900.828
 -118.0000    34.0000  25000.000    280.896    390.000      cvmsi   6596.040   3633.189   2935.436       none      0.000      0.000      0.000      crust   6596.040   3633.189   2935.436
 -118.0000    34.0000  50000.000    280.896    390.000      cvmsi   7835.808   4585.755   3102.274       none      0.000      0.000      0.000      crust   7835.808   4585.755   3102.274
 -118.0000    34.0000 100000.000    280.896    390.000      cvmsi   8040.953   4704.402   3134.667       none      0.000      0.000      0.000      crust   8040.953   4704.402   3134.667
 -115.4502    33.2589      0.000     30.701    354.000      cvmsi   1800.000    818.699   2149.220       none      0.000      0.000      0.000      crust   1800.000    818.699   2149.220
 -115.4502    33.2589    100.000     30.701    354.000      cvmsi   1843.000    844.115   2156.010       none      0.000      0.000      0.000      crust   1843.000    844.115   2156.010
 -115.4502    33.2589    200.000     30.701    354.000      cvmsi   1886.000    869.719   2162.799       none      0.000      0.000      0.000      crust   1886.000    869.719   2162.799
 -115.4502    33.2589    500.000     30.701    354.000      cvmsi   2015.000    947.630   2183.168       none      0.000      0.000      0.000      crust   2015.000    947.630   2183.168
 -115.4502    33.2589   1000.000     30.701    354.000      cvmsi   2287.344   1291.790   2236.279       none      0.000      0.000      0.000      crust   2287.344   1291.790   2236.279
 -115.4502    33.2589   5000.000     30.701    354.000      cvmsi   5593.456   3288.804   2770.069       none      0.000      0.000      0.000      crust   5593.456   3288.804   2770.069
 -115.4502    33.2589  10000.000     30.701    354.000      cvmsi   6313.874   3537.319   2835.866       none      0.000      0.000      0.000      crust   6313.874   3537.319   2835.866
 -115.4502    33.2589  25000.000     30.701    354.000      cvmsi   7432.070   4153.342   3032.857       none      0.000      0.000      0.000      crust   7432.070   4153.342   3032.857
 -115.4502    33.2589  50000.000     30.701    354.000      cvmsi   7706.931   4503.647   3081.924       none      0.000      0.000      0.000      crust   7706.931   4503.647   3081.924
 -115.4502    33.2589 100000.000     30.701    354.000      cvmsi   8036.952   4700.071   3134.035       none      0.000      0.000      0.000      crust   8036.952   4700.071   3134.035
 -119.7785    36.3121      0.000     70.983    280.000      cvmsi   4038.573   2043.209   2734.718       none      0.000      0.000      0.000      crust   4038.573   2043.209   2734.718
 -119.7785    36.3121    100.000     70.983    280.000      cvmsi   4038.573   2043.209   2734.718       none      0.000      0.000      0.000      crust   4038.573   2043.209   2734.718
 -119.7785    36.3121    200.000     70.983    280.000      cvmsi   4038.573   2043.209   2734.718       none      0.000      0.000      0.000      crust   4038.573   2043.209   2734.718
 -119.7785    36.3121    500.000     70.983    280.000      cvmsi   4038.573   2043.209   2734.718       none      0.000      0.000      0.000      crust   4038.573   2043.209   2734.718
 -119.7785    36.3121   1000.000     70.983    280.000      cvmsi   4147.218   2113.543   2734.723       none      0.000      0.000      0.000      crust   4147.218   2113.543   2734.723
 -119.7785    36.3121   5000.000     70.983    280.000      cvmsi   3880.613   1984.853   2814.517       none      0.000      0.000      0.000      crust   3880.613   1984.853   2814.517
 -119.7785    36.3121  10000.000     70.983    280.000      cvmsi   6061.441   3493.393   2901.007       none      0.000      0.000      0.000      crust   6061.441   3493.393   2901.007
 -119.7785    36.3121  25000.000     70.983    280.000      cvmsi   6690.120   3967.718   2932.520       none      0.000      0.000      0.000      crust   6690.120   3967.718   2932.520
 -119.7785    36.3121  50000.000     70.983    280.000      cvmsi   7920.000   4572.614   3115.568       none      0.000      0.000      0.000      crust   7920.000   4572.614   3115.568
 -119.7785    36.3121 100000.000     70.983    280.000      cvmsi   8116.667   4686.160   3146.622       none      0.000      0.000      0.000      crust   8116.667   4686.160   3146.622
 -116.6794    33.8115    100.000   3190.201    748.000      cvmsi   4838.513   2316.649   2812.593       none      0.000      0.000      0.000      crust   4838.513   2316.649   2812.593
 -116.6794    33.8115    200.000   3190.201    748.000      cvmsi   4830.944   2271.851   2812.593       none      0.000      0.000      0.000      crust   4830.944   2271.851   2812.593
 -116.6794    33.8115    500.000   3190.201    748.000      cvmsi   4808.239   2137.459   2812.593       none      0.000      0.000      0.000      crust   4808.239   2137.459   2812.593
 -116.6794    33.8115   1000.000   3190.201    748.000      cvmsi   5044.406   2371.059   2812.592       none      0.000      0.000      0.000      crust   5044.406   2371.059   2812.592
 -116.6794    33.8115   5000.000   3190.201    748.000      cvmsi   6060.460   3326.150   2795.266       none      0.000      0.000      0.000      crust   6060.460   3326.150   2795.266
 -116.6794    33.8115  10000.000   3190.201    748.000      cvmsi   6220.210   3618.048   2841.294       none      0.000      0.000      0.000      crust   6220.210   3618.048   2841.294
 -116.6794    33.8115  25000.000   3190.201    748.000      cvmsi   6639.136   3776.344   2906.802       none      0.000      0.000      0.000      crust   6639.136   3776.344   2906.802
 -116.6794    33.8115  50000.000   3190.201    748.000      cvmsi   7888.825   4613.491   3110.646       none      0.000      0.000      0.000      crust   7888.825   4613.491   3110.646
 -116.6794    33.8115  50000.000   3190.201    748.000      cvmsi   7888.825   4613.491   3110.646       none      0.000      0.000      0.000      crust   7888.825   4613.491   3110.646
 -116.6794    33.8115 100000.000   3190.201    748.000      cvmsi   8072.580   4720.432   3139.660       none      0.000      0.000      0.000      crust   8072.580   4720.432   3139.660
 -112.0749    33.4494      0.000    330.634    249.606      cvmsi   5000.000   2886.751   2654.500       none      0.000      0.000      0.000      crust   5000.000   2886.751   2654.500
 -112.0749    33.4494    100.000    330.634    249.606      cvmsi   5000.000   2886.751   2654.500       none      0.000      0.000      0.000      crust   5000.000   2886.751   2654.500
 -112.0749    33.4494   2000.000    330.634    249.606      cvmsi   5125.023   2958.933   2674.241       none      0.000      0.000      0.000      crust   5125.023   2958.933   2674.241
 -112.0749    33.4494    500.000    330.634    249.606      cvmsi   5000.000   2886.751   2654.500       none      0.000      0.000      0.000      crust   5000.000   2886.751   2654.500
 -112.0749    33.4494   1000.000    330.634    249.606      cvmsi   5000.030   2886.769   2654.505       none      0.000      0.000      0.000      crust   5000.030   2886.769   2654.505
 -112.0749    33.4494   5000.000    330.634    249.606      cvmsi   5500.000   3175.427   2733.450       none      0.000      0.000      0.000      crust   5500.000   3175.427   2733.450
 -112.0749    33.4494  10000.000    330.634    249.606      cvmsi   6300.000   3637.307   2859.770       none      0.000      0.000      0.000      crust   6300.000   3637.307   2859.770
 -112.0749    33.4494  25000.000    330.634    249.606      cvmsi   6766.667   3906.737   2933.457       none      0.000      0.000      0.000      crust   6766.667   3906.737   2933.457
 -112.0749    33.4494  50000.000    330.634    249.606      cvmsi   7920.000   4572.614   3115.568       none      0.000      0.000      0.000      crust   7920.000   4572.614   3115.568
 -112.0749    33.4494 100000.000    330.634    249.606      cvmsi   8116.667   4686.160   3146.622       none      0.000      0.000      0.000      crust   8116.667   4686.160   3146.622
</pre>

#Show that each UCVM model returns values within its defined geographical region.

#Show that topography and vs30 values are defined in California area, and are not defined outside that region.

#Show that the effects of model tiling.

#Show impact of query by elevation

#Show that cvmh flags in ucvm.conf change behavior of cvmh queries

#Show that cvm-s4.26 configuration file flag defaults to no GTL.

#Compare the vs30 values returned by vs30_query (based on slowness of material properties in model) and vs30 values from ucvm topograhpy and vs30 values (based on vs30 values from wills-wald site types converted to vs30).