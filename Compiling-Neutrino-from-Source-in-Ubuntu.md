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
Copy the bash script downloaded from the wiki, “mybash”, into that folder (copy and paste the contents, found [here](https://github.com/phyzicist/wiktest/wiki/Ubuntu-Bash-Script-%28Compiling-Neutrino-Source%29), into a file called "mybash"). Follow the instructions found within the comments to run it:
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
Now that you are within the python shell, follow the python scripting instructions on the Wiki!