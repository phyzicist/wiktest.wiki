# Zero to Python in one page

Note: Tested on Ubuntu 13.10 64-bit system. Installation script “mybash” is definitely for Ubuntu.

Pull down the latest Neutrino source code from GitHub:

```bash
sudo apt-get install git
git clone git://github.com/aflux/neutrino
```

Navigate into the source code folder.
```bash
cd neutrino
```
Copy “mybash” into that folder (See the wiki for a copy of this script). Follow the instructions within the “mybash” installation script to run it:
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
Now that you are within the python shell, follow the instructions on the Wiki!