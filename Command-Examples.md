## ucvm_query

Usage: ucvm_query [-m models] [-c coordtype] [-f config] < file.in > file.out

<pre>
Flags:
	-h This help message.
	-m Comma delimited list of crustal/GTL models to query in order
	   of preference.
	-c Z coordinate mode: geo-depth (gd, default), geo-elev (ge).
	-f Configuration file. Default is ./ucvm.conf.
	-v Display model version information only.

Input format is:
	lon lat Z(meters) (e.g. -118.00 34.00 0.0)

Output format is:
        lon lat Z elevation vs30_from_Map cvm_name cvm_vp(m/s) cvm_vs(m/s) cvm_rho(kg/m3) gtl_name gtl_vp gtl_vs gtl_rho combining_algorithm_name combined_vp combined_vs combined_rho
</pre>

## Plot_Cross_Section:
run from utilities directory

<pre>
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
</pre>

## ucvm_query
Run from UCVMC installation directory. This is not the source directory which is used to build the code. This is the targe installation directory, which the user provides on the command line during the ./ucvm_setup.py script.

-bash-4.2$ ./bin/basin_query -f ./conf/ucvm.conf -m cvmsi < ./tests/test_latlons.txt > ./test_results.txt

returns



## basin_query
The input file to the basin_query is slightly different. It does not include the depth, only the lat/lon.

-bash-4.2$ ./bin/basin_query -f ./conf/ucvm.conf -m cvmsi -v 2500 < ./tests/test_latlonsonly.txt > ./basin_query_results.txt

returns
 -118.0000    34.0000   1940.000   4660.000