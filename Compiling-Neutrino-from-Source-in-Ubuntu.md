This page walks you through installation of Neutrino from source, including the installing of the python scripting hooks. The methods were tested on Ubuntu 14.04.3 LTS 64-bit system. These instructions really only work for Ubuntu, I would imagine, but they may give any Debian users a starting point as to the required packages.

If you are feeling bold, you can download a bash script [here](https://github.com/phyzicist/wiktest/wiki/Ubuntu-Bash-Script-%28Compiling-Neutrino-Source%29) to run all the commands found on this page. I'd recommend going through it step-by-step to check that it works on your system, though!

Pull down the latest Neutrino source code from GitHub:

```bash
sudo apt-get install git
git clone git://github.com/aflux/neutrino
```

Navigate into the newly-minted source code folder:
```bash
cd neutrino
```

Install a whole myriad of dependencies:
```bash
## Update Ubuntu's repository
sudo apt-get -y update

## Install compilers
sudo apt-get -y install autoconf
sudo apt-get -y install build-essential # get the g++/gcc compilers for C++/C

## Install nPhysImage dependencies
sudo apt-get -y install libcfitsio3-dev # -lcfitsio
# -ldf
sudo apt-get -y install libgsl-dev # -lgsl
sudo apt-get -y install libgsl0-dev # -lgslcblas
sudo apt-get -y install libhdf5-dev # -lhdf5, -lhdf5_hl
sudo apt-get -y install libjpeg-dev # -ljpeg
sudo apt-get -y install libhdf4g-dev # -lmhdf
sudo apt-get -y install libnetpbm10-dev # -lnetpbm
sudo apt-get -y install libtiff5-dev # -ltiff
sudo apt-get -y install zlib1g-dev # -lz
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
```

Now, before we can actually install Neutrino, we need to do a bit of a hack. The Neutrino installer looks for HDF5 files in '/usr/local/include/', but Ubuntu installs them to '/usr/include/'. We need to make symlinks from where they actually are to where Neutrino looks:
```bash
sudo ln -s /usr/include/hdf5*.h /usr/local/include/
sudo ln -s /usr/include/H5*.h /usr/local/include/
sudo ln -s /usr/include/hdf /usr/local/include/
```

Now that that's done, we can try and make the main program (./Neutrino). Cross your fingers here that you got all the dependencies downloaded correctly!
```bash
make -f nMakefile
```

If that worked (and there is now a file in the source code folder called "Neutrino"), make the python hooks (./PyNeutrino.so)
```bash
make -f nMakefile py
```

If you try to run "./Neutrino", you may notice that it complains that it can't open because of being unable to locate some shared libraries. Copy the essential shared libraries (.so) into the /usr/lib libraries folder.
```bash
sudo cp libNeutrino.so.1 nPhysImage/libnPhysImageF.so /usr/lib/
```

After a successful compile, you can do things such as:
 1. Run Neutrino from within the source code folder via "./Neutrino"
 2. Open a python shell within the source code folder via "python"
 3. Make a python script (e.g. "myscript.py") within the source code folder, then run it via "python myscript.py"