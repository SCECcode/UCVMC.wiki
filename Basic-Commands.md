### ucvm_query
This is the basic UCVM interface that queries velocity model of interest.

### plot_cross_section.py
This is the basic UCVM plotting script, based on matplotlib.

<pre>
-bash-4.2$ ./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.75 -h 100 -v 10 -d vs -c cvms -a s -s 0 -e 4000
Using parameters:

lat1 = 34.0
data_type = vs
lat2 = 34.0
cvm_selected = cvms
ending_depth = 4000
horizontal_spacing = 100
color = s
lon1 = -118.75
vertical_spacing = 10
lon2 = -117.75
starting_depth = 0

Retrieving data. Please wait..
</pre>