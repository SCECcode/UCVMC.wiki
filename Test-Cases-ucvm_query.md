## ...UNDER REVIEW...
### Show that ucvm_query returns that same values when query by depth and query by elevation.
CVM-H provides a native query by elevation interface. We have constructed a set of test points in two forms, lat,lon,depth and an equivalnet lat,lon, elevation. Compare results when you call ucvm_query.py, give it query by depth file, and set query by depth, and you call ucvm_query.py, give it query by elevation file, and set query by elevation.

We called CVM-H through ucvm_query by elevation this way:
<pre>
./bin/ucvm_query -f ./conf/ucvm.conf -m cvmh -c ge < ./tests/inputs/test_latlons_socal_pts_elev.txt > ucvm_cvmh_elev_results.txt
</pre>

We called CVM-H through ucvm_query by depth this way:
<pre>
./bin/ucvm_query -f ./conf/ucvm.conf -m cvmh -c gd < ./tests/inputs/test_latlons_socal_pts.txt > ucvm_cvmh_depth_results.txt
</pre>

* [Input Points for socal locations by depth](http://github.com/SCECcode/UCVMC/blob/master/test/inputs/test_latlons_socal_pts.txt)

* [Input Points for socal locations by elevation](http://github.com/SCECcode/UCVMC/blob/master/test/inputs/test_latlons_socal_pts.txt)

The resulting material properties file:
* [UCVM Queries CVM-H by elevation w/ elevation input file] 
(http://github.com/SCECcode/UCVMC/blob/master/documentation/tests/testUCVMQuery/ucvm_cvmh_elev_results.txt)
* [UCVM Queries CVM-H Query by depth w/ depth input file] 
(http://hypocenter.usc.edu/(http://github.com/SCECcode/UCVMC/blob/master/documentation/tests/testUCVMQuery/ucvm_cvmh_depth_results.txt)

### Show that each UCVM model returns values within its defined geographical region.

### Show that topography and vs30 values are defined in California area, and are not defined outside that region.