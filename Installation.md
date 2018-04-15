## Requirements and Installation
* Python version 3.6
* Pip3

It is suggested to install this project under a virtual environment to avoid conflicts with pre-existing global dependencies. There are instructions on how to do so on the [Python docs](https://packaging.python.org/tutorials/installing-packages/#creating-virtual-environments)

After cloning the repository, download the project dependencies with:
```
pip3 install -r requirements.txt
```
This will install all dependencies except openCV, which can be finicky to install at time.

Lastly, copy the text inside "sample_config.json" into a file called "config.json" located
at the root of the project. The values inside "config.json" will need to be changed to fit your computer.