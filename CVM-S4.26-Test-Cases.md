###CVM-S4.26
CVM-S4.26 is a southern California seismic velocity model. En Jui Lee and Po Chen developed CVM-S4.26 using full 3D tomographic techniques (F3DT). Lee and Chen based their starting CVM on the SCEC CVM version 4, which is the forth version of a SCEC rule-based southern California velocity model (Kohler et al., 2005). They used CVM-S4 as a starting model, on a 500 meter resolution for a 400km x 400km region of southern California. The tomography processing improved the earth structure model each iteration, using both well-observed minor earthquakes, and ambient noise techniques (Lee E., et al., 2014).

The inversion results are defined on a grid-based rectangular volume, represention a large region of southern California from 0 depth down to about 50km. This model can be accessed through UCVM standard query interface, including the command line ./ucvm_query.py script. The UCVM query software will return material properties for locations between CVM-S4.26 grid points using tri-linear interpolation of values on grid points nearest the given location.

### test no background model for cvm-s4.26
Pick a point outside the cvm-s4.26 area and show it return no data.

### test cvms-4.26 model ends at specific depth
pick a point indies model, but below depth to show no data below max

### Plot a surface image to see min Vs is near 900m/s
Use a plotting program, show the Min Vs in Los Angeles region.