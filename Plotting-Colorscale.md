### Colorscale 
The colorscale(-a) option in plotting script controls how to color and style the 
plot generated with matplotlib. Default colormap used is basemap.cm.GMT_seis and
default bound is between 0 to 5000 except for Vp where the bound is set between
0 to 8500.

<pre>
-a, --scale: color scale
</pre>

#### smooth scale
* s, for smooth scale
* s_r, for smooth scale with basemap.cm.GMT_seis_r
* sd, for smooth scale where bound is set with min and max of the dataset

#### discretized scale
* d, for discretized scale
* d_r, for discretized scale with basemap.cm.GMT_seis_r
* dd, for discretized scale where bound is set with min and max of the dataset
 
#### bi-color scale
* b, for bi-color scale (grey/red)

   The threshold or gating factor (default is 2.5) is controlled by the gating option (-g)

Using gating factor of 2.5,
<pre>
./plot_elevation_cross_section.py -b 35.21,-121 -u 35.21,-118 -h 1000 -v -100 -d vs -c cca -a b -s 1000 -e -4000 -g 2.5 -o cross_section_elevation_cca_b.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bicolor/cross_section_elevation_cca_b.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bcolor/cross_section_elevation_cca_bi.png)

Using gating factor of 3.0,
<pre>
./plot_elevation_cross_section.py -b 35.21,-121 -u 35.21,-118 -h 1000 -v -100 -d vs -c cca -a b -s 1000 -e -4000 -g 3.0 -o cross_section_elevation_cca_b_2.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bicolor/cross_section_elevation_cca_b_2.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/make_bcolor/cross_section_elevation_cca_bi_2.png)



