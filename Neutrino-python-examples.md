# Neutrino python examples

## Prerequisites
Before scripting Neutrino in Python, ensure your system is properly configured.

1. If compiling from source, you have run the nMakefile with "py" as a target (see installation instructions)

2. You have a file called "PyNeutrino.so" (or Mac/Windows equivalent to ".so") in your source files root folder

3. Neutrino runs properly, either via "./Neutrino" (if you did your own installation) or "./runme.sh" (if you followed my instructions for installation).

If you cannot run Neutrino, or you cannot find "PyNeutrino.so" (or Mac/Windows equivalent) in your source files root folder, you are not yet ready to run Python scripts in Neutrino.

## Initialization
### Opening the interactive Python shell
From within a shell, navigate to the source files folder (this is the folder which contains "PyNeutrino.so"). Open a Python terminal by typing "python". From this Python shell, import some dependencies:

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
### What can I do now?
By running the above Python code, you have opened an instance of Neutrino, "n". You can now call any functions found within "src/neutrino.h" and "src/neutrino.cc". You can also call any functions found within "src/nGenericPan.h" and "src/nGenericPan.cc" (these functions are available any windows, a.k.a. "pans", be it a Neutrino window, Wavelet window, Math Operations window, etc.).

For example, in "neutrino.cc" there is a function defined:
```C++
void
neutrino::zoomOut() {...
```

So, I can call this function in Python as:
```python
n.zoomOut()
```
Voila! My image zooms out.

In "nGenericPan.cc" I find a function to restore default settings:
```C++
void nGenericPan::loadDefaults() {...
```
Which I can call in Python as:
```python
n.loadDefaults()
```
My default settings are restored!

There are a couple of very tricky disclaimers required that I will now mention. First of all, Python will do its best to convert data types, but it cannot always do the conversion. For example, if you see a function in C++ with an argument of type "QStringList", you can call it with an argument of type "Python list" -- Python will do the conversion. On the other hand, if you see a function in C++ with a custom or complicated type like "nPhysD" (the class Neutrino uses for image buffers), Python cannot make this conversion without your help. If you try to call the function with a normal Python data type, the function will fail. Instead, you need to define a variable of type nPhysD from within Python (using the class definition, found in a separate .h file, as a guide), and feed _that_ into the function. Disclaimer: I have never actually made an "nPhysD" type within Python. I have made a "QSettings" type (see example directly below).

Secondly, and very importantly, sometimes *the same function is defined in multiple ways* within a C++ file. In this case, only the _final_ definition can be called from Python.

Here is an example of the second disclaimer. In "src/GenericPan.cc", we see a function to load window configuration settings defined in three different ways:
```C++
void nGenericPan::loadSettings() {... // Opens the file dialog window and lets you locate your ".ini" file
void nGenericPan::loadSettings(QString settingsFile) {... // Directly loads settings from specified ".ini" file
void nGenericPan::loadSettings(QSettings *settings) {... // Directly loads settings from specified "QSettings" variable
```
Python only recognizes the final definition, unfortunately. This means you cannot call:
```python
n.loadSettings() # Not enough arguments!
n.loadSetting("./mysettings.ini") # Argument is string type, not "QSettings" type!
```

If you want to load settings from Python, the workaround is that you must define a "QSettings" variable in Python and pass that in so as to satisfy the third and final definition of "nGenericPan::loadSettings". The "QSettings" class is defined online, at http://pyqt.sourceforge.net/Docs/PyQt4/qtcore.html. You can find other "Q" type definitions at http://pyqt.sourceforge.net/Docs/PyQt4/qtcore.html.

```python
# Define a variable of type "QSettings" using my .ini settings file as the source
qsett = QtCore.QSettings("./mysettings.ini", QtCore.QSettings.IniFormat) # load settings file into Python, and convert type to "QSettings" type
# 
n.loadSettings(qsett) # Load in my settings according to the third and final definition of "nGenericPan::loadSettings"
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
_I found these functions under "src/neutrino.cc" and "src/neutrino.h"_

### Opening analysis windows, loading configurations
From here, you can open Wavelet window and load in a previously saved configuration (e.g. "wvparams.ini").

```python
# Open the wavelet window
w = n.Wavelet() # open the wavelet window

# Load a previously saved Wavelet configuration, "./wvparams.ini"
qsett = QtCore.QSettings("./wvparams.ini", QtCore.QSettings.IniFormat) # load settings file into Python, and convert type to "QSettings" type for import to Neutrino
w.loadSettings(qsett) # import settings file to Neutrino
```
_I found the Wavelet() function under "src/neutrino.cc" and "src/neutrino.h"._
_I found the import settings functions under "src/GenericPan.h"._

### Running analyses
With your settings loaded, you can now run the analysis!

```python
w.set("image", 1) # Set the Wavelet operations to operate on buffer index 1 ("image" refers to the first Wavelet dropdown menu. The variable name "image" was found by hovering over the dropdown menu.)
w.guessCarrier() # Guess the carrier frequency
w.doWavelet() # Do the Wavelet analysis, spawning new buffers
w.doUnwrap() # Do the unwrap analysis
```
_I found these functions under "src/pans/nWavelet.cc" and "src/pans/nWavelet.h"._

You can open other windows, like the math operations window:
```python
ma = n.MathOperations()
```
And after loading data, you can call functions such as:
```python
ma.doOperation()
```
_I found these functions under "src/pans/nOperators.cc" and "src/pans/nOperators.h"._

## Advanced scripting
### Passing images from Neutrino to Python
For this example, you'll need to download "NumPy". Then, you can import the package to python:
```python
import numpy as np

datalist = n.getData(2) # Retrieve the image from the second buffer index (image represented as a list of lists)
dataarray = np.array(datalist) # Convert "list of lists" to a NumPy array
```
I did it in two steps, but more realistically you would do it in one step:
```python
data = np.array(n.getData(2)) # Retrieve the image from the second buffer index, converting to NumPy array
```
And FYI, if we pass no buffer index argument, this function returns the current buffer.
```python
data = np.array(n.getData()) # Retrieve the image from the current buffer, converting to NumPy array
```
_The "getData" function is defined in "src/nGenericPan.h" and "src/nGenericPan.cc"._

### Passing images from Python to Neutrino
For this example, you'll need to download both "NumPy" and "SciPy".
```python
import numpy as np
from scipy import misc

myarray = misc.imread('/media/Flashy/image001.png') # use Python to read the image into a NumPy array
n.setData(myarray.tolist(), 2) # insert the NumPy array into Neutrino buffer 2
```
This method might be used to load images from sources that Neutrino does not recognize, but Python does (such as a camera image stream).

_The "setData" function is defined in "src/nGenericPan.h" and "src/nGenericPan.cc"._