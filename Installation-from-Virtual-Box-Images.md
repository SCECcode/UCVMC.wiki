### Virtual Box Installation
An easy way to evaluate UCVM is to install a virtual box appliance on an existing computer. The user can access a version of UCVM running on Linux with all standard models installed.

### Retrieve the Virtual Box Hypervisor
You will need to download and installed a Virtual Box Hypervisor onto your computer. You will need to get the right version. Free versions are available for Mac, Windows, and Linux. It is a commercial software, but currently distributed free:

* [https://www.virtualbox.org/wiki/Downloads Virtual Box Download Site]

### Install Virtual Box on Computer
Make sure virtual box is installed on your computer. 

### Download UCVM Appliance
Download two UCVM File
*  UCVMC_17_1.ova (50GB!) - Warning 50Gb. Could be hours to download
*  [http://hypocenter.usc.edu/research/ucvmc/UCVMC_17_1.ova 50Gb Virtual Box Image File Type (*.ova)]
*  [http://hypocenter.usc.edu/research/ucvmc/UCVMC_17_1.ova.md5 - MD5 sum file]

### Check the Downloaded .ova file
Check the downloaded .ova file. In a directory that contains both the .ova file and the .ova.md5 file.

*  md5sum -c UCVMC_17_1.ova.md5 


### Start Virtual Box on Local Computer
Start-up the Virtual Box Hypervisor application program

### Import Appliance into Virtual Box
Use the Virtual Box menu item at top, lead you to import appliance option. Then, import the UCVMC ova file.
*  Import the UCVMC_17_1.ova file. This can take an hour of time

### Start UCVMC_17_1
Start the appliance. A Version of Ubuntu will boot. One account will exist (UCVM):

*  User: UCVM
*  password: scecucvm

### First Usage
Once logged in, move to the ucvm_bin directory
*  cd ucvm_bin
*  cd utilities

