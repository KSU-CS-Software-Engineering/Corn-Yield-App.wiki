# Requirements and Installation
* Python version 3.6
* Pip3

It is suggested to install this project under a virtual environment to avoid conflicts with pre-existing global dependencies. There are instructions on how to do so on the [Python docs](https://packaging.python.org/tutorials/installing-packages/#creating-virtual-environments)

After cloning the repository, download the project dependencies with:
```
$ pip3 install -r requirements.txt
```
This will install all dependencies except openCV, which provides C bindings to image manipulation functions. This module can be installed through pip3, but your results may vary. 
```
$ pip install opencv-python
```
Our team ran into issues where the PIP package would lack the definitions and/or underlying C implementation of functions like ```adaptiveThreshold```, but there is no guarantee that this has not changed. If you run into any errors regarding OpenCV functions not existing, you'll have to install the binaries in your python environment manually.

Lastly, copy the text inside "sample_config.json" into a file called "config.json" located
at the root of the project. The values inside "config.json" will need to be changed to fit your computer.