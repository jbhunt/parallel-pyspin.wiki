## Installing parallel-pyspin ##
You can install version 0.2.dev3 of this package via pip. This version has been tested, but not exhaustively. If you use it and find a bug feel free to open an issue.
1. `pip install parallel-pyspin==0.2.dev2`

You can also install the package from source by cloning the github repo and running the setup script.
1. `git clone https://github.com/jbhunt/parallel-pyspin.git`
2. `cd ./parallel-pyspin`
3. `python -m setup.py install`

## Installing Spinnaker and PySpin ##
This package depends on the Spinnaker SDK and its Python wrapper - PySpin. You will need to manually install this dependency (sorry, there's no way to automate it).

### Method 1 ###
You can follow the procedure for installation provided by FLIR. Take a look [here](https://www.flir.com/products/spinnaker-sdk). If you are using an operating system other than Ubuntu 18.04 or a Python version less than 3.6, this is the recommended approach.

### Method 2 ###
Alternatively, if you are using Ubuntu 18.04 and Python 3.6+ I created a script that takes care of the installation for you. Follow these steps:

1. There's a folder which contains some libraries, a list of dependencies, the PySpin Wheel, and an installation script [here](https://github.com/jbhunt/parallel-pyspin/tree/master/spinnaker). To download this folder you can either clone the whole github repository: `git clone https://github.com/jbhunt/parallel-pyspin/` and navigate to this folder, or you can use subversion to download just this folder and its contents: `svn checkout https://github.com/jbhunt/parallel-pyspin/trunk/spinnaker`. If you don't already have subversion installed you can install it like this: `sudo apt-get install subversion`.

2. Part of the installation procedure is increasing the memory limit for USB device buffers. By default Ubuntu caps USB device buffers at 16 MB ([source](https://www.flir.com/support-center/iis/machine-vision/application-note/understanding-usbfs-on-linux)). This can cause issues if you are using a camera with high resolution or at a high framerate or when using multiple cameras. To permanently modify the limit on USB device buffers use the `--increase-memory-limit` flag and specify the new buffer size with the `--memory-limit` argument. Make sure to run the script with root privileges***: `sudo python -m ./spinnaker/install.py --increase-memory-limit --memory-limit 1200`.

This script takes care of steps 1-3 of the procedures for installation outlined in the Spinnaker [README](https://github.com/jbhunt/parallel-pyspin/blob/master/spinnaker/README) as well as the installation of the PySpin Wheel. There are additional steps that you might need to complete if you are using a GigE camera or if you'd like to use the SpinView GUI.

*** Just a heads up. This script is going to modify a file that is necessary for booting Ubuntu with GRUB.