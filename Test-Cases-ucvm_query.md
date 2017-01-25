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