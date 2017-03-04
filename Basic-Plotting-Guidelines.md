To use the UCVM plotting utilities:

### UCVM Installation Diretory
Move to the UCVMC installation directory. This is the target directory where the codes and models were installed. It is not the same as the CUVMC source directory. The UCVM souce directory contains the source codes and utilities needed to build the UCVM software and the models. Everything needed to run UCVMC is transffered over to the installation directory when UCVM is built. The source directory can be deleted to save disk space, unless the user plans to modify the source code, add new CVMs.

Examples:
*  source_directory: /home/scec-00/maechlin/icvm/rc6/UCVMC

<pre>
-bash-4.2$ pwd
/home/scec-00/maechlin/icvm/rc6/UCVMC
-bash-4.2$ ls
aclocal.m4	conf	       COPYING		    install_results.txt  Makefile.am  pbs	  setup_log.sh	ucvm_setup.py
AUTHORS		config.log     examples		    largefiles		 Makefile.in  README	  simplejson	utilities
autom4te.cache	config.status  INSTALL		    LICENSE		 man	      README.md   src		work
aux-config	configure      install_inputs.txt   m4			 model	      scripts	  system.list
ChangeLog	configure.ac   install_outputs.txt  Makefile		 NEWS	      setup.list  test
</pre>


*  installation_directory: /home/scec-00/maechlin/t1
Installation Directory contents:
<pre>
-bash-4.2$ pwd
/home/scec-00/maechlin/t1
-bash-4.2$ ls
bin  conf  include  lib  man  model  tests  utilities
</pre>



### Commands
Plotting routines are in the installation utilities directory

<pre>
-bash-4.2$ pwd
/home/scec-00/maechlin/t1
-bash-4.2$ cd utilities
-bash-4.2$ pwd
/home/scec-00/maechlin/t1/utilities
-bash-4.2$ ls
make_mesh.py   plot_cross_section.py	 plot_vs30_map.py  plot_z25_map.py
make_plots.py  plot_horizontal_slice.py  plot_z10_map.py   pycvm
</pre>

###Plotting help