# How to launch the User Interface:
You might need to install rosbridge_server before starting. Use command: _sudo apt-get install ros-(ROS VERSION)-rosbridge-suite_
* Launch roscore
* If you want to test the connection use command: _rostopic echo /pathplanner/path_ to subscribe to messages. 
* Launch _roslaunch rosbridge_server rosbridge_websocket.launch_
* Open the main.html file in any browser. 
* Send a message using the submit button. 

The Google Map doesn't work and probably won't be fixed. The API is no longer free. 


# Message protocol

## dronelink/start
| Field Name | Type | Units | Description |
|--|--|--|--|
| layout.dim | list | -- | Not used|
| layout.offset | uint8 | -- | Not used |
| data[d1, d2] | [Int16, Int16] | [1/0, 1/0] | [Start, Payload] |

The integers are used as boolean flags e.g. a [1, 1] indicates a start flight command with payload

Help: 
http://wiki.ros.org/roslibjs/Tutorials/BasicRosFunctionality