## basin query

There are 3 different basin query calls in UCVM, basin_query, basin_query_mpi, and basin_query_mpi_complete. The query is to determine at which depth do the Vs values
exhibit an 'upward' crossing behavior with the target threshold value supplied by the user.

basin_query accepts latlons and returns 3 depth values tuple that is, first-crossing,
second crossing and the last crossing with the threshold.

basin_query_mpi accepts a bottom-left most latlon and a x and a y numbers of point and
determines a region-of-interest(ROI) and return a first-cross datafile for the whole
region. This is of special interest when the size of ROI and/or result data is too great to fit on a single processor.

basin_query_mpi_complete expands original basin_query_mpi with five different crossing algorithms and returns five different set of crossing depth, and in addition, the complete result data(optional)and a metadata file for the run in json format is saved.

### how to run basin_query_mpi_complete
<pre>
mpirun -np 20 ./basin_query_mpi_complete 
 -b ${TEST_RESULT}/cca_z2.5.first,
 ${TEST_RESULT}/cca_z2.5.firstOrSecond,
 ${TEST_RESULT}/cca_z2.5.last,
 ${TEST_RESULT}/cca_z2.5.secondOnly,
 ${TEST_RESULT}/cca_z2.5.threeLast 
 -o ${TEST_RESULT}/cca_z2.5.result,
 ${TEST_RESULT}/cca_z2.5.json 
 -f ucvm.conf -m cca -i 20 -v 2500 -l 33.35,-123.0 -s 0.005 -x 1551 -y 1201
</pre>

and to plot the output data files,

<pre>
 ./plot_z25_map.py -f cca_z2.5.firstOrSecond 
 -o cca_z2.5_firstOrSecond_map.png 
 -e "(first or second crossing)" -b 33.349998,-123.000000 
 -u 39.355000,-115.245003 -c cca -s 0.005000 -x 1551 -y 1201
</pre>


### The five crossing algorithms

1. First Crossing -- If there is no crossing, return -1 or else return
  the first upward crossing's depth

2. Second or First Crossing -- If there is no crossing, return -1. If there
  are more than one crossing, return the 2nd to the first or else return
  the depth of the first crossing

3. Last Crossing -- If there is no crossing, return -1 or return the last
  upward crossing's depth

4. Second only Crossing -- If there is no crossing or less than 2 crossings,
  return -1. Return the 2nd crossing depth even if there is more than 2
  crossings.

5. Last but not Second or First Crossing -- If there is no crossing or there
  are less than or equal to 2 crossings, return -1, or return the last
  crossing's depth


### The raw crossing result file

An Ascii file of top 3 crossings plus the last crossing per grid point within ROI region. This result file can be post processed to determine the best strategy to use in selecting the suitable crossing to use.

The format of the content:

lon lat count crossing1 crossing2 crossing3 crossing4

<pre>
 *no crossing
     lon  lat  0  -1  -1  -1  -1
 *1 crossing (c1 = first crossing = last crossing)
     lon  lat  1  c1  -1  -1  -1
 *2 crossings (c1 = first, c2 = 2nd = last)
     lon  lat  2  c1  c2  -1  -1
 *3 crossings (c1 = first, c2 = 2nd, c3 = third = last)
     lon  lat  3  c1  c2  c3  -1
 *4 crossings (c1 = first, c2 = 2nd, c3 = third, c4 = fourth = last)
     lon  lat  4  c1  c2  c3  c4
 *5 crossings (c1 = first, c2 = 2nd, c3 = third, c5 = fifth = last)
     lon  lat  5  c1  c2  c3  c5
 *6 crossings (c1 = first, c2 = 2nd, c3 = third, c6 = sixth = last)
     lon  lat  6  c1  c2  c3  c6
</pre>

