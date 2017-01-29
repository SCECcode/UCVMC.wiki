### Show effect of smooth versus discrete color scale in plot_cross_section.py
Call plot_cross_section with color parameter set to smooth and discrete:

Smooth Call
<pre>
-bash-4.2$ ./plot_cross_section.py -b 34.0,-118.0 -u 35.0,-117.0 -h 100 -v 10 -d vs -c cvms -a s -s 0 -e 500
Using parameters:

lat1 = 34.0
data_type = vs
lat2 = 35.0
cvm_selected = cvms
ending_depth = 500
horizontal_spacing = 100
color = s
lon1 = -118.0
vertical_spacing = 10
lon2 = -117.0
starting_depth = 0

Retrieving data. Please wait...
</pre>
Resulting Image:
[Cross Section Smooth Color](http://hypocenter.usc.edu/research/ucvmc/plots/cs_smooth.png)

### Discrete Colorscale Plotting Call
<pre>
-bash-4.2$ ./plot_cross_section.py -b 34.0,-118.0 -u 35.0,-117.0 -h 100 -v 10 -d vs -c cvms -a d -s 0 -e 500
Using parameters:

lat1 = 34.0
data_type = vs
lat2 = 35.0
cvm_selected = cvms
ending_depth = 500
horizontal_spacing = 100
color = d
lon1 = -118.0
vertical_spacing = 10
lon2 = -117.0
starting_depth = 0

Retrieving data. Please wait...
</pre>
Resulting Image:
[Cross Section Discrete Color](http://hypocenter.usc.edu/research/ucvmc/plots/cs_discrete.png)

### Show effect of smooth versus discrete color scale in plot_horizontal.py

### Show effect of smooth versus discrete color scale in plot_vs30_map.py
