To use the UCVM plotting utilities:

### UCVM Installation Diretory
Move to the UCVMC installation directory. This is the target directory where the codes and models were installed. It is not the same as the CUVMC source directory. The UCVM souce directory contains the source codes and utilities needed to build the UCVM software and the models. Everything needed to run UCVMC is transffered over to the installation directory when UCVM is built. The source directory can be deleted to save disk space, unless the user plans to modify the source code, add new CVMs.

Examples:
*  source_directory: /home/scec-00/maechlin/icvm/rc6/UCVMC

<pre>
-bash-4.2$ pwd
/home/scec-00/maechlin/icvm/rc6/UCVMC
-bash-4.2$ ls
aclocal.m4	conf	       COPYING		    install_results.txt  Makefile.am  pbs	  setup_log.sh	ucvm_setup.py
AUTHORS		config.log     examples		    largefiles		 Makefile.in  README	  simplejson	utilities
autom4te.cache	config.status  INSTALL		    LICENSE		 man	      README.md   src		work
aux-config	configure      install_inputs.txt   m4			 model	      scripts	  system.list
ChangeLog	configure.ac   install_outputs.txt  Makefile		 NEWS	      setup.list  test
</pre>


*  installation_directory: /home/scec-00/maechlin/t1
Installation Directory contents:
<pre>
-bash-4.2$ pwd
/home/scec-00/maechlin/t1
-bash-4.2$ ls
bin  conf  include  lib  man  model  tests  utilities
</pre>



### Commands
Plotting routines are in the installation utilities directory

<pre>
-bash-4.2$ pwd
/home/scec-00/maechlin/t1
-bash-4.2$ cd utilities
-bash-4.2$ pwd
/home/scec-00/maechlin/t1/utilities
-bash-4.2$ ls
make_mesh.py   plot_cross_section.py	 plot_vs30_map.py  plot_z25_map.py
make_plots.py  plot_horizontal_slice.py  plot_z10_map.py   pycvm
</pre>

### Commands
*  plot_cross_section.py
*  plot_vs30_map.py
*  plot_z25_map.py
*  plot_horizontal_slice.py
*  plot_z10_map.py

*  pycvm - utilities directory and library methods called by plotting scripts.
*  make_plots.py - A test script that generates a series of cross section plots for each supported model and one horizontal slice for cvmh:
<pre> 
#  cmd="./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 500 -h 500 -v 5 -d vs -a d -c cvmh"
#  cmd="./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 500 -h 500 -v 5 -d vs -a d -c cvms"
#  cmd="./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 500 -h 500 -v 5 -d vs -a d -c cvsi"
#  cmd="./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 500 -h 500 -v 5 -d vs -a d -c cvms5"
#  cmd="./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 500 -h 500 -v 5 -d vs -a d -c 1d"
#  cmd="./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 500 -h 500 -v 5 -d vs -a d -c 1dgtl"
#  cmd="./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 500 -h 500 -v 5 -d vs -a d -c bbp1d"
#  cmd="./plot_horizontal_slice.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0.1 -e 500 -d vs -a d -c cvmh"
</pre>

*  make_mesh.py
This utility

###Plotting help
<pre>
-bash-4.2$ ./make_plots.py -h
./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 500 -h 500 -v 5 -d vs -a d -c cvmh
Using parameters:

starting_depth = 0
data_type = vs
ending_depth = 500
vertical_spacing = 5
lat2 = 34.0
horizontal_spacing = 500
color = d
lon1 = -118.75
lat1 = 34.0
cvm_selected = cvmh
lon2 = -117.5

Retrieving data. Please wait...
 : cannot connect to X server localhost:10.0
./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 500 -h 500 -v 5 -d vs -a d -c cvms
Using parameters:

starting_depth = 0
data_type = vs
ending_depth = 500
vertical_spacing = 5
lat2 = 34.0
horizontal_spacing = 500
color = d
lon1 = -118.75
lat1 = 34.0
cvm_selected = cvms
lon2 = -117.5

Retrieving data. Please wait...
 : cannot connect to X server localhost:10.0
./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 500 -h 500 -v 5 -d vs -a d -c cvsi
Using parameters:

starting_depth = 0
data_type = vs
ending_depth = 500
vertical_spacing = 5
lat2 = 34.0
horizontal_spacing = 500
color = d
lon1 = -118.75
lat1 = 34.0
cvm_selected = cvsi
lon2 = -117.5

Retrieving data. Please wait...
Traceback (most recent call last):
  File "./plot_cross_section.py", line 204, in <module>
    d.plot(data_type)
  File "/home/scec-00/maechlin/t1/utilities/pycvm/pycvm/cross_section.py", line 128, in plot
    self.getplotvals()
  File "/home/scec-00/maechlin/t1/utilities/pycvm/pycvm/cross_section.py", line 90, in getplotvals
    data = u.query(point_list, self.cvm)
  File "/home/scec-00/maechlin/t1/utilities/pycvm/pycvm/common.py", line 342, in query
    properties.append(MaterialProperties.fromUCVMOutput(line))
  File "/home/scec-00/maechlin/t1/utilities/pycvm/pycvm/common.py", line 246, in fromUCVMOutput
    return cls(new_line[14], new_line[15], new_line[16])
IndexError: list index out of range
./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 500 -h 500 -v 5 -d vs -a d -c cvms5
Using parameters:

starting_depth = 0
data_type = vs
ending_depth = 500
vertical_spacing = 5
lat2 = 34.0
horizontal_spacing = 500
color = d
lon1 = -118.75
lat1 = 34.0
cvm_selected = cvms5
lon2 = -117.5

Retrieving data. Please wait...
 : cannot connect to X server localhost:10.0
./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 500 -h 500 -v 5 -d vs -a d -c 1d
Using parameters:

starting_depth = 0
data_type = vs
ending_depth = 500
vertical_spacing = 5
lat2 = 34.0
horizontal_spacing = 500
color = d
lon1 = -118.75
lat1 = 34.0
cvm_selected = 1d
lon2 = -117.5

Retrieving data. Please wait...
 : cannot connect to X server localhost:10.0
./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 500 -h 500 -v 5 -d vs -a d -c 1dgtl
Using parameters:

starting_depth = 0
data_type = vs
ending_depth = 500
vertical_spacing = 5
lat2 = 34.0
horizontal_spacing = 500
color = d
lon1 = -118.75
lat1 = 34.0
cvm_selected = 1dgtl
lon2 = -117.5

Retrieving data. Please wait...
Traceback (most recent call last):
  File "./plot_cross_section.py", line 204, in <module>
    d.plot(data_type)
  File "/home/scec-00/maechlin/t1/utilities/pycvm/pycvm/cross_section.py", line 128, in plot
    self.getplotvals()
  File "/home/scec-00/maechlin/t1/utilities/pycvm/pycvm/cross_section.py", line 90, in getplotvals
    data = u.query(point_list, self.cvm)
  File "/home/scec-00/maechlin/t1/utilities/pycvm/pycvm/common.py", line 342, in query
    properties.append(MaterialProperties.fromUCVMOutput(line))
  File "/home/scec-00/maechlin/t1/utilities/pycvm/pycvm/common.py", line 246, in fromUCVMOutput
    return cls(new_line[14], new_line[15], new_line[16])
  File "/home/scec-00/maechlin/t1/utilities/pycvm/pycvm/common.py", line 201, in __init__
    raise TypeError("Vp must be a number.")
TypeError: Vp must be a number.
./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 500 -h 500 -v 5 -d vs -a d -c bbp1d
Using parameters:

starting_depth = 0
data_type = vs
ending_depth = 500
vertical_spacing = 5
lat2 = 34.0
horizontal_spacing = 500
color = d
lon1 = -118.75
lat1 = 34.0
cvm_selected = bbp1d
lon2 = -117.5

Retrieving data. Please wait...
 : cannot connect to X server localhost:10.0
./plot_horizontal_slice.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0.1 -e 500 -d vs -a d -c cvmh
Using parameters:

lat1 = 34.0
data_type = vs
lat2 = 34.0
color = d
spacing = 0.1
cvm_selected = cvmh
depth = 500
lon1 = -118.75
lon2 = -117.5

Retrieving data. Please wait...
 : cannot connect to X server localhost:10.0
</pre>