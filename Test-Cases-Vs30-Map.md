## ...UNDER REVIEW...
A UCVM utility script called plot_vs30_map does a few things. It discritizes a region, and then it queries the specific grid points, queries data values from 0-29m, adds them using a slowness calculation, and plots a map with the vs30 values shown.
The script has a query interface, but selected capabilities, such as an output file name, and an output image name are not available through that interface.
Standard interface is a command line:
<pre>
 -bash-4.2$ ./plot_vs30_map.py -b 30.5,-126.0 -u 42.5,-112.5 -s 1.00 -a s -c cs173 -o vs30_cs173_map.png

Using parameters:
datafile  =  None
lat1  =  30.5
lat2  =  42.5
color  =  s
outfile  =  vs30_cs173_map.png
spacing  =  1.00
cvm_selected  =  cs173
lon1  =  -126.0
lon2  =  -112.5

Retrieving data. Please wait...
lon1,lat2 - lon2,lat1: -126.0 42.5 -112.5 30.5
datafile: None
not using datafile
Found # of textpoints: 5070
</pre>

### Run using Input File
Run plot_vs30_map.py with input data set, and re-create map. first run the command above, which will produce metadata file and a binary data file.

-bash-4.2$ ./plot_vs30_map.py -b 30.5,-126.0 -u 42.5,-112.5 -s 1.00 -a s -c cs173 -o vs30_cs173_map.png -f vs30_cs173_data.bin

Should produce map like the one above.