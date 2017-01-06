## Plot_Cross_Section:
run from utilities directory

./plot_cross_section.py -b 34.0,-118.0 -u 35.0,-117.0 -h 100 -v 10 -d vs -c cvms -a d -s 0 -e 500

returns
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

## basin_query
run from bin directory

-bash-4.2$ ./basin_query -f ../conf/ucvm.conf -m cvmsi -v 2500 < ../tests/cvms_input.txt

returns
 -118.0000    34.0000   1940.000   4660.000