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



docker-compose up
builds all the images at once...