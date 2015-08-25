```bash
#!/bin/bash

############# Neutrino installation script #############
# This script downloads and compiles Neutrino from source in Ubuntu. It downloads the source code itself
# along with all dependencies necessary with on top of the base Ubuntu desktop system.
#
# If anything breaks along the way, the script does not self-abort. Only for use in Ubuntu.
# 
# Tested on a fresh install of Ubuntu 14.04.3 LTS 64-bit.
#
# Prerequisites:
#   1. Ubuntu (tested on 14.04.3 64-bit)
#   2. Good internet connectivity
#   3. A high tolerance for easily-broken, multi-step scripts written by non-programmers.
#
# How to use this script to download and compile Neutrino:
#   1. Name this bash script (e.g. "mybash")
#   2. Make script executable (type "chmod +x mybash")
#   3. Execute this bash script (type "./mybash"). This will eventually create a subfolder named "neutrino" in which the compiled code will live.
#
# After a successful compile, you can do things such as:
#   1. Run Neutrino from within the "neutrino" folder via "./Neutrino"
#   2. Open a python shell within the "neutrino" folder via "python"
#   3. Make a python script (e.g. "myscript.py") within the "neutrino" folder, then run it via "python myscript.py"
#
# Notes:
#   * In this script, the -y in "sudo apt-get -y" means no user interaction necessary! :-)
#      But: If anything breaks along the way, the script does not self-abort.
#
# Written 5-5-2014 by Scott Feister and Chris Orban of The Ohio State University Physics Dept.(Columbus, OH)
# Changelog:
#   2014-06-20 Added lines that enable python scripting, though are not necessary to compile (Greg and Scott)
#   2014-06-23 Found that "export LD_LIBRARY_PATH" was not actually working (and was excluding .so in ./nPhysImage)
#               so updated to include a "runme.sh" that will define the parameters before execution (Scott)
#   2014-06-24 Added optional step: SciPy and NumPy, for data array python scripting (Scott)
#   2014-06-26 Added optional step: ImageJ to bust up AVI files (Scott)
#   2015-08-24 Removed ImageJ, and the majority of the symbolic/pandas/nose from SciPy stack to speed up downloads
#   2015-08-24 By default, the ".so" libraries are not moved into "/usr/lib". Added a line to copy the 
#               two .so files into this directory, such that you can run "./Neutrino" without errors.
#				This replaces the two scripts, "runme.sh" and "pyrun.sh"
# 
# Known issues:
#   * The "Make the Hack Attack HDF5 links" section requires some broad-stroke linking to accommodate the installer. 
#       Ideally, the installer would already know where to look in Ubuntu.
#   * A future Neutrino makefile might resolve the dependencies that this script retrieves, or change the way Neutrino installs. Use at your own risk.
#   * If anything breaks along the way, the script does not self-abort.

## Initialize
echo '############# Part 1 of 3: Installing the myriad dependencies of Neutrino! ###############'

## Update Ubuntu's repository
sudo apt-get -y update

## Install compilers
sudo apt-get -y install autoconf
sudo apt-get -y install build-essential # get the g++/gcc compilers for C++/C

## Install nPhysImage dependencies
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

## Install mandatory python scripting dependencies
sudo apt-get -y install python-sip-dev  # for python scripting
sudo apt-get -y install python-qt4-dev # for python scripting

## Install a few optional python scripting tools
sudo apt-get -y install python-numpy python-scipy python-matplotlib # for advanced python scripting with arrays, and for plotting
sudo apt-get -y install python-h5py # useful for saving HDF5 files

## MAKE THE HACK ATTACK HDF5 LINKS
echo '## MAKING THE HACK-ATTACK REPLACEMENTS ##'
# The Neutrino installer looks for HDF5 files in '/usr/local/include/', but Ubuntu installs them to '/usr/include/' for Ubuntu 14 and '/usr/include/hdf5/serial' for Ubuntu 15.
# We make symlinks from where they are to where Neutrino looks.

sudo ln -s /usr/include/hdf /usr/local/include/
if [ -d "/usr/include/hdf5/serial" ]; then
	# Ubuntu 15 style HDF5 library hierarchy. Need to move both .h and shared libraries.
	sudo ln -s /usr/include/hdf5/serial/hdf5*.h /usr/local/include/
	sudo ln -s /usr/include/hdf5/serial/H5*.h /usr/local/include/
	sudo ln -s /usr/lib/x86_64-linux-gnu/hdf5/serial/*.so /usr/lib/x86_64-linux-gnu/
	sudo ln -s /usr/lib/x86_64-linux-gnu/hdf5/serial/*.a /usr/lib/x86_64-linux-gnu/
else
	# Ubuntu 14 style HDF5 library hierarchy. Need to move the .h
	sudo ln -s /usr/include/hdf5*.h /usr/local/include/
	sudo ln -s /usr/include/H5*.h /usr/local/include/
fi

echo '############# Part 2 of 3: Downloading the latest Neutrino! ###############'

sudo apt-get -y install git # Install the Git manager (for downloading source from GitHub)
git clone git://github.com/aflux/neutrino # create a directory and download the latest source code
cd neutrino # change directory into the downloaded source code folder

echo '############# Part 3 of 3: Installing Neutrino (with Python hooks)! ###############'

## Make main program (./Neutrino)
echo '## MAKING THE MAIN PROGRAM ##'
make -f nMakefile

# Copy the essential shared libraries (.so) into the /usr/lib libraries folder
echo '## COPYING .SO SHARED LIBRARIES TO /USR/LIB/ ##'
sudo cp libNeutrino.so.1 nPhysImage/libnPhysImageF.so /usr/lib/

# And while we're at it, if you are running Ubuntu 15 you may not have the python-qt4 package available.
if ! [dpkg-query -W python-qt4-dev]; then
	# Which means, you need to download and build it from source. Yuck:
	wget 'http://sourceforge.net/projects/pyqt/files/PyQt4/PyQt-4.11.4/PyQt-x11-gpl-4.11.4.tar.gz'
	tar -xvf PyQt-*
	cd PyQt-*
	python configure.py --confirm-license
	make -j
	sudo make install
	cd ..
fi

## Make python scripting hooks (./PyNeutrino.so)
echo '## MAKING THE PYTHON HOOKS ##'
make -f nMakefile py # for python scripting # ADDED 6-20-2014 by GREG/SCOTT 

# Finished
echo 'All done!'
echo 'Execute Neutrino from within this folder via "./Neutrino", or open a python shell for scripting via "python"'
```