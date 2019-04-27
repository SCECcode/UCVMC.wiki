
### Plotting Tools Overview
Current UCVMC plotting scripts combine several function into specialized plotting scripts. The user defines a region of interest, usually by defining the bottom point (southern and western most) lat,lon and then an upper point (the northern, and most eastern point), and resolution information. Then the plotting scripts discritized the region, determined a collection of lat,lons, depths to query the model. Then for each geographical point, it queries the selected model or models through UCVM, and collects the returned values. It then calls a matplotlib script to display the plots or save it into a file. The colors in the plots show how some velocity model parameter such as Vp, Vs, or rho varies throughout the region.

Since the plotting scripts call the velocity models for each point, the script can take time to run. If you specify a highly detailed plot, the script can take several minutes before it produces an image. It is often worthwhile to plot a lower resolution version of the desired image, confirm that the plot looks right, then specify a high resolution version, because high resolution version can take a long time to run.

Examples of how the scripts can be called to produce plots are shown below. In each case, the scripts were after UCVMC was installed, and all the tests invoked by the "make check" passed. In each case, the scripts were called from the installation_dir/utilities directory but maybe called otherwise if installation_dir is
supplied on command line.

### Exporting X-windows to client computer
If you are running UCVM on a remote system, the plotting scripts will try to return the image to your computer using Xwindows unless an output filename is supplied. For you to see the resulting plots remotely, you need to enable your computer to accept incoming Xwindows displays. The following steps may help you run the plotting scripts on remote computers and display the images remotely.

First, ssh into the remote UCVM system using xwindows

Unless you are logged into a terminal on a Linux system where UCVMC is installed, you may need to ssh into the UCVM server and export the Xwindows to your local display. As one example, I can ssh from my Mac into a linux server with the following command. I need to have a xwindows client installed on my local Mac. The program I used on a Mac running Sierra is XQuartz. On the local laptop you may need to Comment out any export DISPLAY commands in your .bash_profile. You may also need to grant permission to startup xwindows on your local system by typing:

%xhost +

Then, ssh into the UCVM server, with this command:

%ssh -X username@hpc.usc.edu

%ssh -Y username@hpc-login2.usc.edu

Then, once logged into the remote server, you can test your xwindows connection, by exporting a simple Xwindow application. On most linux systems, you can type:

% xclock

If this program runs, on the remote system, and clock is displayed on your local system, you xwindows are working properly and UCVMC plots should be exported correctly. You can close the clock, it is not needed for UCVMC plotting.

### Running plotting scripts
In a correctly installed UCVM system, the user runs the plotting scripts by moving into the installation_dir/utilities. This is the subdirectory that contains the python plotting scripts. 

There are two ways to run the plotting scripts. In the first, the user invokes the script without any parameters, and the script prompts the user for each required parameters.

In the second way of running the scripts, the user invokes the script and defines the required parameters on the command line. This is more effiecent and makes it possible to script multiple plots, and repeat plots, without requiring the user to type information into a terminal window. The command line tends to reduce entry errors when creating multiple plots. The examples below use the command line parameter approach.

###plot_horizontal.py
Usage:
<pre>
    print "Plots a horizontal slice given two bounding latitude and longitude co-ordinates,"
    print "the CVM to plot, and a couple of other settings."
    print "\nValid arguments:"
    print "\t-b, --bottomleft: bottom-left latitude, longitude (e.g. 34,-118)"
    print "\t-u, --upperright: upper-right latitude, longitude (e.g. 35,-117)"
    print "\t-s, --spacing: grid spacing in degrees (typically 0.01)"
    print "\t-e, --depth: depth for horizontal slice in meters (e.g. 1000)"
    print "\t-d, --datatype: either 'vs', 'vp', 'rho', or 'poisson', without quotation marks"
    print "\t-c, --cvm: one of the installed velocity models"
    print "\t-a, --scale: color scale, either 's' for smooth or 'd' for discretized, without quotes"
    print "UCVM %s\n" % VERSION
</pre>
The following command will produce a horizontal plot that will appear on your local screen.
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a s -c cvmh -o abc.png
<pre>
-
Using parameters:

lat1 = 33.5
data_type = vs
lat2 = 34.5
color = s
spacing = 0.1
cvm_selected = cvmh
depth = 500
lon1 = -118.75
lon2 = -117.5

Retrieving data. Please wait...
</pre>
The resulting plot is posted on a SCEC website at:
[plot_horizontal.py](http://hypocenter.usc.edu/research/ucvmc/plots/cvmh_vs_500m.png)

The following command will produce a horizontal slice of Vp from cvmh
<pre>
-bash-4.2$ ./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vp -a d -c cvmh
Using parameters:

lat1 = 33.5
data_type = vp
lat2 = 34.5
color = d
spacing = 0.1
cvm_selected = cvmh
depth = 500
lon1 = -118.75
lon2 = -117.5

Retrieving data. Please wait...

</pre>
The resulting plot is posted on a SCEC website at:
[plot_horizontal.py](http://hypocenter.usc.edu/research/ucvmc/plots/cvmh_vp_500m.png)


The following command will produce a horizontal slice from cvms-4
<pre>
-bash-4.2$ ./plot_horizontal_slice.py -b 34,-118 -u 35,-117 -s 0.01 -e 1000 -d vs -c cvms -a d
Using parameters:

lat1 = 34
data_type = vs
lat2 = 35
cvm_selected = cvms
spacing = 0.01
color = d
depth = 1000
lon1 = -118
lon2 = -117

Retrieving data. Please wait...
</pre>
The resulting plot is posted on a SCEC website at:
[plot_horizontal_slice.py example result](http://hypocenter.usc.edu/research/ucvmc/plots/cvms4_slice_1000m.png)

###plot_cross_section.py
Usage:
<pre>
    print "Plots a cross-section given two latitude, longitude points, a depth,"
    print "the CVM to plot, and a couple of other settings."
    print "\nValid arguments:"
    print "\t-s, --starting: starting depth for cross-section (meters)"
    print "\t-e, --ending: ending depth for cross-section (meters)"
    print "\t-h, --horizontal: horizontal spacing for cross-section (meters)"
    print "\t-v, --vertical: vertical spacing for cross-section (meters)"
    print "\t-d, --datatype: either 'vs', 'vp', 'rho', or 'poisson', without quotation marks"
    print "\t-c, --cvm: one of the installed CVMs"
    print "\t-a, --scale: color scale, either 's' for smooth or 'd' for discretized, without quotes"
    print "\t-o, --origin: origin latitude, longitude from which to start plot (e.g. 34,-118)"
    print "\t-f, --final: destination latitude, longitude to end plot (e.g. 35,-117)"
    print "UCVM %s\n" % VERSION

</pre>
The following command will produce a cross section plot.
<pre>
-bash-4.2$ ./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 5000 -h 500 -v 50 -d vs -a s -c cvmh
Using parameters:

starting_depth = 0
data_type = vs
ending_depth = 5000
vertical_spacing = 50
lat2 = 34.0
horizontal_spacing = 500
color = s
lon1 = -118.75
lat1 = 34.0
cvm_selected = cvmh
lon2 = -117.5
</pre>

The resulting plot is posted on a SCEC website at:
[plot_cross_section.py example result](http://hypocenter.usc.edu/research/ucvmc/plots/cvmh_cross_section.png)

and

<pre>
-bash-4.2$ ./plot_cross_section.py -b 34.0,-118.0 -u 35.0,-117.0 -h 100 -v 10 -d vs -c cvms -a d -s 0 -e 5000
Using parameters:

lat1 = 34.0
data_type = vs
lat2 = 35.0
cvm_selected = cvms
ending_depth = 5000
horizontal_spacing = 100
color = d
lon1 = -118.0
vertical_spacing = 10
lon2 = -117.0
starting_depth = 0
</pre>

The resulting plot is posted on a SCEC website at:
[plot_cross_section.py example result](http://hypocenter.usc.edu/research/ucvmc/plots/cvms_cross_section.png)

A cross section of the CVM-S4.26 model is produced with this command:
<pre>
-bash-4.2$ ./plot_cross_section.py -b 34.0,-118.75 -u 34.0,-117.5 -s 0 -e 500 -h 500 -v 5 -d vs -a d -c cvms5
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
</pre>

The resulting plot is posted on a SCEC website at:
[plot_cross_section.py example result](http://hypocenter.usc.edu/research/ucvmc/plots/cross_section_cvms4_26.png)


###plot_vs30_map.py
The following command will produce a plot showing Vs30 values across the region, based on vs30 calculation using the underlying model, rather than the topography and Vs30map provided by UCVM for calculating the GTL values.

<pre>
./plot_vs30_map.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -a s -c cvmh

Using parameters:

lat1 = 33.5
lat2 = 34.5
color = s
spacing = 0.1
cvm_selected = cvmh
lon1 = -118.75
lon2 = -117.5
</pre>

The resulting plot is posted on a SCEC website at:
[plot_vs30_map.py example result](http://hypocenter.usc.edu/research/ucvmc/plots/cvmh_vs30_map.png)

### plot_z10_map.py
The following command will produce a z10 map, that shows depth to Vs1000m/s.

<pre>
./plot_z10_map.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -a s -c cvms -o z10_map.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/z10_map.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/z10_map.png)

<pre>
-bash-4.2$ ./plot_z10_map.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -c cvms
Using parameters:

lat1 = 33.5
lat2 = 34.5
cvm_selected = cvms
spacing = 0.1
lon1 = -118.75
lon2 = -117.5
</pre>

The resulting plot is posted on a SCEC website at:
[plot_z10_map.py example result](http://hypocenter.usc.edu/research/ucvmc/plots/cvms_z10_map.png)

### plot_z25_map.py
The following command will produce a z25 map, that shows depth to Vs2500m/s.

<pre>
./plot_z25_map.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -a s -c cvms -o z25_map.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/z25_map.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/z25_map.png)

-bash-4.2$ ./plot_z25_map.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -c cvms
Using parameters:

lat1 = 33.5
lat2 = 34.5
cvm_selected = cvms
spacing = 0.1
lon1 = -118.75
lon2 = -117.5
</pre>
The resulting plot is posted on a SCEC website at:
[plot_z25_map.py example result](http://hypocenter.usc.edu/research/ucvmc/plots/cvms_z25_map.png)

### make_plots.py Results
the make_plots scripts produces a plot for each cvm:

<pre>
./plot_horizontal_slice.py -b 30.5,-126.0 -u 42.5,-112.5 -s 0.05 -e 0.0 -d poisson -a s -c cs173h -o cs173h_poisson_map.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cs173h_poisson_map.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cs173h_poisson_map.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cvms -o cross-cvms.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cross-cvms.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cross-cvms.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cvmsi -o cross-cvmsi.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cross-cvmsi.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cross-cvmsi.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cvms5 -o cross-cvms5.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cross-cvms5.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cross-cvms5.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c 1d -o cross-1d.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cross-1d.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cross-1d.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c bbp1d -o cross-bbp1d.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cross-bbp1d.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cross-bbp1d.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cencal -o cross-cencal.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cross-cencal.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cross-cencal.png)

<pre>
./plot_cross_section.py -b 34.0,-122.00 -u 34.0,-117.5 -s 0 -e 2000 -h 500 -v 10 -d vs -a d -c cca -o cross-cca.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cross-cca.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/cross-cca.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cvmh -o horizontal-cvmh.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-cvmh.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-cvmh.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cvms -o horizontal-cvms.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-cvms.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-cvms.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cvmsi -o horizontal-cvmsi.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-cvmsi.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-cvmsi.png)


<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cvms5 -o horizontal-cvms5.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-cvms5.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-cvms5.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c 1d -o horizontal-1d.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-1d.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-1d.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c bbp1d -o horizontal-bbp1d.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-bbp1d.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-bbp1d.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cencal -o horizontal-cencal.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-cencal.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-cencal.png)

<pre>
./plot_horizontal_slice.py -b 33.5,-118.75 -u 34.5,-117.5 -s 0.1 -e 500 -d vs -a d -c cca -o horizontal-cca.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-cca.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/make_plots/horizontal-cca.png)

### Plot commands from the SRL paper
Paper Maps Commands:

<pre>
./plot_z10_map.py -b 33.65,-118.6 -u 34.125,-118.0 -s 0.01 -c cvms -o z10.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/srl/z10.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/srl/z10.png)

<pre>
./plot_cross_section.py -b 33.8875,-118.6 -u 33.8875,-118.0 -s 0 -e 2000 -h 50 -v 10 -d vs -a d -c cvmh -o cross.png
</pre>

[<img src="https://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/srl/cross.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/dev/documentation/plots/srl/cross.png)