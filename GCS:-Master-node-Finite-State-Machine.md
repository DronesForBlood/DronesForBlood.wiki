
# States

* START: Void state for starting execution. It waits until the user link reports the request of a new operation (Through the bool _new_operation_)
* ARM
* TAKING OFF:
* FLYING
* CALCULATE PATH
* UPLOAD MISSION
* LANDING


![States diagram](https://github.com/DronesForBlood/DronesForBlood/blob/gcs_master/resources/states_diagram.png)

# Publisher/Subscriber interfaces

## Interface with mavlink

| Publisher or Subscriber | Topic | Msg Format | Rate of publishing |
|--|--|--|--|
| Publisher | mavlink_heartbeat_tx | mavlink_lora_heartbeat | 2 Hz |
| Subscriber | mavlink_heartbeat_rx | mavlink_lora_heartbeat | < 0.5 Hz |
| Subscriber | mavlink_interface/command/ack | mavlink_lora.msg.mavlink_lora_command_ack | -- |
| Publisher| mavlink_interface/command/arm_disarm | std_msgs.msg.Bool | -- |
| Publisher| mavlink_interface/command/takeoff | mavlink_lora.msg.mavlink_lora_command_takeoff | -- |
| Subscriber | mavlink_pos | mavlink_lora.msg.mavlink_lora_pos | 10 Hz |
| Subscriber | mavlink_interface/mission/current | std_msgs.msg.UInt16 | ?? |
| Publisher| mavlink_interface/command/land | mavlink_lora.msg.mavlink_lora_command_land | -- |
| Publisher| mavlink_interface/mission/mavlink_upload_mission | mavlink_lora.msg.mavlink_lora_mission_list | -- |

## Interface with dronelink

| Publisher or Subscriber | Topic | Msg Format | Rate of publishing |
|--|--|--|--|
| Subscriber | dronelink/start   | std_msgs.msg.Bool   | -- |
| Subscriber | dronelink/destination   | geometry_msgs.msg.Point  | -- |


## Interface with pathplanner

| Publisher or Subscriber | Topic | Msg Format | Rate of publishing |
|--|--|--|--|
| Publisher| gcs_master/calculate_path | std_msgs.msg.Bool | -- |
| Subscriber| pathplanner/mission_list | mavlink_lora.msg.mavlink_lora_mission_list | -- |


# Output signals / flags

* ARM: Indicates that the drone has to be armed
* TAKE_OFF: Indicates that the drone shall start the take-off operation
* LAND: Indicates that the drone shall start the land operation
* FLY: Indicates that the drone is in normal flight situation
* CALCULATE_PATH: Indicates that the path planner shall calculate a new path
* EMERGENCY_LANDING: Indicates that the drone shall do an emergency landing
* WAYPOINT_REACHED: Indicates that the current waypoing has been reached

# Input variables

* height (float): Altitude of the drone, in meters
* position (list[float, float]): X and Y coordinates of the position of the drone
* destination (list[float, float]): X and Y coordinates of the destination point
* next_waypoint (list[float, float]): X and Y coordinates of the next waypoint in the drone route
* distance_to_station (float): Distance to the closest docking station, in meters
* ready
* armed
* acknowledge (bool): Indicates that the drone correctly received the last command
* batt_ok (bool): Indicates that the battery level is high enough for keep performing a normal flight
* comm_ok (bool): Indicates that the communication with the drone is ok
* on_air: UNUSED
* new_waypoint: Indicates that a new waypoint has been received from the path planner
* new_operation (bool): Indicates that the user link is requesting a new operation. It is set to true when the subscriber receives the flag, and to false when the FSM processes it.
* max_lowbatt_distance (float): Maximum distance that the drone can cover after entering low battery mode, in meters
* new_waypoint_distance (float): Maximum distance for considering that the drone has reached the current waypoint, in meters
* dest_reached_distance (float): Maximum distance for considering that the drone has reached the destination and can start the landing, in meters

# Pending modifications to be done

* If the subscriber receives a request of a new operation, it has to deny it if the drone is not in the START state --> It can't set the new_operation flag to True







