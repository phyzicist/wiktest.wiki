# Zero to Python in one page

Note: Tested on Ubuntu 13.10 64-bit system. Installation script “mybash” is definitely for Ubuntu.

Pull down the latest source code from GitHub:

```bash
sudo apt-get install git
git clone git://github.com/aflux/neutrino
```

Navigate into the source code folder.
```bash
cd neutrino
```
Copy “mybash” and “st.py” into that folder. Follow the instructions within the “mybash” installation script to run it:
```bash
chmod +x mybash
./mybash
```

Test that Neutrino opens a window by running:
```bash
./runme.sh
```
Close Neutrino.
Open a python shell via:
```bash
 ./pyrun.sh
```
Within the python shell, open a Neutrino instance (instructions on wiki have been packaged into “st.py”)
```python
import st
q, n = st.init()
```
“n” is your neutrino instance (neutrino.cc/.h). Open the wavelet window (nWavelet.cc/.h).
```python
w = n.Wavelet()
```
This is where my knowledge gets shaky. I don’t know how to get to the modify attributes in this window. Eventually, (after loading data), call functions such as:
```python
w.doWavelet()
w.doUnwrap()
```
You can open other windows, like the math operations window (nOperator.cc/.h).
```python
ma = n.MathOperations()
```
After loading data, you can call functions such as:
```python
ma.doOperation()
```
