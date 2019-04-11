### Introduction
The SCEC Unified Community Velocity Model (UCVM) software is used to access information, including estimated Vp and Vs seismic wave velocities and density, about the earth's crust. This is the software repository for the C language version of the software. 

UCVM provides seismic velocity information for several California regions. Seismic velocities of rocks and sediments at shallow depths determine how strongly an area will shake. By assigning velocities to rock types in the 3-D geologic model, geologists can gain an understanding of the extent of areas of low shear velocity that are most likely to experience localized strong shaking and future earthquake damage. An important application for the models accessible through UCVM is for use in computer simulations of California earthquakes.

The map below shows the coverage regions for currently supported California velocity models that are accessible through UCVMC. Each of the models shown is considered a regional velocity model. Typically the models return values down to about 50km or 100km, but most models are undefined below 100km. For earth material properties below 100km, global seismic velocity models, such as the Preliminary Earth Reference Model (PREM), are possible alternative models.

![Coverage Regions for registered CVMs.](http://hypocenter.usc.edu/research/ucvmc/V19_4/wiki/images/coverage.png)

Map shows coverage region for California CVMs registered into UCVMC.
Coverage region for UCVM 2D maps (yellow) overlayed upon regions of various California 3D velocity models (CVM-S4: red, CVM-S4 geotechnical regions: red polygons, CVM-H high resolution: small light blue square, CVM-H low resolution: larger light blue square, USGS High Resolution Bay Area: small white rectangle, USGS Low Resolution Bay Area: large white rectangle, CVM-S4.26, CVM-S4.26M01: green, CCA 06: small yellow, CS17.3, CS17.3-H: large orange rectangle, Havard San Joaquin Basin Model: small orange rectangle, Havard Santa Maria Basin Model: orange square, CS18.5 Cypershake Study's Tiled Velocity Model: blue) : ![Coverage.kml](http://hypocenter.usc.edu/research/ucvmc/V19_4/wiki/images/coverage.kml)


UCVM v17.1.0 builds on Linux systems with GNU software stack including automake tools, C and Fortran compilers, and Python 2.7 distribution.

UCVM was developed with support from National Science Foundation (NSF), US Geological Survey (USGS), and other sources. UCVM software and documentation are available on the SCEC github wiki at [UCVM Github Wiki](https://github.com/SCECcode/UCVMC/wiki). 

### Preferred Reference
If you use the UCVM software in your research, please include a reference our UCVM publication in your research papers. References help us obtain continued financial support for the development of this software. The preferred reference for the UCVM software is:

Small, P., Gill, D., Maechling, P. J., Taborda, R., Callaghan, S., Jordan, T. H., Ely, G. P., Olsen, K. B., and
Goulet, C. A. (2017). The SCEC Unified Community Velocity Model Software Framework. Seismological Research
Letters, 88(5). https://doi.org/doi:10.1785/0220170082

### Additional Information on Previous Versions
Additional documentation on previous versions of the UCVMC software is posted on a SCEC website at [SCEC UCVM Documentation](http://scec.usc.edu/scecpedia/UCVMC)

### Software Support
For software support, please email software@scec.usc.edu