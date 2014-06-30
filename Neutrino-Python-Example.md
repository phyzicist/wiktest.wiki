# Neutrino python examples

## Prerequisites
Before scripting in Python, your system is properly configured.
1. You have run the nMakefile with "py" as a target (see installation instructions)
2. You have a file called "PyNeutrino.so" in your source files root folder
3. Neutrino runs properly, either via "./Neutrino" (if you did your own installation) or "./runme.sh" (if you followed my instructions for installation).

If you cannot run Neutrino, or you cannot find "PyNeutrino.so" in your source files root folder, you are not yet ready to run Python scripts in Neutrino.

## Initialization
### Opening the interactive Python shell
From within a shell, navigate to the source files folder (this is the folder which contains "PyNeutrino.so"). Open a python terminal by typing "python". From this python shell, import some dependencies:

### Initializing a Neutrino instance
```python
from PyQt4 import QtCore, QtGui, uic
import PyNeutrino
import sys

print 'Initializing...'
signal.signal(signal.SIGINT, signal.SIG_DFL)
q = QtGui.QApplication(sys.argv)
n = PyNeutrino.neutrino()
```

## Basic examples
### Loading images
From here, you can load in some files. One at a time:
```python
myfile = '/media/Flashy/image001.png' # define image path
n.openFile(myfile) # open the image
```
Or, as a list:
```python
myfiles = ['/media/Flashy/image001.png', '/media/Flashy/image002.png', '/usr/scott/image003.png'] # define list of image paths
n.fileOpen(myfiles) # open the images
```
_I found these functions under "neutrino.cc" and "neutrino.h"_

### Opening analysis windows, loading configurations
From here, you can open Wavelet window and load in a previously saved configuration (e.g. "wvparams.ini").

```python
# Open the wavelet window
w = n.Wavelet() # open the wavelet window

# Load a previously saved Wavelet configuration, "./wvparams.ini"
qsett = QtCore.QSettings("./wvparams.ini", QtCore.QSettings.IniFormat) # load settings file into Python, and convert type to "QSettings" type for import to Neutrino
w.loadSettings(qsett) # import settings file to Neutrino
```
_I found the Wavelet() function under "neutrino.cc" and "neutrino.h"._
_I found the import settings functions under "GenericPan.h"._

### Running analyses
With your settings loaded, you can now run the analysis!

```python
w.set("image", 1) # Set the Wavelet operations to operate on buffer index 1 (reference interferogram)
w.guessCarrier() # Guess the carrier frequency
w.doWavelet() # Do the Wavelet analysis, spawning new buffers
w.doUnwrap() # Do the unwrap analysis
```
_I found these functions under "nWavelet.cc" and "nWavelet.h"._

## Advanced scripting
### Passing images from Neutrino to Python
For this example, you'll need to download "NumPy". Then, you can import the package to python:
```python
import numpy as np
```

datalist = n.getData(2) # Retrieve the image from the second buffer index, as a list of lists
dataarray = np.array(datalist) # Convert "list of lists" to a NumPy array
```
I did it in two steps for demonstration purposes, but more realistically you would do it in one step:
```python
data = np.array(n.getData(2)) # Retrieve the image from the second buffer index, converting to NumPy array
```