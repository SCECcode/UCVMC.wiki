### Testing ucvm2mesh-mpi and ucvm2mesh
There are two mesh building codes in UCVMC, a serial version and a mpi-based version. They both use the same configuration files, but the serial version ignores information about the cores.

ucvm2mesh and ucvm2mesh-mpi utilities are advanced features of ucvm and the documentation is limited. In this section, we describe several details of ucvm2mesh that may help these advanced users get useful results from this code.

### General Information
- there a manual pages for many of the codes
- there is a compiled in 10000 node limit
- mesh format ijk32 includes qp, and qs values based on this formula /* Qp/Qs via Kim Olsen */
  qs = 50.0 * (vs / 1000.0);
  qp = 2.0 * qs;
- If the mesh types is invalid (e.g. missing dash), it runs, but never returns a mesh.
- output file creates a useful summary about the mesh which includes:
[0] Max Vp: 8530.947266 at
[0]	i,j,k : 237, 53, 14
[0] Max Vs: 5225.743652 at
[0]	i,j,k : 237, 54, 13
[0] Max Rho: 3174.164062 at
[0]	i,j,k : 119, 60, 15
[0] Min Vp: 500.000000 at
[0]	i,j,k : 127, 58, 0
[0] Min Vs: 500.000000 at
[0]	i,j,k : 127, 58, 0
[0] Min Rho: 1909.786255 at
[0]	i,j,k : 204, 110, 0
[0] Min Ratio: 1.000000 at
[0]	i,j,k : 127, 58, 0

### Test Case 1:
Confirm that the ucvm2mesh and ucvm2mesh-mpi produce the same results. Thhen print the mesh point using dumpgrid.py and compare the media files using diff.

Config: small region, no rotation, x=40,y=20,z=10 ,vertex center, 8000 pts, 1km spacing

The dumpgrid.py files are compared and there are no differences.
The *.media files are compared and there are no differences.

Possible Further Tests:
- Repeat the tests with each output format
- Repeat the test with rotation
- Repeat the test with large region


### Test Case 2:
Determine impact of center, and vertex settings in. Show that the query point changes slightly depending in this setting
Config A: Case A: small region, no rotation, x=40,y=20,z=10 ,vertex center, 1km spacing

The number of mesh points is the same for Center or Vertex. The dumpgrid.py shows that the mesh points are slightly different.
The results also show the indices order in the output file with fast x, y, z

Center result:
0, 0 : -117.994639, 34.004553
1, 0 : -117.983811, 34.004640
2, 0 : -117.972984, 34.004726

Vertex  result:
0, 0 : -118.000000, 34.000000
1, 0 : -117.989173, 34.000088
2, 0 : -117.978346, 34.000174


### Test case 3:
Establish the the x, y directions, with and without rotation. Run two small meshes, one rotation negative 90, and another
rotation postiive 90 degrees.

no rotation end points:
0, 0 : -117.994639, 34.004553
39, 19 : -117.573488, 34.178591

negative 90 rotation end points:
0, 0 : -117.994534, 33.995535
39, 19 : -117.785601, 33.64531

postive 90 rotation end points:
0, 0 : -118.005467, 34.004465
39, 19 : -118.216216, 34.354259

### Test Case 4:
Determine the impact of the ijk12, ijk32 options testing either IJK-12, IJK-20, IJK-32, or SORD format.
Compare size of grid files from ijk-12 and ijk-32 to start and then SORD format

On completion output file sizes are:
-rw-r--r--  1 maechlin scec     19K Mar 29 22:00 mesh_cvms5_ijk12_1000m_mpi.grid
-rw-r--r--  1 maechlin scec     94K Mar 29 22:00 mesh_cvms5_ijk12_1000m_mpi.media

-rw-r--r--  1 maechlin scec     19K Mar 29 22:02 mesh_cvms5_ijk32_1000m_mpi.grid
-rw-r--r--  1 maechlin scec    250K Mar 29 22:02 mesh_cvms5_ijk32_1000m_mpi.media

-rw-r--r--  1 maechlin scec     19K Mar 29 22:04 mesh_cvms5_sord_1000m_mpi.grid
-rw-r--r--  1 maechlin scec     32K Mar 29 22:05 mesh_cvms5_sord_1000m_mpi.media_rho
-rw-r--r--  1 maechlin scec     32K Mar 29 22:05 mesh_cvms5_sord_1000m_mpi.media_vp
-rw-r--r--  1 maechlin scec     32K Mar 29 22:05 mesh_cvms5_sord_1000m_mpi.media_vs

### Test Case 5:
Determine what happens if the mesh requests material properties from an undefined region. Indications are mesh extraction exits
Extract a mesh, with and without a background model. The background model test completes successfully.

Extract from cvms5 and then from cvms5,1d. The first extraction exits after building the grid file.
The second extraction, the one with 1D background model completes successfully.

### Test Case 6:
Confirm that a model with a background model extracts without existing. Use cvmsi as models.
Extraction completed without error, so models with background model complete without errors.


### Test Case 7:
Check the impact of setting min Vp and min Vs values. Run a model, with low VS values, with the min VS in
ucvm2mesh.conf to 0, which should turn off min Vs then use the minVs report in the ucvm2mesh output file to
identify the min VS in the mesh.


With MinVS and MinVS to to 0 (updated ucvm2mesh.conf to set min vp and min vs to 0)
[0] Max Vp: 8530.947266 at
[0]	i,j,k : 237, 53, 14
[0] Max Vs: 5225.743652 at
[0]	i,j,k : 237, 54, 13
[0] Max Rho: 3174.164062 at
[0]	i,j,k : 119, 60, 15
[0] Min Vp: 283.636932 at
[0]	i,j,k : 204, 110, 0
[0] Min Vs: 138.720001 at
[0]	i,j,k : 194, 82, 0
[0] Min Rho: 1909.786255 at
[0]	i,j,k : 204, 110, 0
[0] Min Ratio: 1.414214 at
[0]	i,j,k : 125, 62, 0


With MinVS and MinVP set to 200 (This result re-used from test case 6)
[0] Max Vp: 8530.947266 at
[0]	i,j,k : 237, 53, 14
[0] Max Vs: 5225.743652 at
[0]	i,j,k : 237, 54, 13
[0] Max Rho: 3174.164062 at
[0]	i,j,k : 119, 60, 15
[0] Min Vp: 200.000000 at
[0]	i,j,k : 127, 58, 0
[0] Min Vs: 200.000000 at
[0]	i,j,k : 127, 58, 0
[0] Min Rho: 1909.786255 at
[0]	i,j,k : 204, 110, 0
[0] Min Ratio: 1.000000 at
[0]	i,j,k : 127, 58, 0


For the top case, it looks like the min Vp is above 200m/s. the min Vs is 194 which should be removed if min Vs is set to 200.

In the second case, the min Vs is set to 200. However the min Vp is also set to 200. So, this shows there are rules in ucvm min Vs processing that maintains a reasonable Vp, Vs ratio, which is: /* Apply min Vs */
if (vs < vs_min)
{
	vs = vs_min;
	vp = vp_min;
}



### Test Case 8:
Describe the differences between the data formats IJK12, IJK20, IJK32, and SORD
<pre>

#define MAX_MESH_FORMATS 5

typedef enum mesh_format_t { MESH_FORMAT_UNKNOWN = 0,
			     MESH_FORMAT_IJK12,
			     MESH_FORMAT_IJK20,
			     MESH_FORMAT_IJK32,
			     MESH_FORMAT_SORD} mesh_format_t;


extern const int MESH_FORMAT_LENS[MAX_MESH_FORMATS];
extern const char* MESH_FORMAT_NAMES[MAX_MESH_FORMATS];


typedef struct mesh_ijk32_t {
  int i;
  int j;
  int k;
  float vp;
  float vs;
  float rho;
  float qp;
  float qs;
} mesh_ijk32_t;

typedef struct mesh_ijk20_t {
  float vp;
  float vs;
  float rho;
  float qp;
  float qs;
} mesh_ijk20_t;

typedef struct mesh_ijk12_t {
  float vp;
  float vs;
  float rho;
} mesh_ijk12_t;

typedef struct mesh_sord_t {
  float val;
} mesh_sord_t;
</pre>

Then the write statements are:

  case MESH_FORMAT_IJK12:
    ptr1_ijk12 = (mesh_ijk12_t *)node_buf_serial1;
    for (i = 0; i < node_count; i++) {
      ptr1_ijk12[i].vp = nodes[i].vp;
      ptr1_ijk12[i].vs = nodes[i].vs;
      ptr1_ijk12[i].rho = nodes[i].rho;
    }
    if (fwrite(node_buf_serial1, meshrecsize_serial, node_count,
	       meshfp1) != node_count) {
      fprintf(stderr, "Failed to write to mesh file\n");
      return(1);
    }
    break;
  case MESH_FORMAT_IJK20:
    ptr1_ijk20 = (mesh_ijk20_t *)node_buf_serial1;
    for (i = 0; i < node_count; i++) {
      ptr1_ijk20[i].vp = nodes[i].vp;
      ptr1_ijk20[i].vs = nodes[i].vs;
      ptr1_ijk20[i].rho = nodes[i].rho;
      ptr1_ijk20[i].qp = nodes[i].qp;
      ptr1_ijk20[i].qs = nodes[i].qs;
    }
    if (fwrite(node_buf_serial1, meshrecsize_serial, node_count,
	       meshfp1) != node_count) {
      fprintf(stderr, "Failed to write to mesh file\n");
      return(1);
    }
    break;
  case MESH_FORMAT_IJK32:
    ptr1_ijk32 = (mesh_ijk32_t *)node_buf_serial1;
    for (i = 0; i < node_count; i++) {
      ptr1_ijk32[i].i = nodes[i].i;
      ptr1_ijk32[i].j = nodes[i].j;
      ptr1_ijk32[i].k = nodes[i].k;
      ptr1_ijk32[i].vp = nodes[i].vp;
      ptr1_ijk32[i].vs = nodes[i].vs;
      ptr1_ijk32[i].rho = nodes[i].rho;
      ptr1_ijk32[i].qp = nodes[i].qp;
      ptr1_ijk32[i].qs = nodes[i].qs;
    }
    if (fwrite(node_buf_serial1, meshrecsize_serial, node_count,
	       meshfp1) != node_count) {
      fprintf(stderr, "Failed to write to mesh file\n");
      return(1);
    }
    break;
  case MESH_FORMAT_SORD:
    ptr1_sord = (mesh_sord_t *)node_buf_serial1;
    ptr2_sord = (mesh_sord_t *)node_buf_serial2;
    ptr3_sord = (mesh_sord_t *)node_buf_serial3;
    for (i = 0; i < node_count; i++) {
      ptr1_sord[i].val = nodes[i].vp;
      ptr2_sord[i].val = nodes[i].vs;
      ptr3_sord[i].val = nodes[i].rho;
    }

### Test Case 9:
Test mesh-check. It checks to make sure that each record in the file is of the correct size.
Furthermore, it checks to make sure that each value is not NaN, infinity, or negative.

  printf("Usage: %s input format\n\n",arg);
  printf("input: path to the input file\n");
  printf("format: format of file, IJK-12, IJK-20, IJK-32\n\n");

We generated a mesh and ran mesh-check and it returned:
-bash-4.2$ ../ucvmc/bin/mesh-check mesh_cvmsi_ijk32_2000m_mpi.media IJK-32
Record size is 32 bytes
Opening input file mesh_cvmsi_ijk32_2000m_mpi.media
Checked 2380800 vals total

This correctly matches the number of nodes product (384 * 248 * 25) = 2380800

### Other tests?
- set min vs = 0 and min vp = 500, does it do anything?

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