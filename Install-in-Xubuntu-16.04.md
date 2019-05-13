![Xubuntu Logo](https://github.com/CloudyPadmal/pslab-python/blob/reformat-code/docs/images/wiki_images/xubuntu_logo.png)

## :books: PSLab Python library in Xubuntu
**pslab-python** library can be installed in a [**Xubuntu**](https://xubuntu.org/) PC. This installation process mentioned here was tested on a computer running Xubuntu 16.04 operating system. Before we can install the library, we need root permission throughout the installation and a few dependencies libraries pre-installed. Once all the libraries are set, we can install and use `pslab-python` library.

***

### :scroll: Table of Contents
* [:blue_book: Dependencies and Pre-setup](#blue_book-dependencies-and-pre-setup)
  * [:book: Install and configure Python 3](#book-install-and-configure-python-3)
    * [>>> Check for installed python versions](#-check-for-installed-python-versions)
    * [>>> Install Python 3](#-install-python-3)
    * [>>> Configure Python path](#-configure-python-path)
  * [:book: Install Pip](#book-install-pip)
    * [>>> Install Pip from apt package manager](#-install-pip-from-apt-package-manager)
  * [:book: Install NumPy](#book-install-numpy)
    * [>>> Install NumPy from python package manager (pip)](#-install-numpy-from-python-package-manager-pip)
  * [:book: Install PySerial](#book-install-pyserial)
    * [>>> Install PySerial from python package manager (pip)](#-install-pyserial-from-python-package-manager-pip)
  * [:book: Install SetupTools](#book-install-setuptools)
    * [>>> Install SetupTools from python package manager (pip)](#-install-setuptools-from-python-package-manager-pip)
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

### :blue_book: Dependencies and Pre-setup
This library is based on newer Python versions. It might or might not work with Python 2 versions. The library interacts with a Pocket Science Lab device over a USB port. It does a lot of scientific calculations to get the results out. These features require following libraries and systems pre-installed and configured to function properly.

1. **Python 3.5** or above [:pushpin:](#book-install-and-configure-python-3)
2. **Pip 19.0.3** or above [:pushpin:](#book-install-pip)
3. **NumPy 1.16.3** or above [:pushpin:](#book-install-numpy)
4. **PySerial 3.4** or above [:pushpin:](#book-install-pyserial)
5. **SetupTools 35.0.2** or above [:pushpin:](#book-install-setuptools)

#### :book: Install and configure **Python 3**
This step will guide you through setting up the correct Python version to run PSLab Python app

***

##### >>> Check for installed python versions
Before we proceed any further, check if the python version already installed is meeting the requirement. This can be done by typing the following command in terminal window. Open terminal window by pressing <kbd>CTRL</kbd>+<kbd>Alt</kbd>+<kbd>T</kbd> and type;

```shell
$ python --version
```
This should output something similar to:
```shell
Python 3.4.2
```
If this number is greater than _3.5_, then we do not need to install python again. [Skip](#-configure-python-path) to the section where we configure python path. But if the output is similar to something like:
```shell
Command 'python' not found, but can be installed with:

sudo apt install python3       
sudo apt install python        
sudo apt install python-minimal

You also have python3 installed, you can run 'python3' instead.
```
Try the following command.
```shell
$ python3 --version
```
If this command succeeds to output python version correctly and it is greater than _3.5_, we can [skip](#-configure-python-path) to the python path configuration section to get the previous command working without giving any errors.

***

##### >>> Install Python 3
If the Python version found in "[Check for installed python versions](#-check-for-installed-python-versions)" does not meet dependency requirement, there are few options to install a correct version. Easiest is to use _apt_ package manager. In the same terminal window, type the following command to update the package manager with latest software and install a copy of Python.

```shell
$ sudo apt-get update && sudo apt-get install python3.5 && sudo apt-get install python3.5-dev
```
This will download and install Python 3.5 and it would take a few minutes to complete. Once that is done, we can configure Python path in system.

***

##### >>> Configure Python path
If you have multiple Python instances in your PC, you might need to revisit this section to switch between different Python versions. In this section, we are going to define Python paths in the system.

Find out the location where _apt_ package manager has installed Python 3.5 resources. In the terminal window, type the following command to find out where the Python 3.5 directories are.

```shell
$ whereis python3.5
```
Output of this command would look something similar to:
```
python3: /usr/bin/python3.4 /usr/bin/python3 /usr/bin/python3.4m-config /usr/bin/python3.5m /usr/bin/python3.5 
/usr/bin/python3.4-config /usr/bin/python3.4m /etc/python3.4 /etc/python3 /etc/python3.5 /usr/lib/python3.4 /usr/lib
/python3 /usr/lib/python3.5 /usr/bin/X11/python3.4 /usr/bin/X11/python3 /usr/bin/X11/python3.4m-config /usr/bin
/X11/python3.5m /usr/bin/X11/python3.5 /usr/bin/X11/python3.4-config /usr/bin/X11/python3.4m /usr/local/lib/python3.4 
/usr/local/lib/python3.5 /usr/include/python3.4 /usr/include/python3.4m /usr/share/python3 /usr/share/man/man1
/python3.1.gz
```
Look for a value similar to `/usr/bin/python3.5`. If it is there, we can proceed to the next stage. If there is no such path value in the result, make sure "[Install Python 3](#-install-python-3)" step didn't give any error.

Now in the terminal window, type the following command to add Python 3.5 as a new Python version to the system.
```shell
$ sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.5 10
```
This should not give any errors once executed. Next step is to configure the path. Type the following command in terminal:
```shell
$ sudo update-alternatives --config python
```
Depending on the previous Python versions installed, it would output something similar to:
```shell
There are 2 choices for the alternative python (providing /usr/bin/python).

  Selection    Path                Priority   Status
------------------------------------------------------------
* 0            /usr/bin/python3.5   10        auto mode
  1            /usr/bin/python3.4   5         manual mode
  2            /usr/bin/python3.5   10        manual mode

Press enter to keep the current choice[*], or type selection number:
```
Type the number related to `/usr/bin/python3.5` and press <kbd>Enter</kbd>. Now try following commands once again to check whether the Python version is now set correctly.
```
$ python --version
Python 3.5.2
$ sudo python --version
Python 3.5.2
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
$ python -m pip install --upgrade pip
``` 
This would exit with a result similar to an ending like:
```shell
Successfully installed pip-19.1.1
```
With that being completed, next step is to install other dependency libraries.

#### :book: Install **NumPy**
This step will guide you through installing `NumPy` Python package.

***

##### >>> Install NumPy from python package manager (pip)
Run the following command in terminal window to install `NumPy` from Python package manager.
```shell
$ sudo python -m pip install numpy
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
That's all the dependencies required by PSLab Python library.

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
If there are any corrupted PSLab library instances installed previously, run the following command in a terminal:
```shell
$ make fullclean
```
It will throw many errors saying it cannot delete files if there are any. Because we are using a string matcher to find old components, go through the list to see if there are all **inside a python folder**. 
```
...
rm: cannot remove '/usr/lib/python3/dist-packages/PSL_Apps/templates/__pycache__/graph_and_sheet.cpython-35.pyc': Permission denied
rm: cannot remove '/usr/lib/python3/dist-packages/PSL_Apps/templates/__pycache__/template_graph.cpython-35.pyc': Permission denied
rm: cannot remove '/usr/lib/python3/dist-packages/PSL_Apps/templates/__pycache__/ui_simpleTemplate.cpython-35.pyc': Permission denied
rm: cannot remove '/usr/lib/python2.7/dist-packages/PSL/SENSORS/BH1750.pyc': Permission denied
rm: cannot remove '/usr/lib/python2.7/dist-packages/PSL/packet_handler.pyc': Permission denied
rm: cannot remove '/usr/lib/python2.7/dist-packages/PSL/commands_proto.py': Permission denied
rm: cannot remove '/usr/lib/python2.7/dist-packages/PSL/sciencelab.py': Permission denied
...
```
If you're certain that there are no other system files in it, execute the following command.
```
$ sudo make fullclean
```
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

### :blue_book: Validate installation and Debug
It should be noted that we have installed this library to work with a specific Python version. In order to run and test the library, we should use the same Python version. This can be verified by following steps.

#### :book: Verify pslab-python library
The availability of this library can be verified by trying to import it in a Python script. We can do that by opening a Python terminal and executing an import statement.

Type the following command in a terminal window to open up the correct Python version:
```shell
$ python
```
This will open up a Python console and the version will be displayed at top. Double check if this was the version we installed pslab-python library to.
Type the following Python statement and verify no error is thrown.
```
Python 3.7.1 (default, Oct 22 2018, 11:21:55) 
[GCC 8.2.0] on linux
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
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/usr/lib/python3/dist-packages/PSL/sciencelab.py", line 30, in connect
    raise RuntimeError('Could Not Connect')
RuntimeError: Could Not Connect
```
make sure that the device is connected and both the blue and green LEDs are lit.