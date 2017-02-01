## basin_query
The input file to the basin_query is slightly different than the input file to ucvm_query. The basin_query input file does not include the depth, only the lat/lon.

On the command line, the user specifies the Vs value, and the input file.
<pre>

-bash-4.2$ ./bin/basin_query -f ./conf/ucvm.conf -m cvmsi -v 2500 < ./tests/test_latlonsonly.txt > ./basin_query_results.txt

</pre>

This query returns
 -118.0000    34.0000   1940.000   4660.000


### Return parameters
The basin_query method returns two depths in meters. The first is depth to the first occurance of the given Vs value. The second depth is the last occurence of the Vs value. The second value may be different than the first in cases where the velocity model contains velocity inversions (i.e. locations where lower velocity materials are found beneath higher velocity values).