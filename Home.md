The SCEC Unified Community Velocity Model (UCVMC) software is used to access information, including estimated Vp and Vs seismic wave velocities and density, about the earth's crust. This is the software repository for the C language version of the software. 

UCVMC provides seismic velocity information for several California regions. Seismic velocities of rocks and sediments at shallow depths determine how strongly an area will shake. By assigning velocities to rock types in the 3-D geologic model, geologists can gain an understanding of the extent of areas of low shear velocity that are most likely to experience localized strong shaking and future earthquake damage. An important application for the models accessible through UCVM is for use in computer simulations of California earthquakes.

The map below shows the coverage regions for currently supported California velocity models that are accessible through UCVMC. Each of the models shown is considered a regional velocity model. Typically the models return values down about to about 50km or 100km, but most models are undefined below 100km. For earth material properties below 100km, global seismic velocity models, such as the Preliminary Earth Reference Model (PREM) are probably more appropriate.

![Coverage Regions for registered CVMs.](http://scec.usc.edu/scecwiki/images/c/ca/UCVM_Models_paper.png)
Map shows coverage region for California CVMs registered into UCVMC. Coverage region for UCVM 2D maps (cyan) overlayed upon regions of various California 3D velocity models (CVM-S4: red,  CVM-S4 geotechnical regions: Red Polygons, CVM-H high resolution: small blue, CVM-H low resolution: larger blue, USGS High Resolution Bay Area: small white, USGS Low Resolution Bay Area: larger white)

UCVMC currently builds on Linux systems with GNU software stack including automake tools, C and Fortran compilers, and Python 2.7 distribution.

UCVMC was developed with support from National Science Foundation (NSF), US Geological Survey (USGS), and other sources. Previous versions of UCVMC software and documentation are available on a SCEC website at [UCVM Github Wiki](https://github.com/SCECcode/UCVMC/wiki). Additional, documentation on previous version of the UCVMC software are posted on a SCEC website at [SCEC UCVM Documentation](http://scec.usc.edu/scecpedia/UCVMC)

For software support, please email software@scec.usc.edu