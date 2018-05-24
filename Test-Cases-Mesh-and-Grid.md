### Create a text file with ucvm_query return values for a map-based horizontal slice
<pre>
-bash-4.2$ ./plot_map_grid.py -b 30.5,-126.0 -u 42.5,-112.5 -s 1.00 -c cencal,cca,cvmsi -e 100.0 -o norcal_z10_map.txt
Using parameters:

lat1  =  30.5
lat2  =  42.5
cvm_selected  =  cencal,cca,cvmsi
spacing  =  1.00
outfile  =  norcal_z10_map.txt
depth  =  100.0
lon1  =  -126.0
lon2  =  -112.5

Retrieving data. Please wait...
Writing to output file:norcal_z10_map.txt

Traceback (most recent call last):
  File "./plot_map_grid.py", line 189, in <module>
    h.plot(filename=outfile, meta=meta)
  File "/home/scec-00/maechlin/ucvmc185/utilities/pycvm/pycvm/map_grid_horizontal_slice.py", line 86, in plot
    for line in data:


</pre>

The ucvm_bin/utilities directory contains two test scripts
*  ./make_plots.py
*  ./make_mesh.py


### UCVM Installation Diretory
To use the UCVM plotting utilities, move to the UCVMC installation directory. This is the target directory where the codes and models were installed. It is not the same as the CUVMC source directory. The UCVM souce directory contains the source codes and utilities needed to build the UCVM software and the models. Everything needed to run UCVMC is transffered over to the installation directory when UCVM is built. The source directory can be deleted to save disk space, unless the user plans to modify the source code, add new CVMs.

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

### User Commands
*  plot_cross_section.py
*  plot_vs30_map.py
*  plot_z25_map.py
*  plot_horizontal_slice.py
*  plot_z10_map.py

### Utility Commands
*  pycvm - utilities directory and library methods called by plotting scripts.


### Test Commands
*  make_plots.py - A test script that generates a series of cross section plots for each supported model and one horizontal slice for cvmh:
<pre>
cmd=./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cvmh
cmd=./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cvms
cmd=./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cvmsi
cmd=./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cvms5
cmd=./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c 1d
cmd=./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c bbp1d
cmd=./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cencal
cmd=./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cvms
cmd=./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cvmsi
cmd=./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cvms5
cmd=./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c 1d
cmd=./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c bbp1d
cmd=./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cencal
</pre>

### makegrid.sh
This utility creates an ASCII grid file with 3272481 mesh points and writes it to file grd.out. This can take 30 minutes to complete when you run it.

*  Starting Directory: ucvm installation/utilities
*  Usage: ./make_grid.sh

The grd.out file is used as input to the make_mesh.py script. That script inputs the grd.out file and queries each velocity model for material properties at each of the grid points. It also times how long it takes to do each retrieve.

*  HOR_SPACING=0.1
*  VERT_SPACING=250
*  MIN_DEPTH=0
*  MAX_DEPTH=20000
*  MIN_LON=-130.0
*  MAX_LON=-110.0
*  MIN_LAT=26.0
*  MAX_LAT=46.0

*  [http://hypocenter.usc.edu/research/ucvmc/cross_sections/Test_Grid_32M_Pts.png Test Grid Coverage Region]

### make_mesh.py
This utility will input the out.grd file, and query each velocity model and time the results.

### Running make_mesh.py to Test Speed to populate grid from different CVM
* First, run the ./make_grid.sh script. This is a time consuming script that makes a mesh for a large region of western US. This will create an grd.out file that can be used in the next step.
* Seconds, run the ./make_mesh.py script, using the grd.out as input file like this:
*  ./make_mesh.py

This invokes commands like this one:

*  ../bin/ucvm_query -f ../conf/ucvm.conf -m %s < ../utilities/out.grd > mesh_%s.out

Inputs the out.grd file and creates and mesh_[cvm_name].out that has material properties assigned. The grid/mesh is 32 million points.

### Example Results (USC HPC Center)
<pre>
-bash-4.2$ ./make_mesh.py
../bin/ucvm_query -f ../conf/ucvm.conf -m bbp1d < ../utilities/out.grd > mesh_bbp1d.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model bbp1d : 99 seconds
../bin/ucvm_query -f ../conf/ucvm.conf -m 1d < ../utilities/out.grd > mesh_1d.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model 1d : 57 seconds
../bin/ucvm_query -f ../conf/ucvm.conf -m cvms < ../utilities/out.grd > mesh_cvms.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model cvms : 242 seconds
../bin/ucvm_query -f ../conf/ucvm.conf -m cvms5 < ../utilities/out.grd > mesh_cvms5.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model cvms5 : 76 seconds
../bin/ucvm_query -f ../conf/ucvm.conf -m cvmsi < ../utilities/out.grd > mesh_cvmsi.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model cvmsi : 267 seconds
../bin/ucvm_query -f ../conf/ucvm.conf -m cvmh < ../utilities/out.grd > mesh_cvmh.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model cvmh : 98 seconds
../bin/ucvm_query -f ../conf/ucvm.conf -m cencal < ../utilities/out.grd > mesh_cencal.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model cencal : 1016 seconds
</pre>
### Verify modifications to plotting scripts

###print -help for each script

###Check poission ratio plotting

###Check density plotting

###Check detection of regions outside of coverage

###check detection between background model and 3d model