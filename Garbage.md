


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
