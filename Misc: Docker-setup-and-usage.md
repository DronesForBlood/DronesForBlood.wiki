# Remarks Regarding Docker
It seems like active development in docker is slow and together with individual computers requirement for gpu drivers not a good idea for simulations with gazebo ui. Doing a quick change requires the image to be rebuilt, container to be recreated and everything to get compiled again. Is a process that takes unnecessary time and will create an annoyance.

Instead it is considered to use docker for deployment of a functional system with possible tests. So the docker image will be used to test developed code and systems in itself and can be used for deployments, but will not be used as the active developers toolchain. Instead the gap from people running ros-kinetic and ros-melodic will be fixed by using python future package that allows for python2 to run python3 programs. Virtual environments for python will be used for each node to not create conflicts. 

This way every developer maintain their own environment with the software target of ros-melodic and python3, while having a docker image that can be used as deployment. The docker image do get a lower priority in this project as it is more "nice to have", than absolute necessity. 






# Install Docker and Docker-compose
To use docker you need to install docker by following instructions here: https://docs.docker.com/install/linux/docker-ce/ubuntu/  

Remember to add your user to docker group after install by running the following command with your username.
```
sudo usermod -aG docker $USER
```  
Afterwards you need to log out and in to be able to run docker commands. 

Then install docker-compose by running the following lines:
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.22.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose  
sudo chmod +x /usr/local/bin/docker-compose
```

# Building images and running them
To build all images stand in the root folder of this github repository.
```docker-compose build``` 
builds the images. Can take long first time. 

To run them use 
... the script in testing start_containers I assume. 

# See Simulation
How to connect and see the gazebo, or does it get launched on host machine?

# Connect with QGround Control
Setup manual connection in settings under `Comm Links`
Add new comm link with localhost and port 14557

# Workflow
Show how workflow is for making changes to code and rebuilding the image 