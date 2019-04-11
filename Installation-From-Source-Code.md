### Required Software Stack

UCVMC is developed for computers that use recent Linux distributions. It uses GNU automake, C and Fortran compilers, and Python 2.7. It is possible that UCVM will build and run on other computers, but we currently support only Linux distributions with specific compiler and software versions. The target computing environment is the USC HPC system.

We define a reference target computing environment. We use the reference environment for development and testing. This is the supported computing environment. The software may work in other environments, but the reference environment is the supported environment. This environment matches the USC HPC cluster computing environment.

* Linux operating system (e.g. Ubuntu Desktop LTS) x86_64-linux
* vi or emacs
* Automake, Autoconf build tools for Linux
* Git client
* GNU gcc/gfortran compilers version 4.8.5
* Python 2.7.14 (Anaconda 4.0.0 (64-bit))
* Python basemap
* Python basemap-data-hires
* Python matplotlib
* Autotools build software for Linux


External Libraries Installed by UCVMC:

* Euclid Etree library: http://www.cs.cmu.edu/~euclid/ (provided during installation)
* Proj.4 projection library: http://trac.osgeo.org/proj/ (provided during installation)

Optional Software for building MPI binaries:
* openmpi 1.8.8

The following California velocity models packages are included as part of a standard UCVMC installation. Each of these models is downloaded during the installation process:

* SCEC CVM-H v15.1
* SCEC CVM-S4
* SCEC CVM-S4.26
* SCEC CVM-S4.26.M01
* USGS BayArea Velocity Model 0.8.3
* SCEC CCA06
* SCEC CS17.3

Two 1D models are defined in the ucvm codebase:

* Southern California 1D Velocity Model
* Northridge Region 1D Velocity Model

### Standard UCVMC installation requires the following considerations:

Installation will require two directories (1) the source directory, and (2) the installation directory. The source directory requires at least 25Gb of storage. The installation directory requires at least 20Gb of storage. While preparing to install UCVMS, users should identify filesystems on their computer that have these amounts of free disk space.

As part of the installation process, users download the UCVMC code from the git repository into the source directory. Once the git distribution has been downloaded, the user will need to retrieve "largefiles" into a largefiles subdirectory in the source directory tree. Once the largefiles have been retrieved, and the user has run the stage_ucvm_files.py script that moves the files into the proper subdirectories for installation, the source directory tree will require at least 25GB of storage, assuming all standard CVM models are installed.

In general use, once the UCVMC software has been installed, all required files are copied into the installation directory tree and the source directory tree can be deleted. Advanced users that want to modify the UCVMC codebase, or that are building their own customized etrees, will need the source directory tree, in which case, it should not be removed.

The UCVMC application is built using gnu automake tools. These automake tools extend the standard Make system. While these tools add another layer of complexity into the system, they automatically construct the required Makefiles, and users do not need to edit Makefiles by hand. When the automake tools work properly, they will build the UCVMC software automatically, with warnings, but no errors, on a variety of Linux and GNU software stacks. The automake tools, and GNU C and FORTRAN compilers, and a Python 2.7 distribution with extensions, must be installed on the target system for the UCVMC installation scripts to work.

The basic steps to building the application are:

1. Identify the directories on the installation computer that have sufficient storage for the source directory, the installation directory, and the largefiles collection. Users should also confirm that the installation system has the required compilers (GNU C and Fortran) and Python 2.7 (we recommend the Anaconda distribution, a free commercial python distribution that includes many optional python packages) installed.

2. Move to the UCVM source directory. This should be on a filesystem with at least 25GB of free disk space. Check the UCVMC distribution out from github with:

git clone https://github.com/SCECCode/UCVMC.git

For version 18.5 which is currently at the dev branch, one extra step is needed to install (cd UCVMC; git checkout dev)

3. Move to the UCVMC/largefiles subdirectory, the user will run:

./get_large_files.py

The script will display the message below when all required large files are downloaded:
<pre>
...
Completed all required downloads. This computer is now ready to build and install the UCVMC programs and scripts.
</pre>

4. To check that the downloaded files are intact, the user will run:

./check_largefiles_md5.py

The script will display the message below. If the script reports and errors, please re-download that file, and try again. If you get repeated errors, please contact us for help.
<pre>
...
Checked 10 UCVM large files with: 10 OK, and: 0 errors
</pre>
The required md5sum utility does not work on Mac. If you are installing on a Mac, skip this check_largefiles_md5.py step, and proceed, assuming that the downloaded largefiles are intact.

4. Still in the UCVMC/largefiles subdirectory, to move the largefiles to the required directories for installation, the user will run:

./stage_large_files.py

The script will display the message below:
<pre>
All required library and model files staged in ucvmc work directories.
</pre>

5. Move back to the UCVMC src home directory and run:

./ucvm_setup.py

6. It will ask you questions about the installation directory, and which models you wish to install. The default installation is to install all the models. The installation script will try to create the specified installation directory. The specified directory does not need to exist.

7. The automake tools will run, configure, make, install, which will build the system, and install it in the installation directory. The config, make, install process takes about 10 minutes.

When the script completes successfully, it will display the following instructions:
<pre>
Installing UCVM software...

Running aclocal

Running automake

Running autoconf

Running ./configure for UCVM

Making UCVM

Installing UCVM

Done installing UCVM!

Thank you for installing UCVM. Please export the following library paths (note this is in Bash format):
	LD_LIBRARY_PATH=/home/scec-00/maechlin/t1/lib/euclid3/lib:$LD_LIBRARY_PATH
	LD_LIBRARY_PATH=/home/scec-00/maechlin/t1/lib/proj-4/lib:$LD_LIBRARY_PATH
	LD_LIBRARY_PATH=/home/scec-00/maechlin/t1/model/cvms426/lib:$LD_LIBRARY_PATH
	LD_LIBRARY_PATH=/home/scec-00/maechlin/t1/model/cencal/lib:$LD_LIBRARY_PATH
	export LD_LIBRARY_PATH

We recommend adding the above lines to the end of your ~/.bashrc file so that
they are preserved for the next time you login.

Once you have set these environment variables, return to the UCVMC source directory and type
make check
This will run the UCVMC unite and acceptance tests. If all tests pass. UCVMC is correctly installed
and ready to use on your computer.

To try out ucvm, once the tests pass, move to the UCVMC installation directory, and run an example query.

As an example:
cd /home/scec-00/maechlin/t1
./bin/ucvm_query -f ./conf/ucvm.conf -m cvms < ./tests/test_latlons.txt
You will then see the following output:
Using Geo Depth coordinates as default mode.

 -118.0000    34.0000      0.000    280.896    390.000       cvms    696.491    213.000   1974.976       none      0.000      0.000      0.000      crust    696.491    213.000   1974.976
 -118.0000    34.0000     50.000    280.896    390.000       cvms   1669.540    548.000   2128.620       none      0.000      0.000      0.000      crust   1669.540    548.000   2128.620
 -118.0000    34.0000    100.000    280.896    390.000       cvms   1683.174    603.470   2130.773       none      0.000      0.000      0.000      crust   1683.174    603.470   2130.773
 -118.0000    34.0000    500.000    280.896    390.000       cvms   3097.562   1656.495   2354.105       none      0.000      0.000      0.000      crust   3097.562   1656.495   2354.105
 -118.0000    34.0000   1000.000    280.896    390.000       cvms   3660.809   2056.628   2443.042       none      0.000      0.000      0.000      crust   3660.809   2056.628   2443.042

Installation complete. Installation log file saved at ./setup_log.sh
</pre>

For version 18.5 and after,

<pre>
 -118.0000    34.0000      0.000    280.896    468.400       cvms    696.491    213.000   1974.976       none      0.000      0.000      0.000      crust    696.491    213.000   1974.976
 -118.0000    34.0000     50.000    280.896    468.400       cvms   1669.540    548.000   2128.620       none      0.000      0.000      0.000      crust   1669.540    548.000   2128.620
 -118.0000    34.0000    100.000    280.896    468.400       cvms   1683.174    603.470   2130.773       none      0.000      0.000      0.000      crust   1683.174    603.470   2130.773
 -118.0000    34.0000    500.000    280.896    468.400       cvms   3097.562   1656.495   2354.105       none      0.000      0.000      0.000      crust   3097.562   1656.495   2354.105
 -118.0000    34.0000   1000.000    280.896    468.400       cvms   3660.809   2056.628   2443.042       none      0.000      0.000      0.000      crust   3660.809   2056.628   2443.042
</pre>

8. Edit your .bash_profile and add LD_library_path information to it. Edit your python path to include the python utility directory. The environment variable paths that must be set are shown below.

9. Move back to the UCVMC source home directory and type:

make check

This will run the unit_tests, acceptance_tests, and additional acceptance test scripts. If all the tests pass, UCVMC is ready to be used on your system.

Example of output from check shown below:

### Using a User Response File
If you are performing repeated installations, you may want to put the required inputs into a file and run the installation as a script, something like the following:
 
7. Create install_inputs.txt containing these lines:
/home/scec-00/username/ucvm17
yes
yes
yes
yes
yes

8. In ucvm src home directory

./ucvm_setup.py < install_inputs.txt &> install_results.log &

9. The automake, configure, install process takes about 30 minutes on a recent laptop level system.

### ucvm_setup.py messages
As the ucvm_setup.py script, it prints user instructions to the screen. These can be hard to read or capture while the script is running. These two messages are information messages. If the user follows the installation process as described, these messages can be ignored and UCVM will still be usable. These messages are potentially relevant for user advanced users that want to make use of libraries used by UCVM that installed during UCVM process. These message are shown below:

The following message in associated with the fast-forieer transfer libbrary the UCVM installs and uses:
<pre>
----------------------------------------------------------------------
Libraries have been installed in:
   /home/scec-00/maechlin/t1/lib/fftw/lib

If you ever happen to want to link against installed libraries
in a given directory, LIBDIR, you must either use libtool, and
specify the full pathname of the library, or use the `-LLIBDIR'
flag during linking and do at least one of the following:
   - add LIBDIR to the `LD_LIBRARY_PATH' environment variable
     during execution
   - add LIBDIR to the `LD_RUN_PATH' environment variable
     during linking
   - use the `-Wl,-rpath -Wl,LIBDIR' linker flag
   - have your system administrator add LIBDIR to `/etc/ld.so.conf'

See any operating system documentation about shared libraries for
more information, such as the ld(1) and ld.so(8) manual pages.
----------------------------------------------------------------------
</pre>

The following message is associated with the USGS Bay Area model which is installed as port of the UCVM platform. 
<pre>
----------------------------------------------------------------------
Libraries have been installed in:
   /home/scec-00/maechlin/t1/model/cencal/lib

If you ever happen to want to link against installed libraries
in a given directory, LIBDIR, you must either use libtool, and
specify the full pathname of the library, or use the `-LLIBDIR'
flag during linking and do at least one of the following:
   - add LIBDIR to the `LD_LIBRARY_PATH' environment variable
     during execution
   - add LIBDIR to the `LD_RUN_PATH' environment variable
     during linking
   - use the `-Wl,-rpath -Wl,LIBDIR' linker flag
   - have your system administrator add LIBDIR to `/etc/ld.so.conf'

See any operating system documentation about shared libraries for
more information, such as the ld(1) and ld.so(8) manual pages.
----------------------------------------------------------------------
</pre>

### Setting Required Environment Variables
Default environment uses a bash shell. Edit the .bash_profile, adding these entries:
<pre>
# UCVM Install Cmds
LD_LIBRARY_PATH=/home/scec-00/username/t1/lib/euclid3/lib:$LD_LIBRARY_PATH
LD_LIBRARY_PATH=/home/scec-00/username/t1/lib/proj-4/lib:$LD_LIBRARY_PATH
LD_LIBRARY_PATH=/home/scec-00/username/t1/model/cvms426/lib:$LD_LIBRARY_PATH
LD_LIBRARY_PATH=/home/scec-00/username/t1/model/cencal/lib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH
#
PYTHONPATH=${PYTHONPATH}:/home/scec-00/username/t3/utilities:/home/scec-00/username/t1/utilities/pycvm
export PYTHONPATH
</pre>

Then make the setting take effect by typing:
%source .bashrc

### Successful Installation Log File
Once the ucvmc build process has completed, and you have updated your environment with the paths above, you can test your installation using a ucvmc test script. The UCVM test script is run from the ucvmc source directory.

Return to the UCVMC source directory and run the "make check" command, which will invoke a series of UCVMC unit tests.
<pre>
-bash-4.2$ pwd
/home/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC
-bash-4.2$ make check
Making check in aux-config
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/aux-config'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/aux-config'
Making check in conf
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/conf'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/conf'
Making check in conf/example
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/conf/example'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/conf/example'
Making check in model/ucvm
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/model/ucvm'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/model/ucvm'
Making check in model/1d
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/model/1d'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/model/1d'
Making check in src/ucvm
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/ucvm'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/ucvm'
Making check in src/ucvm2etree
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/ucvm2etree'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/ucvm2etree'
Making check in src/ucvm2mesh
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/ucvm2mesh'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/ucvm2mesh'
Making check in src/grd
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/grd'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/grd'
Making check in src/grd2etree
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/grd2etree'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/grd2etree'
Making check in src/patch
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/patch'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/patch'
Making check in src/ecoalesce
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/ecoalesce'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/ecoalesce'
Making check in src/ecompact
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/ecompact'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/ecompact'
Making check in src/basin
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/basin'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/basin'
Making check in test
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/test'
cd /home/scec-00/maechlin/t1/tests
./unittest
Test: UCVM lib initialization
PASS
Test: UCVM lib add model 1D
PASS
Test: UCVM lib query 1D
PASS
Test: UCVM lib get model label 1D
PASS
Test: UCVM lib setparam querymode geo-depth 1D
PASS
Test: UCVM lib setparam querymode geo-elev 1D
PASS
Test: UCVM lib model version 1D
PASS
Test: UCVM lib add model USGS CenCal
PASS
Test: UCVM lib add model SCEC CVM-H
PASS
Test: UCVM lib add model SCEC CVM-S
PASS
Test: UCVM lib add model SCEC CVM-SI
PASS
./accepttest
Test: ucvm library 1d model w/ large grid
PASS
./accept_test.py /home/scec-00/maechlin/t1/tests
Runnning test test_ssh_generate
[SUCCESS]
Runnning test test_vs30_query
[SUCCESS]
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/test'
Making check in examples
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/examples'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/examples'
Making check in man
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/man'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/man'
Making check in src/ssh
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/ssh'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/ssh'
Making check in src/vs30
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/vs30'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/src/vs30'
Making check in utilities
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/utilities'
make[1]: Nothing to be done for `check'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC/utilities'
make[1]: Entering directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC'
make[1]: Nothing to be done for `check-am'.
make[1]: Leaving directory `/auto/scec-00/maechlin/icvm/UCVMC_17_1/UCVMC'
</pre>
### Confirm UCVMC MPI utilities (optional)
UCVMC contains MPI codes for building large meshes using parallel codes. You can confirm the MPI utilities were correctly built and installed using the following approach.

### Using UCVMC
When the ucvmc "make check" test pass, you are ready to use the UCVMC installation. Typically, users run the UCVMC from the installation directory. As described above, assuming you do not want to register your own model, or modify the source code, you can remove the UCVMC source directory, since it is no longer needed to run ucvmc programs.

Assuming the make check tests work, an example of ucvm_query can be run, as shown at the end of the installation process. The user moves to the ucvmc installation directory, and runs a ucvm_query command, like this:
<pre>
cd /home/scec-00/maechlin/ucvmc
./bin/ucvm_query -f ./conf/ucvm.conf -m cvms < ./tests/test_latlons.txt
You will then see the following output:
Using Geo Depth coordinates as default mode.
 -118.0000    34.0000      0.000    280.896    390.000       cvms    696.491    213.000   1974.976       none      0.000      0.000      0.000      crust    696.491    213.000   1974.976
 -118.0000    34.0000     50.000    280.896    390.000       cvms   1669.540    548.000   2128.620       none      0.000      0.000      0.000      crust   1669.540    548.000   2128.620
 -118.0000    34.0000    100.000    280.896    390.000       cvms   1683.174    603.470   2130.773       none      0.000      0.000      0.000      crust   1683.174    603.470   2130.773
 -118.0000    34.0000    500.000    280.896    390.000       cvms   3097.562   1656.495   2354.105       none      0.000      0.000      0.000      crust   3097.562   1656.495   2354.105
 -118.0000    34.0000   1000.000    280.896    390.000       cvms   3660.809   2056.628   2443.042       none      0.000      0.000      0.000      crust   3660.809   2056.628   2443.042
</pre>

For version 18.5 and after,

<pre>
 -118.0000    34.0000      0.000    280.896    468.400       cvms    696.491    213.000   1974.976       none      0.000      0.000      0.000      crust    696.491    213.000   1974.976
 -118.0000    34.0000     50.000    280.896    468.400       cvms   1669.540    548.000   2128.620       none      0.000      0.000      0.000      crust   1669.540    548.000   2128.620
 -118.0000    34.0000    100.000    280.896    468.400       cvms   1683.174    603.470   2130.773       none      0.000      0.000      0.000      crust   1683.174    603.470   2130.773
 -118.0000    34.0000    500.000    280.896    468.400       cvms   3097.562   1656.495   2354.105       none      0.000      0.000      0.000      crust   3097.562   1656.495   2354.105
 -118.0000    34.0000   1000.000    280.896    468.400       cvms   3660.809   2056.628   2443.042       none      0.000      0.000      0.000      crust   3660.809   2056.628   2443.042
</pre>

Assuming these tests work properly, UCVMC is ready for use. A description of the basic UCVMC commands can be found in the UCVMC wiki: [UCVM Command Reference](https://github.com/SCECcode/UCVMC/wiki/Command-Reference)