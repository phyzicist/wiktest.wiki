```bash
#!/bin/bash

############# Neutrino installation script #############
# This script downloads dependencies and compiles Neutrino from source in Ubuntu.
#
# Tested on a fresh install of Ubuntu 13.10 64-bit.
#
# Prerequisites:
#   1. Ubuntu (tested on 13.10 64-bit)
#	2. Good internet connectivity
#	3. Neutrino source files -- unzipped, or, alternatively, cloned from git
#
# How to use this script to compile Neutrino:
#	1. Navigate into the folder containing Neutrino source code files
#   2. Move this bash script ("mybash") into that folder
#   3. Make script executable (type "chmod +x mybash")
#   4. Execute this bash script (type "./mybash")
#
# After a successful compile:
#	1. Run Neutrino via "./runme.sh"
#	2. Or, open a python shell via "./pyrun.sh"
#
# Notes:
#	* In this script, the -y in "sudo apt-get -y" means no user interaction necessary! :-)
#
# Written 5-5-2014 by Scott Feister and Chris Orban in Dayton, OH, USA
# Changelog:
#	2014-06-20 Added lines that enable python scripting, though are not necessary to compile (Greg and Scott)
#	2014-06-23 Found that "export LD_LIBRARY_PATH" was not actually working (and was excluding .so in ./nPhysImage)
#				so updated to include a "runme.sh" that will define the parameters before execution (Scott)
#	2014-06-24 Added optional step: SciPy and NumPy, for data array python scripting (Scott)
#	2014-06-26 Added optional step: ImageJ to bust up AVI files (Scott)
# 
# Known issues:
#	* The "Make the Hack Attack HDF5 links" section requires some broad-stroke linking to accommodate the installer. 
#		Ideally, the installer would already know where to look in Ubuntu.
#	* By default, the ".so" libraries are not moved into "/usr/lib". Instead, they are kept in the installation folders.
#		Ubuntu doesn't know where to look, so this script generates "./runme.sh" that will tell Ubuntu where to look each time.
#	* A future Neutrino makefile might resolve the dependencies that this script retrieves, rendering the script useless.

## Initialize
echo 'Hello world!'
MYPWD=${PWD} # Store current working directory (Neutrino source files root folder) to variable

## Update Ubuntu's repository
sudo apt-get -y update

## Install and Initialize Mercurial
sudo apt-get -y install mercurial # get the Mercurial (hg) revision control software
hg init

## Install Compilers
sudo apt-get -y install autoconf2.13
sudo apt-get -y install g++ # get a compiler for C++

## Install Initial Dependencies
sudo apt-get -y install libcfitsio3-dev # -lcfitsio
# -ldf, (Language definition file?)
sudo apt-get -y install libgsl-dev # -lgsl
sudo apt-get -y install libgsl0-dev # -lgslcblas
sudo apt-get -y install libhdf5-dev # -lhdf5, -lhdf5_hl (resolved)
sudo apt-get -y install libjpeg-dev # -ljpeg # ADDED by SCOTT
# -lm, ? Resolved by one of these!
sudo apt-get -y install libhdf4g-dev # -lmhdf, MODIFIED by SCOTT (4-dev replaced with 4g-dev, found at http://lists.osgeo.org/pipermail/mapserver-users/2010-July/066087.html)
sudo apt-get -y install libnetpbm10-dev # -lnetpbm
sudo apt-get -y install libtiff5-dev # -ltiff
sudo apt-get -y install zlib1g-dev # -lz, ADDED by SCOTT (per http://stackoverflow.com/questions/3373995/usr-bin-ld-cannot-find-lz)
sudo apt-get -y install libfftw3-dev # -lfftw3

## Install QT4
sudo apt-get -y install qt4-dev-tools

## Install QWT
sudo apt-get -y install libqwt-dev

## Install Python Scripting Dependencies
sudo apt-get -y install python-sip-dev  # for python scripting # ADDED 6-20-2014 by GREG/SCOTT
sudo apt-get -y install python-qt4-dev # for python scripting # ADDED 6-20-2014 by GREG/SCOTT
sudo apt-get -y install python-numpy python-scipy # for advanced python scripting with arrays  # ADDED 2014-06-24 by SCOTT
# sudo apt-get -y install python-matplotlib ipython ipython-notebook python-pandas python-sympy python-nose # this is suggested by SciPy website as the full stack, but I think it's overkill (Scott)
sudo apt-get -y install python-h5py # useful for saving HDF5 files

## Install avi-busting dependencies (Definitely not necessary for compiling Neutrino)
sudo apt-get -y install imagej # ImageJ has wonderful functionalities for splitting up AVIs, etc.; Downloads Java as well

## MAKE THE HACK ATTACK HDF5 LINKS
# The Neutrino installer looks for HDF5 files in '/usr/local/include/', but Ubuntu installs them to '/usr/include/'.
# We make symlinks from where they are to where Neutrino looks.
sudo ln -s /usr/include/hdf5*.h /usr/local/include/
sudo ln -s /usr/include/H5*.h /usr/local/include/
sudo ln -s /usr/include/hdf /usr/local/include/

## Make main program (./Neutrino)
make -f nMakefile

## Make python scripting hooks (./PyNeutrino.so)
make -f nMakefile py # for python scripting # ADDED 6-20-2014 by GREG/SCOTT 


## MAKE THE HACK ATTACK .SO-POINTING SCRIPTS
# Create shell script "./runme.sh" and "./pyrun.sh" such that .so files are found
#
# Library .so files typically might belong in /usr/lib. Instead, we point the local shell to
#	 the neutrino source folder (and a subfolder) by defining the "LD_LIBRARY_PATH"
# These changes only apply within the shell instance (not global, do not transfer outside of a shell script)
# "./runme.sh" will be the new shell script which resolves library paths. Run Neutrino via "./runme.sh"
#	 instead of directly running "./Neutrino"
# "./pyrun.sh" will be the new shell script which resolves library paths for python use. Run a python
#	 shell from which Neutrino functions can be called (e.g. PyNeutrino.so) via "./pyrun.sh"
# http://wiredrevolution.com/system-administration/how-to-correctly-use-ld_library_path

NEW_LD_PATH="${LD_LIBRARY_PATH}:${MYPWD}:${MYPWD}/nPhysImage" # establish local .so files
# make "runme.sh" to run Neutrino, pointing to .so libraries
echo "export LD_LIBRARY_PATH=${NEW_LD_PATH}" > "${MYPWD}/runme.sh" # in script: define the LD_LIBRARY_PATH to include local .so files
echo "./Neutrino" >> "${MYPWD}/runme.sh" # in script: open Neutrino
chmod +x "${MYPWD}/runme.sh" # make script executable

# make "pyrun.sh" to open a python shell, pointing to .so libraries (so you can then follow any instructions on aflux/neutrino wiki)
echo "export LD_LIBRARY_PATH=${NEW_LD_PATH}" > "${MYPWD}/pyrun.sh" # in script: define the LD_LIBRARY_PATH to include local .so files
echo "python" >> "${MYPWD}/pyrun.sh" # in script: open python shell
chmod +x "${MYPWD}/pyrun.sh" # make script executable

# Finished
echo 'All done!'
echo 'Execute Neutrino via "./runme.sh", or open a python shell via "./pyrun.sh".'
```