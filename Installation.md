Standard UCVMC installation requires the following considerations:

Installation will require two directories (1) the source directory, and (2) the installation directory. Each directory requires about 15GB of storage. Users download the UCVMC code from the git repository into the source directory. Once the git distribution has been downloaded, the user will need to retrieve "largefiles" into the source directory. Once the largefiles have been retrieved, the source directory will require about 12GB of storage.

In general use, once the UCVMC software has been installed, all required files are copied into the installation directory and the source directory can be deleted. Advanced users that are modifying the codebase, or that are building their own customized etrees, will need the source directory in which case, it should not be removed.

The UCVMC application is build using gnu automake tools. These tools extend the standard Make system, and add another layer of complexity into the system. However, when the work properly, the UCVMC software will build automatically, with warnings, but no errors, on a variety of Linux and GNU software stacks. The automake tools, and GNU C and FORTRAN compilers, and a Python 2.7 distribution with extensions, must be installed on the target system for installation to work.

The basic steps to building the application are:

1. Identify the file systems with sufficient storage for source directory, installation directory, and the largefiles collection, and confirm that the required compilers (GNU C and Fortran) and python (recommend anaconda distribution) are installed.

2. Check the distribution out from github with:
``%git clone https://github.com/SCECCode/UCVMC.git

3. Move to the UCVMC/largefiles subdirectory, the user will run:
%./get_large_files.py

4. Still the UCVMC/largefiles subdirectory, the user will run:
%./stage_large_files.py

5. Move back to the UCVM src home directory and run:
%./ucvm_setup.py

6. It will ask you questions about the installation directory, and which models you wish to install. Default installation is to install all the models. The installation script will try to create the specified installation directory, so the specified directory does not need to exist.

7. The automake tools will run, build the system, and install it in the installation directory. The config, make, install process takes about 10 minutes.

8. Edit your .bash_profile and add LD_libary_path information to it. Edit your python path to include the python utility directory.

9. Move back to the UCVM source home directory and type:
% make check

This will run the unit_tests, acceptance_tests, and additional acceptance test scripts. If all the tests pass, UCVMC is ready to be used on your system.

If you are performing repeated installations, you may want to put the required inputs into a file and run the installation as a script, something like the following:
 
7. Create install_inputs.txt containing these lines:
/home/scec-00/maechlin/ucvm17
yes
yes
yes
yes
yes

8. in ucvm src home directory
./ucvm_setup.py < install_inputs.txt &> install_results.log &

9. The automake, configure, install process takes about 10 minutes on a recent laptop level system.