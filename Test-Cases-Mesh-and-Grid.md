## ...UNDER REVIEW...

## ${UCVM_INSTALL_PATH}/utilities

### Tool commands

* makegrid.sh - A tool that creates an ASCII grid file with 3272481 mesh points and writes it to file grd.out
* makemapgrid.py - A tool that generate a set of grid points and retrieve material properties with ucvm_query and write the result to a txt file

The ucvm_bin/utilities directory contains couple of utility tools

### TEST commands

The ucvm_bin/utilities directory contains several test scripts
* make_plots.py - A test script that generates a series of cross section plots for each supported model and one horizontal slice for cvmh
* make_mesh.py - A script that query installed crustal models and time how long it takes to populate a given large grid
* make_bicolor_plots.py - A test script that create elevation cross sections and cross sections plots and also horizontal plots with different gating threshold to showcase the bicolor color scale
* make_density_plots.py - A test script that generates grid points and make density plots for different model
* make_norcal_plots.py - A test script that creates horizontal map plots of varying depth from 0m to 4000m with cencal,cca,cvmsi
* make_scatter_plots.py - A test script that generates grid points and make scatter plots for different models

### make_plots.py Results

This script produces a plot for each cvm:

<pre>
./plot_horizontal_slice.py -b 30.5,-126.0 -u 42.5,-112.5 -s 0.05 -e 0.0 -d poisson -a s -c cs173h -o cs173h_poisson_map.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cs173h_poisson_map.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cs173h_poisson_map.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cvmh -o cross-cvmh.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvmh.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvmh.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cvms -o cross-cvms.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvms.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvms.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cvmsi -o cross-cvmsi.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvmsi.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvmsi.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cvms5 -o cross-cvms5.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvms5.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cvms5.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c 1d -o cross-1d.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-1d.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-1d.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c bbp1d -o cross-bbp1d.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-bbp1d.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-bbp1d.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cencal -o cross-cencal.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cencal.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cencal.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cca -o cross-cca.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cca.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/cross-cca.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cvmh -o horizontal-cvmh.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvmh.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvmh.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cvms -o horizontal-cvms.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvms.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvms.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cvmsi -o horizontal-cvmsi.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvmsi.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvmsi.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cvms5 -o horizontal-cvms5.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvms5.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cvms5.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c 1d -o horizontal-1d.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-1d.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-1d.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c bbp1d -o horizontal-bbp1d.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-bbp1d.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-bbp1d.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cencal -o horizontal-cencal.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cencal.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cencal.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cca -o horizontal-cca.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cca.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_plots/horizontal-cca.png)


### make_bicolor_plot.py Result

The following commands will produce plots in bi-color colormap with user selected gating point (default is 2500m)

<pre>
./plot_cross_section.py -b 35.21,-121 -u 35.21,-118 -c cca -s 0 -e 5000 -v 100 -h 1000 -g 2.5 -a b -d vs -o cross_section_cca_bi.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bicolor/cross_section_cca_bi.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bicolor/cross_section_cca_bi.png)

<pre>
./plot_elevation_cross_section.py -b 35.21,-121 -u 35.21,-118 -h 1000 -v -100 -d vs -c cca -a b -s 1000 -e -4000 -g 2.5 -o cross_section_elevation_cca_b.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bicolor/cross_section_elevation_cca_b.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bcolor/cross_section_elevation_cca_bi.png)

<pre>
./plot_cross_section.py -c cvmh -s 0 -e 5000 -v 100 -h 1000 -g 2.5 -a b -d vs -b 35.21,-121 -u 35.21,-118 -o cross_section_cvmh_bi.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bicolor/cross_section_cvmh_bi.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bcolor/cross_section_cvmh_bi.png)

<pre>
./plot_horizontal_slice.py -b 34.21,-121.0 -u 36.21,-118 -s 0.05 -e 200 -d vs -a b -c cca -o horizontal_cca_vs_bi.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bicolor/horizontal_cca_vs_bi.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bcolor/horizontal_cca_vs_bi.png)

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

[Test Grid Coverage Region](http://github.com/SCECcode/UCVMC/blob/master/documentation/tests/testMeshGrid/Test_Grid_32M_Pts.png)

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