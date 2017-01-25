## ucvm_query
<pre>
NAME
     ucvm_query

SYNOPSIS
     ucvm_query [-h] [-f config] [-m model] [-c coordtype] [-p map] [-v] [-z zmin,zmax]

DESCRIPTION
     The command ucvm_query queries an installed velocity model to retreive its material properties 
     at a particular latitude and longitude.

     Any set of crustal and GTL velocity models may be selected and queried in order of preference. 
     Points may be queried by (lon,lat,dep) or (lon,lat,elev) and the coordinate conversions for 
     a particular model are handled transparently.

     Common Paramters

     -h       Displays the help message.

     -f       Location of the configuration file, config, that tells the program which velocity models are installed.

     -m       A comma-separated list of models to query.

     Less Used Parameters

     -c       Z-coordinate mode. Geo-depth (default) is "gd", 
              but queries can also be done by elevation as specified by "ge".

     -p       User-defined map of vs30 and elevation data.

     -v       Display model version information only.

     -z       Specifies depth range for gtl/crust interpolation.

EXAMPLE
     ucvm_query -f ../conf/ucvm.conf -m cvms

     Input format is:
          lon lat Z

     Output format is:
          lon lat Z surf vs30 crustal cr_vp cr_vs cr_rho gtl gtl_vp gtl_vs gtl_rho cmb_algo cmb_vp cmb_vs cmb_rho

     If running in interactive mode, please use Ctrl-D to end the input.

SEE ALSO
     basin_query(1)

Linux                                                   January 25, 2017                                                   Linux
</pre>
## basin_query
<pre>
NAME
     basin_query

SYNOPSIS
     basin_query [-h] [-f config-file] [-m model] [-v vs-threshold] [-p usermap] 
           [-z zmin,zmax] [-d max-depth] [-i interval] < file.in

DESCRIPTION
     The command basin_query allows you to retrieve the depth at which vs-threshold is first crossed. 
     By default, vs-threshold is set to be 1000m/s, but that can easily be changed.

     Common Paramters

     -f       Location of the UCVM configuration file. Typically, this is ../conf/ucvm.conf.

     -m       Model to query. Usually model is either cvms, cvmh, cvmsi, or cencal.

     -v       Vs threshold to use. By default this is 1000m/s, but other common values include 2500m/s and 3000m/s.

     Less Used Parameters

     -p       Custom vs30 and elevation map location.

     -z       Custom depth range for GTL/crust interpolation.

     -d       Maximum depth, in meters, to search. Default is 15000m.

     -i       Interval, in meters, go go by when searching for the depth. Default is 20m. 
              So basin_query will get the Vs value at 0m, 20m, 40m, and so on.

EXAMPLE
     basin_query -f ../conf/ucvm.conf -m cvms -v 2500

          Input: -118 34 Ctrl-D

          Output: -118.0000    34.0000   4780.000   4780.000

SEE ALSO
     ucvm_query(1)

Linux                                                      January 25, 2017                                                      
</pre>
## ucvm2mesh
<pre>
NAME
     ucvm2mesh

SYNOPSIS
     ucvm2mesh [-h] -f config

DESCRIPTION
     The command ucvm2mesh generates a mesh in either IJK-12, IJK-20, IJK-32, or SORD format.  
     It does so by reading in the specifications in a given configuration file, config.

     This mesh can then be used in forward 3D wave propagation simulation software such as AWP-ODC.

     -h       Displays the help message.

     -f       Uses configuration file, config.

EXAMPLE
     ucvm2mesh -f ./ucvm2mesh_example.conf

     Where ucvm2mesh_example.conf is:

     # List of CVMs to query
     ucvmlist=cvmh

     # UCVM conf file
     ucvmconf=../conf/kraken/ucvm.conf

     # Gridding cell centered or vertex
     gridtype=CENTER

     # Spacing of cells
     spacing=2000.0

     # Projection
     proj=+proj=utm +datum=WGS84 +zone=11
     rot=-40.0
     x0=-122.3
     y0=34.7835
     z0=0.0

     # Number of cells along each dim
     nx=384
     ny=248
     nz=25

     # Partitioning of grid among processors
     px=2
     py=2
     pz=5

     # Vs/Vp minimum
     vp_min=0
     vs_min=0

     # Mesh and grid files, format
     meshfile=/lustre/scratch/user/mesh_cvmh_ijk12_2000m.media
     gridfile=/lustre/scratch/user/mesh_cvmh_ijk12_2000m.grid
     meshtype=IJK-12

     # Location of scratch dir
     scratch=/lustre/scratch/user/scratch

SEE ALSO
     ucvm2mesh-mpi(1)

Linux                                                      January 25, 2017                                                      
</pre>

##ucvm2mesh-mpi

<pre>
NAME
     ucvm2mesh-mpi

SYNOPSIS
     ucvm2mesh-mpi [-h] -f config

DESCRIPTION
     Notice: ucvm2mesh-mpi is meant to be run as a MPI job, not as a standalone executable.

     The command ucvm2mesh-mpi generates a mesh in either IJK-12, IJK-20, IJK-32, or SORD format. 
     Unlike its serial version, ucvm2mesh this command can use multiple cores to generate the mesh.
     It does so by reading in the specifications in a given configuration file, config.

     This mesh can then be used in forward 3D wave propagation simulation software such as AWP-ODC.

     -h       Displays the help message.

     -f       Uses configuration file, config.

EXAMPLE
     mpirun -np [procs] ucvm2mesh-mpi -f ./ucvm2mesh_example.conf

     Where ucvm2mesh_example.conf is:

     # List of CVMs to query
     ucvmlist=cvmh

     # UCVM conf file
     ucvmconf=../conf/kraken/ucvm.conf

     # Gridding cell centered or vertex
     gridtype=CENTER

     # Spacing of cells
     spacing=2000.0

     # Projection
     proj=+proj=utm +datum=WGS84 +zone=11
     rot=-40.0
     x0=-122.3
     y0=34.7835
     z0=0.0

     # Number of cells along each dim
     nx=384
     ny=248
     nz=25

     # Partitioning of grid among processors
     px=2
     py=2
     pz=5

     # Vs/Vp minimum
     vp_min=0
     vs_min=0

     # Mesh and grid files, format
     meshfile=/lustre/scratch/user/mesh_cvmh_ijk12_2000m.media
     gridfile=/lustre/scratch/user/mesh_cvmh_ijk12_2000m.grid
     meshtype=IJK-12

     # Location of scratch dir
     scratch=/lustre/scratch/user/scratch

SEE ALSO
     ucvm2mesh(1)

Linux                                                      January 25, 2017
</pre>

* ucvm2etree.1
* ucvm2etree-sort-MPI.1
* ucvm2etree-merge-MPI.1
* ucvm2etree-extract-MPI.1
* mesh-strip-ijk.1
* mesh-op.1
* mesh-check.1
* grd_query.1
* grd2etree.1
* ecompact.1
* ecoalesce.1