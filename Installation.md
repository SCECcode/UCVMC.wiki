Standard UCVMC installation requires the following considerations:

Installation will require two directories (1) the source directory, and (2) the installation directory. Each directory requires about 25GB of storage. In general use, once the UCVMC software has been installed, all required files are copied into the installation directory and the source directory and large files directory can be deleted. Advanced users that are modifying the codebase, or that are building their own customized etrees, will need the source directory in which case, it should not be removed.

In addition, there are "largefiles" that need to be copied onto the installation system. These require another 50GB of storage.

The UCVMC application is build using gnu automake tools. These tools extend the standard Make system, which can be confusing, and add another layer of complexity into the system. These tools must be installed on the target system for installation to work.

The basic steps to building the application are:

1. Identify the file systems with sufficeitn storage for source directory, installation directory, and the largefiles collection, and confirm that the required compilers (GNU C and Fortran) and python (recommend anaconda distribution) are installed.

2. Check the distribution out from github with
git clone 

1. Create install_inputs.txt containing these lines:
/home/scec-00/maechlin/ucvm17
yes
yes
yes
yes
yes

2. in ucvm src home directory
./ucvm_setup.py < install_inputs.txt &> install_results.log &

3. Wait for a good result. Takes about 30 minutes