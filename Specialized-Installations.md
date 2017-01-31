UCVMC standard installation is on a recent Linux system. In some cases, we note details of the process of installing UCVM on alternative systems here.

## OLCF Titan
General guidance is to avoid use of IOBUF modules on Titan due to naming conflicts with some of the UCVM packages. We document our installation process for Titan below.

### Determine software stack
Titan has a non-standard-Linux environment. Also it used modules to manage the programming environment. Also, it is unlikely to have the extended python packages needed by some of the UCVMC scripts. 

* The intended use may not require the plotting scripts, so we will try with the current Titan python package. Our fallback is to install anaconda package.

* First determine a file system where it can be installed.
The olcf file system home directories are on /ccs/home/$USER. These directories have 10GB storage which is a bind for ucvm source or installation. 

* We identify a lustre filesystem for the UCVM source and installation directories. Recommended are $PROJWORK/projid with 100GB storage. $memberwork/projid is only 10GB storage.

* It would be nice if Titan has a git client. Otherwise we will need to upload a tar of the distribution.

### Determine modules
Previous installations on Titan suggest the UCVM will build with the GNU compilers.

First unload the IOBUF
* module unload iobuf

Then swap Gnu for PGI
* module swap PrgEnv-pgi PrgEnv-gnu

Then ideally we'd link statically. Not sure this is currently supported.

Then test runs need to run on the compute nodes, not the head nodes. so we must submit our test jobs through the queue

### Installation Steps

* Log into titan

* move to $PROJWORK/geo112/pmaech

* This resolves to absolute path of /lustre/atlas/proj-shared/geo112/pmaech/

* Create directory ucvmc_src 

* cd there and git clone https://github.com/SCECcode/UCVMC.git

* cd largefiles/ and run ./get_large_files.py This download took at least 30 minutes.

* ./check_largefiles_md5.py

* Create install_inputs.txt containing
<pre>
/lustre/atlas/proj-shared/geo112/pmaech/ucvmc
yes
yes
yes
yes
yes
</pre>

* 