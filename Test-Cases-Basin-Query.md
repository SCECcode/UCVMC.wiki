### basin_query
The input file to the basin_query is slightly different than the input file to ucvm_query. The basin_query input file does not include the depth, only the lat/lon.

The contents of the testlatlosonly.txt input filename with four test points:
<pre>
-118.0 34.0
-118.5 34.5
-119.0 33.0
-120.0 33.0
</pre>

On command line, the user specifies the ucvm.conf file (-f ./conf/ucvm.conf), the model name (-m cvmsi), the Vs value they use to define basin surface (-v 2500), and the file containing the lon,lat of the points of interest (./tests/test_latlonsonly.txt).

<pre>
./bin/basin_query -f ./conf/ucvm.conf -m cvmsi -v 2500 < ./tests/inputs/test_latlonsonly.txt > ./basin_query_results.txt

This query returns
 -118.0000    34.0000   1940.000   4660.000   4660.000
 -118.5000    34.5000    320.000    320.000    320.000
 -119.0000    33.0000      0.000      0.000      0.000
 -120.0000    33.0000      0.000      0.000      0.000
</pre>

### Return parameters
The basin_query method returns three depths in meters. The first is depth to the first occurence of the given Vs value. The second depth is the second occurrence of the Vs
value. The third depth is the last occurence of the Vs value. The second and third
values may be different than the first in cases where the velocity model contains velocity inversions (i.e. locations where lower velocity materials are found beneath higher velocity values).

The test query above shows that for two of the query points, depth returned is 0, indicating that the Vs value from the model at the surface at least as high as the specified basin Vs value. This might occur in regions with hard rock at the surface.


### Query at locations showing velocity inversion in the model 

Inversion is where returning 4th or 5th columns differ from the 3rd column which is
the first crossing encountered

<pre>
./bin/basin_query -f ./conf/ucvm.conf -m cca -v 2500 
</pre>

<pre>
input:
-118.645 34.5
-118.650 34.5
-118.655 34.5

output:
 -118.6450    34.5000    440.000    440.000    440.000
 -118.6500    34.5000    460.000   1620.000   1620.000
 -118.6550    34.5000    480.000   1780.000   1780.000
</pre>

A cross section plot of the region shows indeed an inversion

<pre>
./plot_cross_section.py -b 34.5,-118.7 -u 34.5,-118.6 -h 100 -v 10 -d vs -c cca -a d -s 0.0 -e  5000 -o cca_inversion.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/tests/testBasinQuery/cca_inversion.png" width=500px height=500px>](https://github.com/SCECcode/UCVMC/blob/master/documentation/tests/testBasinQuery/cca_inversion.png)

### Query with model tiling in basin_query

When query returns no data, the returning value would be negative.

<pre>  
  input: 
 -122.5000    35.1000
 -122.3000    35.1000
 -122.1000    35.1000
 -121.9000    35.1000    
 -121.7000    35.1000 
</pre>

<pre>
./bin/basin_query -f ./conf/ucvm.conf -m cencal,cvms -v 2500 

 output: 
 -122.5000    35.1000      0.000      0.000      0.000
 -122.3000    35.1000      0.000      0.000      0.000
 -122.1000    35.1000      0.000      0.000      0.000
 -121.9000    35.1000    900.000    900.000    900.000
 -121.7000    35.1000      0.000      0.000      0.000
</pre>

<pre>
./bin/basin_query -f ./conf/ucvm.conf -m cencal -v 2500 

  output:
 -122.5000    35.1000     -1.000     -1.000     -1.000
 -122.3000    35.1000     -1.000     -1.000     -1.000
 -122.1000    35.1000     -1.000     -1.000     -1.000
 -121.9000    35.1000    900.000    900.000    900.000
 -121.7000    35.1000     -1.000     -1.000     -1.000
</pre>

<pre>
-bash-4.2$ ./bin/basin_query -f ./conf/ucvm.conf -m cvms -v 2500 

  output: 
 -122.5000    35.1000      0.000      0.000      0.000
 -122.3000    35.1000      0.000      0.000      0.000
 -122.1000    35.1000      0.000      0.000      0.000
 -121.9000    35.1000      0.000      0.000      0.000
 -121.7000    35.1000      0.000      0.000      0.000

</pre>
