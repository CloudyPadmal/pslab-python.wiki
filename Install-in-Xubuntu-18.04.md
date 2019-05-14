![Xubuntu Logo](https://github.com/CloudyPadmal/pslab-python/blob/reformat-code/docs/images/wiki_images/xubuntu_logo.png)

## :books: PSLab Python library in Xubuntu
**pslab-python** library can be installed in a [**Xubuntu**](https://xubuntu.org/) PC. This installation process mentioned here was tested on a virtual machine running Xubuntu 18.04 operating system. Before we can install the library, we need root permission throughout the installation and a few dependencies libraries pre-installed. Once all the libraries are set, we can install and use `pslab-python` library.

***

### :scroll: Table of Contents
* [:blue_book: Quick Install using script](#blue_book-quick-install-using-script)
  * [:book: Download the installer script](#book-download-the-installer-script)
* [:blue_book: Dependencies and Pre-setup](#blue_book-dependencies-and-pre-setup)
  * [:book: Install and configure Python 3](#book-install-and-configure-python-3)
    * [>>> Check for installed python versions](#-check-for-installed-python-versions)
    * [>>> Install Python 3](#-install-python-3)
  * [:book: Install Pip](#book-install-pip)
    * [>>> Install Pip from apt package manager](#-install-pip-from-apt-package-manager)
  * [:book: Install NumPy](#book-install-numpy)
    * [>>> Install NumPy from python package manager (pip)](#-install-numpy-from-python-package-manager-pip)
  * [:book: Install PySerial](#book-install-pyserial)
    * [>>> Install PySerial from python package manager (pip)](#-install-pyserial-from-python-package-manager-pip)
  * [:book: Install SetupTools](#book-install-setuptools)
    * [>>> Install SetupTools from python package manager (pip)](#-install-setuptools-from-python-package-manager-pip)
  * [:book: Install Git](#book-install-git)
    * [>>> Install Git from apt package manager](#-install-git-from-apt-package-manager)
  * [:book: Install Make](#book-install-make)
    * [>>> Install make from apt package manager](#-install-make-from-apt-package-manager)
* [:blue_book: Install PSLab Python library](#blue_book-install-pslab-python-library)
  * [:book: Clone or Download pslab-python](#book-clone-or-download-pslab-python)
    * [>>> Clone from main repository](#-clone-from-main-repository)
    * [>>> Download from main repository](#-download-from-main-repository)
  * [:book: Install pslab-python from source](#book-install-pslab-python-from-source)
    * [>>> Full clean up](#-full-clean-up)
    * [>>> Normal installation](#-normal-installation)
* [:blue_book: Validate installation and Debug](#blue_book-validate-installation-and-debug)
  * [:book: Verify pslab-python library](#book-verify-pslab-python-library)
  * [:book: Verify PSLab device connection with pslab-python library](#book-verify-pslab-device-connection-with-pslab-python-library)
***
### :blue_book: Quick Install using script
In order to make installation easier, we have prepared a script to download and install all dependencies and libraries automatically. In order to execute that, download the installation script and execute it following the instructions given below.

#### :book: Download the installer script
Open terminal window by pressing <kbd>CTRL</kbd>+<kbd>Alt</kbd>+<kbd>T</kbd> keys and navigate to a folder where you have full access. Download the script using following command:
```
$ wget https://raw.github.com/fossasia/pslab-desktop-apps/master/Installers/pslab-python-installer-xubuntu-1804.sh
```
Once the download is completed, make the installer script an executable.
```
chmod +x pslab-python-installer-xubuntu-1804.sh
```
Now execute the script using following command and observe the installation. You may be asked to enter root password to install libraries. In such cases, type your computer password and press <kbd>Enter</kbd>.
```
./pslab-python-installer-xubuntu-1804.sh
```
***
### :blue_book: Dependencies and Pre-setup
This library is based on newer Python versions. It might or might not work with Python 2 versions. The library interacts with a Pocket Science Lab device over a USB port. It does a lot of scientific calculations to get the results out. These features require following libraries and systems pre-installed and configured to function properly.

1. **Python 3.5** or above [:pushpin:](#book-install-and-configure-python-3)
2. **Pip 19.0.3** or above [:pushpin:](#book-install-pip)
3. **NumPy 1.16.3** or above [:pushpin:](#book-install-numpy)
4. **PySerial 3.4** or above [:pushpin:](#book-install-pyserial)
5. **SetupTools 35.0.2** or above [:pushpin:](#book-install-setuptools)
6. **Git 2.17.1** or above [:pushpin:](#book-install-git)
7. **Make 4.1** or above [:pushpin:](#book-install-make)

#### :book: Install and configure **Python 3**
This step will guide you through setting up the correct Python version to run PSLab Python app

***

##### >>> Check for installed python versions
Before we proceed any further, check if the python version already installed is meeting the requirement. This can be done by typing the following command in terminal window. Open terminal window by pressing <kbd>CTRL</kbd>+<kbd>Alt</kbd>+<kbd>T</kbd> and type;

```shell
$ python3 --version
```
This should output something similar to:
```shell
Python 3.6.7
```
If this number is greater than _3.5_, then we do not need to install python again. [Skip](#-configure-python-path) to the section where we configure python path.

***

##### >>> Install Python 3
If the Python version found in "[Check for installed python versions](#-check-for-installed-python-versions)" does not meet dependency requirement, there are few options to install a correct version. We will use original source to install Python 3.7.3 version. Type the following command to download the setup files and extract it.

```shell
$ wget https://www.python.org/ftp/python/3.7.3/Python-3.7.3.tgz
$ tar -xvf Python-3.7.3.tgz
```
Before we move further, it is recommended to install the following libraries to support Python 3.7. Install them by typing following commands in terminal
```
$ sudo apt-get update && sudo apt-get install gcc zlib1g-dev libffi-dev -y
```
Then we can proceed with the installation. Move into the extracted source code folder and execute the configure command as follows:
```
$ cd Python-3.7.3
$ ./configure 
```
This could take a while setting up the installation. Once that is complete, execute the following set of commands in sequence to install Python 3.7.3
```shell
$ make
$ make install
```
If there comes an error saying command make not found, install it using:
```
$ sudo apt-get install make
```
Once the installation is complete, check Python version to see if has upgraded to 3.7.3 version. Try following commands once again to check whether the new Python versions are now set correctly.
```
$ python3 --version
Python 3.7.3
$ sudo python3 --version
Python 3.7.3
```
If both the versions are same and greater than _3.5_, we have successfully completed step one installing and configuring Python 3..

#### :book: Install **Pip**
This step will guide you through setting up `Pip`, a python package manager that is used in downloading and setting up other dependencies.

***

##### >>> Install Pip from apt package manager
Easiest method to install Pip is using _apt_ package manager. Type the following command in terminal window.
```shell
$ sudo apt-get update && sudo apt-get install python3-pip
```
It is good to upgrade the pip package before we finish up this step. Type the following command in terminal window.
```shell
$ python3 -m pip install --upgrade pip
``` 
This would exit with a result similar to an ending like:
```shell
Successfully installed pip-19.1.1
```
If this throws an error similar to following with an error:
```
...
pip is configured with locations that require TSL/SSL, however the ssl module in Python is not available.
...
```
Try installing some packages to fix that issue and reinstall Python 3.7.3 following instructions provided in "[>>> Install Python 3](#-install-python-3)" and do not install pip3 separately but do only the upgrade part mentioned in "[>>> Install Pip from apt package manager](#-install-pip-from-apt-package-manager)";
```
$ sudo apt-get install libssl-dev libncurses5-dev libsqlite3-dev libreadline-dev libtk8.5 libgdm-dev libdb4o-cil-dev libpcap-dev
```
and reattempt the previous pip upgrade step.
With that being completed, next step is to install other dependency libraries.

#### :book: Install **NumPy**
This step will guide you through installing `NumPy` Python package.

***

##### >>> Install NumPy from python package manager (pip)
Run the following command in terminal window to install `NumPy` from Python package manager.
```shell
$ sudo python3 -m pip install numpy
```
If the output is something similar to the following and the version number is above `1.16`, that means `NumPy` is already available in our system.

```shell
Requirement already satisfied: numpy in /usr/local/lib/python3.7/dist-packages (1.16.3)
```
If the version number is below `1.16`, upgrade the `NumPy` library by running the following command in terminal:
```
$ sudo python -m pip install numpy --upgrade
```
After `NumPy`, install `PySerial` library

#### :book: Install **PySerial**
This step will guide you through installing `PySerial` Python package.

***

##### >>> Install PySerial from python package manager (pip)
Run the following command in terminal window to install `PySerial` from Python package manager.
```shell
$ sudo python -m pip install pyserial
```
If the output is something similar to the following and the version number is above `3.4`, that means `PySerial` is already available in our system.

```shell
Requirement already satisfied: pyserial in /usr/local/lib/python3.7/dist-packages (3.4)
```
If the version number is below `3.4`, upgrade the `PySerial` library by running the following command in terminal:
```
$ sudo python -m pip install pyserial --upgrade
```
Last dependent library to install is Python SetupTools.

#### :book: Install **SetupTools**
This step will guide you through installing `SetupTools` Python package.

***

##### >>> Install SetupTools from python package manager (pip)
Run the following command in terminal window to install `PySerial` from Python package manager.
```shell
$ sudo python -m pip install setuptools
```
If the output is something similar to the following and the version number is above `35.0.2`, that means `SetupTools` is already available in our system.
```shell
Requirement already satisfied: setuptools in /usr/lib/python3/dist-packages (39.0.1)
```
If the version number is below `35.0.2`, upgrade the `SetupTools` library by running the following command in terminal:
```shell
$ sudo python -m pip install setuptools --upgrade
```
#### :book: Install **Git**
This step will guide you through installing `Git` version controlling tool.

***

##### >>> Install Git from apt package manager
Run the following command in terminal window to install `git` from apt package manager.
```shell
$ sudo apt-get install git
```
#### :book: Install **Make**
This step will guide you through installing `Make` build tool.

***

##### >>> Install Make from apt package manager
Run the following command in terminal window to install `make` from apt package manager.
```shell
$ sudo apt-get install make
```

That's all the dependencies required by PSLab Python library.

***

### :blue_book: Install PSLab Python library
PSLab Python library is hosted in a GitHub repository. Link to the repository is https://github.com/fossasia/pslab-python. In this section, we will download the source code and install the library in system.

#### :book: Clone or Download **pslab-python**
This step will guide you through downloading/cloning the source code for `pslab-python` library. There are two options to get the library files into computer. One is to use `git` to clone the repository. Second is to download the source as a zip file from GitHub website.

***

##### >>> Clone from main repository
The production source code is hosted in the main branch of pslab-python GitHub repository. In order to close the source code, run the following command in terminal window.
```shell
$ git clone -b master https://github.com/fossasia/pslab-python.git
```
This will download the source code into a folder named `pslab-python`

***

##### >>> Download from main repository
If a user chose not to clone, but to download a release instead, do so by downloading the latest release in [releases](https://github.com/fossasia/pslab-python/releases).

* :clipboard: [Version 1.0.1](https://github.com/fossasia/pslab-python/archive/v1.0.1.zip)
* :clipboard: [Version 1.0.0](https://github.com/fossasia/pslab-python/archive/v1.0.0.zip)

#### :book: Install **pslab-python** from source
PSLab Python library uses a makefile to install the library in correct location.

##### >>> Full clean up
If you encounter any instances where there are any corrupted PSLab library instances installed previously causing errors when using the library, run the following command in a terminal:
```shell
$ make fullcleanup
```
It will look for installed PSLab instances, both python library and desktop libraries and prompt you to verify if the files are fine to be deleted.
```
/usr/local/lib/python3.7/site-packages/PSL
/usr/local/lib/python3.7/site-packages/PSL_Apps
/usr/local/lib/python3.7/site-packages/PSL-1.1.0-py3.7.egg-info
/usr/local/lib/python3.7/site-packages/PSL_Apps-1.1.0-py3.7.egg-info
/usr/share/pslab/PSL_Resources
/usr/share/pslab
/opt/pslab-desktop
/opt/pslab-python
/usr/local/bin/Experiments
Confirm if you want to remove all these files.. [Y/N]
```
If you're certain that there are no other system files in it, execute the following command. Go through the list of folders to double check and press <kbd>Y</kbd> to confirm.

##### >>> Normal installation
Now run the following commands in sequence to complete the installation.

```shell
$ sudo make clean
```
This will clean up the system to remove any previous pslab-python versions installed.
```shell
$ make all
```
This command will build the source code and prepare it for installation
```shell
$ sudo make install
```
This will perform the installation and will output a result similar to:
```shell
...
byte-compiling /usr/local/lib/python3.5/dist-packages/PSL/sensorlist.py to sensorlist.cpython-35.pyc
byte-compiling /usr/local/lib/python3.5/dist-packages/PSL/sciencelab.py to sciencelab.cpython-35.pyc
byte-compiling /usr/local/lib/python3.5/dist-packages/PSL/analyticsClass.py to analyticsClass.cpython-35.pyc
byte-compiling /usr/local/lib/python3.5/dist-packages/PSL/packet_handler.py to packet_handler.cpython-35.pyc
running install_egg_info
running egg_info
creating PSL.egg-info
writing requirements to PSL.egg-info/requires.txt
writing top-level names to PSL.egg-info/top_level.txt
writing PSL.egg-info/PKG-INFO
writing dependency_links to PSL.egg-info/dependency_links.txt
writing manifest file 'PSL.egg-info/SOURCES.txt'
reading manifest file 'PSL.egg-info/SOURCES.txt'
writing manifest file 'PSL.egg-info/SOURCES.txt'
Copying PSL.egg-info to /usr/local/lib/python3.5/dist-packages/PSL-1.1.0.egg-info
running install_scripts
# rules for udev
mkdir -p /lib/udev/rules.d
install -m 644 99-pslab.rules /lib/udev/rules.d/99-pslab
```
If you encounter any errors, please double check if all the dependencies are installed and the versions are matched. If the problem is still persisting, please drop us a message in [pslab-gitter](https://gitter.im/fossasia/pslab) or [pslab-google-group](https://groups.google.com/forum/#!forum/pslab-fossasia)

***

### :blue_book: Validate installation and Debug
It should be noted that we have installed this library to work with a specific Python version. In order to run and test the library, we should use the same Python version. This can be verified by following steps.

#### :book: Verify pslab-python library
The availability of this library can be verified by trying to import it in a Python script. We can do that by opening a Python terminal and executing an import statement.

Type the following command in a terminal window to open up the correct Python version:
```shell
$ python3
```
This will open up a Python console and the version will be displayed at top. Double check if this was the version we installed pslab-python library to.
Type the following Python statement and verify no error is thrown.
```
Python 3.7.3 (default, May 13 2019, 22:45:59) 
[GCC 7.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from PSL import sciencelab
```
If the prompt moved to next line without throwing any error, that means the library is set and ready to use. But if the output is similar to:
```
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ModuleNotFoundError: No module named 'PSL'
```
that means the library did not install successfully or it did not install into the Python version using. Try double checking the Python versions and reinstall the pslab-python library following the instructions given in "[Install PSLab Python Library](#blue_book-install-pslab-python-library)"

#### :book: Verify PSLab device connection with pslab-python library
This step requires a PSLab device. Try connecting your PSLab device with a USB cable and run the following Python statements in a Python console.

```python
from PSL import sciencelab
I = sciencelab.connect()
print(I.get_capacitance())
```
If this program outputs a value similar to `9.1279170e-12`, that means the device connection is successful. If it outputs something similar to:
```
Device not found. Programs already using : {'/dev/ttyACM0'}
Err
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/usr/local/lib/python3.7/site-packages/PSL/sciencelab.py", line 26, in connect
    raise RuntimeError('Could Not Connect')
RuntimeError: Could Not Connect
```
make sure that the device is connected and both the blue and green LEDs are lit.