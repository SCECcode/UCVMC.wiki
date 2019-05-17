In several plotting scripts, poisson data-type is a calculated value based on
Vp and Vs values. The equation used is from 

https://www.glossary.oilfield.slb.com/en/Terms/p/poissons_ratio.aspx

Following is a series of plots of same parameters with different data-type,

<pre>
./plot_horizontal_slice.py -b 33.35,-118 -u 34.35,-117 -e 1000 -d vs -c cvmh -a s -s 0.
01 -o testPoissonValues_vs.png
</pre>

[<img src="![](https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/testPoissonValues_vs.png)" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/testPoissonValues_vs.png)

<pre>
./plot_horizontal_slice.py -b 33.35,-118 -u 34.35,-117 -e 1000 -d vp -c cvmh -a s -s 0.
01 -o testPoissonValues_vp.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/testPoissonValues_vp.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/testPoissonValues_vp.png)

<pre>
./plot_horizontal_slice.py -b 33.35,-118 -u 34.35,-117 -e 1000 -d density -c cvmh -a s 
-s 0.01 -o testPoissonValues_density.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/testPoissonValues_density.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/testPoissonValues_density.png)

<pre>
./plot_horizontal_slice.py -b 33.35,-118 -u 34.35,-117 -e 1000 -d poisson -c cvmh -a sd 
-s 0.01 -o testPoissonValues_poisson_sd.png
</pre>
[<img src="https://github.com/SCECcode/UCVMC/blob/master/documentation/plots/testPoissonValues_poisson_sd.png" width="300" height="300" />](http://github.com/SCECcode/UCVMC/blob/master/documentation/plots/testPoissonValues_poisson_sd.png)