### Show that CVM-S4.26 configuration file flag defaults to no GTL.
Standard use of CVM-S4.26 is accessing the tomography model without modification. Query the CVM-S2.26 model and confirm that no Vs values below about 800m/s.

First, set the model/cvms5/data/config file GTL flag to off:
<pre>
# UTM Zone
utm_zone = 11

# Model directory
model_dir = s5

# GTL on or off?
gtl = offq

# Number of cells in x, y, and z.
nx = 1536
ny = 992
nz = 100
</pre>

We use plot_cross_section, and slice through the LA Basin CVM-S4.26 coverage area, and confirm that the returned Vs values have no values within

### Show that CVM-S4.26 model can add a GTL by setting a configuration flag.
We use 

### Show that the CVM-H model with added GTL (not the ucvm.conf USE_GTL flag) impacts the combined data column.

### Show that the ucvm_query add GTL flag with CVM-H produces results equivalent to CVM-H USE_GTL flag

