# How to launch the User Interface:
Launch roscore
If you want to test the connection use command: _rostopic echo /pathplanner/path_ to subscribe to messages. 
Launch roslaunch rosbridge_server rosbridge_websocket.launch
Open the main.html file in any browser. 
Send a message using the submit button. 
The Google Map doesn't work and probably won't be fixed. The API is no longer free. 

You might need to install rosbridge_server. _sudo apt-get install ros-<ROS-VERSION>-rosbridge-suite_
