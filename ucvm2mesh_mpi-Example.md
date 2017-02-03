### Example UCVM2Mesh
ucvm can be used to generate large meshes. a parallel version of the meshing code is used to speed up the process. The required configuration is more extensive than other ucvm commands. A working example of a ucvm2mesh_mpi program is provided below.

### Example mesh
The configuration below create the following mesh, using ucvm2mesh_mpi

### Submitting job on Titan

Notice: ucvm2mesh-mpi is meant to be run as a MPI job, not as a standalone executable.
The command ucvm2mesh-mpi generates a mesh in either IJK-12, IJK-20, IJK-32, or SORD format. Unlike its serial version, ucvm2mesh this command can use multiple cores to generate the mesh. It does so by reading in the specifications in a given configuration file.
This mesh can then be used in forward 3D wave propagation simulation software such as AWP-ODC.
mpirun -np 768 ucvm2mesh-mpi -f ./ucvm2mesh_example.conf

### configuration file
<pre>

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
</pre>

Older, but more detailed documentation on ucvm2mesh is posted on a SCEC website at:
[UCVM Documentation](https://scec.usc.edu/scecpedia/UCVM_13.9.0_User_Guide#ucvm2mesh_Configuration_File_Format)