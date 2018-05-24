This python script works slightly differently than the others in the group.
The script will take standard map boundaries, and discritize the region, and query ucvm and output a text file with ucvm query results. This can then be futher processed.

In the ucvmc/utilities directory
</pre>
./plot_map_grid.py -b 30.5,-126.0 -u 42.5,-112.5 -s 1.00 -c cencal,cca,cvmsi -e 100.0 -o norcal_z10_map.txt
</pre>

produces an 36K ASCII text file norcal_z10_map.txt with 195 lines one for each mesh point