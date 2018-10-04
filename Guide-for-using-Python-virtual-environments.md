There are different libraries implementing virtual environments for Python. The one chosen was **virtualenvwrapper**, which is an extension of the widely used **virtualenv** package. The [reference guide](https://virtualenvwrapper.readthedocs.io/en/latest/) has plenty of useful information and guides

## Installing and setting up the tool

The tool is installed using pip, and some neccesary environment variables have to be set:

```bash
sudo pip3 install virtualenvwrapper
cd
echo "export WORKON_HOME=$HOME/.virtualenvs" >> .bashrc
echo "export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3" >> .bashrc
echo "export VIRTUALENVWRAPPER_VIRTUALENV=/usr/local/bin/virtualenv" >> .bashrc
echo "source /usr/local/bin/virtualenvwrapper.sh" >> .bashrc
source .bashrc
```


## Creating a virtual environment and setting an initialization routine

In order to create a new virtual environment for Python3, the following command is used:

`mkvirtualenv -p python3 <environment-name>`

After creating it, the user will automatically be inside the environment. For getting out of it, it's only necessary to write the command `deactivate` in the command line. For entering an already existing one, the command `workon <environment-name>` needs to be used. The reference guide introduces and explains many other useful commands for managing the environments.

Besides managing Python packages, the virtual environments also allow to run certain scripts automatically when they are activated. The following example shows how to move to the project folder and setup the ROS setup file when the environment is invoked:

1. Once the environment is created, the automatic scripts are stored under the configuration folder, at _/home/<user>/.virtualenvs/<environment-name>/bin_
2. Write the following code in the postactivate script, which will be run after activating the environment, so the ROS and gazebo initialization will be written here:
```bash
export PROJECT_PATH=~/<project-path>/catkin_ws
export FIRMWARE_PATH=$PROJECT_PATH/src/Firmware

source $PROJECT_PATH/devel/setup.bash

source $FIRMWARE_PATH/Tools/setup_gazebo.bash $FIRMWARE_PATH $FIRMWARE_PATH/build/posix_sitl_default
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$FIRMWARE_PATH
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$FIRMWARE_PATH/Tools/sitl_gazebo

cd $PROJECT_PATH

``` 


## Installed Python packages and adding new ones to the project

In order to keep a synchronized project with other members of the team, the used libraries and their versions are kept on a common folder, easy to access. This file has usually the name _requirements.txt_, and is stored in the Python project folder.

In order to install all the packages in the poject specified in the requirements, the following command has to be run (IMPORTANT: Alwasys after activating the virtual environment):

`
pip3 install -r /<project-path>/requirements.txt 
`

For creating the requirements.txt file, writing in it all of the installed packages in the project and their corresponding versions, run the following command (after activating the virtual environment)

`
pip3 freeze > /<project-path>/requirements.txt 
`

## Troubleshooting

* In some systems, after installing the application, when the _virtualenvwrapper.sh_ file is sourced for the first time, it raises an error stating that the virtualenvs folder is not found. In that case, create the corresponding folder in the <home> folder:

    `
    mkdir ~/.virtualenvs
    `



