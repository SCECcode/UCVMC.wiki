### Testing ucvm2mesh-mpi and ucvm2mesh
There are two mesh building codes in UCVMC, a serial version and a mpi-based version. They both use the same configuration files, but the serial version ignores information about the cores.

ucvm2mesh and ucvm2mesh-mpi utilities are advanced features of ucvm and the documentation is limited. In this section, we describe several details of ucvm2mesh that may help these advanced users get useful results from this code.

### General Information


### mesh utilities
Meshing utilities in UCVM include
- mesh-strip field from ijk32 to make an ijk12 output file.
- mesh-op seems to combine (or difference) two meshes
- mesh-check will look for negative values and other problems

### mesh-check
-bash-4.2$ ../ucvmc/bin/mesh-check mesh_cvmsi_ijk32_2000m_mpi.media IJK-32
Record size is 32 bytes
Opening input file mesh_cvmsi_ijk32_2000m_mpi.media
Checked 2380800 vals total