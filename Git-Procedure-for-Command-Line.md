# Git Procedure For Corn Yield App
Introduction: In order for source control to be effective, a standard procedure must be developed for it. Following is the general outline of how git/github will be used for our group’s senior project.

If you are not familiar with Git, I recommend you download Git Extensions (https://gitextensions.github.io/). Git Extensions is a free, visual Git interface that allows the user to control git without using the command line.

The biggest point I want to drive home is that you NEVER develop directly on the master branch. I don’t care if it is just a one character fix. Create a branch, make the change on your branch, and rebase that branch onto master. Master should never have any pushes directly to it when you are working on a project with multiple developers on the team.

## Cloning the repository (Command Line):

To start, create a folder on your computer in any location you please and name it whatever you want (hopefully something related to the project).

### FOR WINDOWS:
If you have Git on your system path, open up a command prompt window and change directories into the folder you created. Otherwise, open the Git console and change directories into the folder you created. Run the following command: `git clone https://github.com/KSU-CS-Software-Engineering/Corn-Yield-App.git Corn Yield App`
This will create a folder within your folder that you created named “Corn Yield App” and it will contain all files that are on the repository.

### FOR UNIX:
Git should come installed on your system already, so change directories into the folder you created and run: `git clone https://github.com/KSU-CS-Software-Engineering/Corn-Yield-App.git Corn Yield App`. This creates a folder called “Corn Yield App” and it will contain all files in the repository.

## Updating your repository to include pushed changes:

### FOR WINDOWS & UNIX:
Cd into the directory that contains the cloned repository and run the command: `git pull`. This will clone the repository and merge the remote branch heads to the current branch, bringing your repository up to speed. THIS ONLY WORKS IF YOU ARE PULLING CHANGES FROM THE SAME BRANCH. Ex: you have a branch checked out called “my_branch”. A teammate is also doing work on “my_branch” and pushes changes to the branch. If you run `git pull`, it will pull the changes that your teammate mate to the remote repository to your local repository.

## Creating a new branch for a feature:

### FOR WINDOWS & UNIX:
Make sure that your command line instance is in the repository’s directory and run the command: `git checkout -b "name_of_your_branch”`. This will create a new branch and automatically switch the repository over to that new branch. In order to switch between multiple branches, the command is very similar: `git checkout name_of_branch_to_switch_to`. This will check out the specified branch for you to work on. Before creating a new branch or changing to a different branch, make sure all of your work is checked in and pushed. Before creating a new branch, always make sure that the branch you are creating from is the master branch. All branches should start from the master branch.

## Committing and Pushing Changes:

### FOR WINDOWS & UNIX:
In order to store your changes on the repository, you must commit and push the changes in the project. Make sure your command window instance is in the repository directory you created and run the command: `git add .`. This specifies that you are staging all of the files that have changes to be committed to the repository. If you only want specific files to be committed, the command is: `git add filename`. After you have staged all of your files and are ready, run the command: `git commit -m “commit message here”`. All commits should have a commit message briefly describing what you are committing. This helps organize the commits and provides clarity on what you were doing. Once you have committed your files, run the command: `git push`. This pushes your committed changes to your personal branch that you are (hopefully) working on. Now all of your changes are committed and stored, and you are welcome to checkout the master branch and create a new branch to start working on something else.

## Making a pull request
Once you feel you have completed work that is sufficient enough to be sent in for a “code review”, you will need to create a pull request on the github repository. The instructions for such can be found here:  https://help.github.com/articles/creating-a-pull-request/

A pull request should only be merged in once the other team members are able to view the changes and determine that they are acceptable. I.e. do the changes have tests built for them already or is the code not documented.
