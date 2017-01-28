###Required Software Stack
UCVMC is developed for computers that use recent Linux distributions. It uses GNU automake, C and Fortran compilers, and Python 2.7. It is possible that UCVM will build and run on other computers, but we currently support only Linux distributions with specific compiler and software versions. The target computing environment is the USC HPC system.

We define a reference target computing environment. We use the reference environment for development and testing. This is the supported computing environment. The software may work in other environments, but the reference environment is the supported environment. This environment matches the USC HPC cluster computing environment.
* Centos 5.6
* gnu C, 
* gfortran 4.5
* Python 2.7
* Anaconda Python packages
* Git client
* vi or emacs

To build the parallel UCVMC binaries, the following libraries are needed:
* MPI
* MPICH

###Standard UCVMC installation requires the following considerations:

Installation will require two directories (1) the source directory, and (2) the installation directory. The source directory requires at least 25Gb of storage. The installation directory requires at least 20Gb of storage. While preparing to install UCVMS, users should identify filesystems on their computer that have these amounts of free disk space.

As part of the installation process, users download the UCVMC code from the git repository into the source directory. Once the git distribution has been downloaded, the user will need to retrieve "largefiles" into a largefiles subdirectory in the source directory tree. Once the largefiles have been retrieved, and the user has run the stage_ucvm_files.py script that moves the files into the proper subdirectories for installation, the source directory tree will require at least 25GB of storage, assuming all standard CVM models are installed.

In general use, once the UCVMC software has been installed, all required files are copied into the installation directory tree and the source directory tree can be deleted. Advanced users that want to modify the UCVMC codebase, or that are building their own customized etrees, will need the source directory tree, in which case, it should not be removed.

The UCVMC application is built using gnu automake tools. These automake tools extend the standard Make system. While these tools add another layer of complexity into the system, they automatically construct the required Makefiles, and users do not need to edit Makefiles by hand. When the automake tools work properly, they will build the UCVMC software automatically, with warnings, but no errors, on a variety of Linux and GNU software stacks. The automake tools, and GNU C and FORTRAN compilers, and a Python 2.7 distribution with extensions, must be installed on the target system for the UCVMC installation scripts to work.

The basic steps to building the application are:

1. Identify the directories on the installation computer that have sufficient storage for the source directory, the installation directory, and the largefiles collection. Users should also confirm that the installation system has the required compilers (GNU C and Fortran) and Python 2.7 (we recommend anaconda distribution) installed.

2. Check the distribution out from github with:
git clone https://github.com/SCECCode/UCVMC.git

3. Move to the UCVMC/largefiles subdirectory, the user will run:
./get_large_files.py

4. To check that the downloaded files are intact, the user will run:
./check_largefile_md5.py

4. Still in the UCVMC/largefiles subdirectory, to move the largefiles to the required directories for installation, the user will run:
./stage_large_files.py

5. Move back to the UCVMC src home directory and run:
./ucvm_setup.py

6. It will ask you questions about the installation directory, and which models you wish to install. The default installation is to install all the models. The installation script will try to create the specified installation directory. The specified directory does not need to exist.

7. The automake tools will run, configure, make, install, which will build the system, and install it in the installation directory. The config, make, install process takes about 10 minutes.

8. Edit your .bash_profile and add LD_libary_path information to it. Edit your python path to include the python utility directory. The environment variable paths that must be set are shown below.

9. Move back to the UCVMC source home directory and type:
make check

This will run the unit_tests, acceptance_tests, and additional acceptance test scripts. If all the tests pass, UCVMC is ready to be used on your system.

### Using a User Response File
If you are performing repeated installations, you may want to put the required inputs into a file and run the installation as a script, something like the following:
 
7. Create install_inputs.txt containing these lines:
/home/scec-00/username/ucvm17
yes
yes
yes
yes
yes

8. in ucvm src home directory
./ucvm_setup.py < install_inputs.txt &> install_results.log &

9. The automake, configure, install process takes about 10 minutes on a recent laptop level system.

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