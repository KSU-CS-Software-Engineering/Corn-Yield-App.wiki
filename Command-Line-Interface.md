Currently, everything relating to the program flow is controlled from a command line interface created by us. The tool acts as a way for us to interact with all parts of the program from a central location. The program is ran with the following command, while in the base directory of the repository.: `python corn_app.py --path 'path/to/an/image/directory' --modelname 'nameOfModel'`

In order to run the program with the necessary functionality, there are a number of flags that are used to determine what is being ran when the command tool is used. They are as follows:
* `-e` or `--export`: Exports the photos after they have been processed with the image processing tools we utilized.
* `-d` or `--data`: Creates the data.csv file that is used for training the given photoset.
* `-t` or `--train`: Trains the model from the data.csv file that is provided to the tool.
* `-c` or `--count`: Gets the count of kernels of all the photos in the directory that has been provided in the path argument.
* `-f` or `--features`: Extracts the features from the kernel images that are in the directory provided.
* `-a` or `--all`: Performs all of the functionality of the app. Processes the features, generates the data for training the model, and trains the model.