### Create grid file
Create a file with a list of grid points, lat,long depth.

### Create a mesh from the grid
Call each velocity model and time how long to populate material properties on the same size grid for each model.

<pre>
-bash-4.2$ ./make_mesh.py
../bin/ucvm_query -f ../conf/ucvm.conf -m bbp1d < ../utilities/out.grd > mesh_bbp1d.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model bbp1d : 89 seconds
../bin/ucvm_query -f ../conf/ucvm.conf -m 1d < ../utilities/out.grd > mesh_1d.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model 1d : 56 seconds
../bin/ucvm_query -f ../conf/ucvm.conf -m cvms < ../utilities/out.grd > mesh_cvms.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model cvms : 234 seconds
../bin/ucvm_query -f ../conf/ucvm.conf -m cvms5 < ../utilities/out.grd > mesh_cvms5.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model cvms5 : 55 seconds
../bin/ucvm_query -f ../conf/ucvm.conf -m cvmsi < ../utilities/out.grd > mesh_cvmsi.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model cvmsi : 253 seconds
../bin/ucvm_query -f ../conf/ucvm.conf -m cvmh < ../utilities/out.grd > mesh_cvmh.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model cvmh : 53 seconds
../bin/ucvm_query -f ../conf/ucvm.conf -m cencal < ../utilities/out.grd > mesh_cencal.out
Using Geo Depth coordinates as default mode.
Mesh extraction for model cencal : 868 seconds
</pre>