
# States

* **START:** Void state for starting execution. It waits until the user link reports the request of a new operation (Through the bool _new_mission_). It also checks that the communication with the drone and the battery level are ok before evolving to the next state. In this state is also checked that the drone is disarmed, and if not it is commanded to disarm.
* **ARM && CALC_PATH:** Commands to the drone to arm and take off, and it sends as well the command to the path planner to calculate a new path. Once the acknowledges of those 3 commands are received, it evolves to the TAKE OFF state
* **TAKE OFF:** Waits until the drone reaches the specified altitude. Then, it evolves to the FLY state
* **FLY:** Central state of the FSM, which evolves to 4 different states depending on the conditions. If the communication with the drone is lost, it evolves to the RECOVER COMM state. If a new waypoint is reached, or the battery level is low, it evolves to the CALCULATE PATH state. If the path planner indicates that it has calculated a new path, it evolves to the UPLOAD MISSION state. If the drone reaches the destination waypoint, it evolves to the LAND state.
* **RECOVER COMM:** This state is reached when the communication between the drone and the GCS is lost. The GCS will keep trying to recover communication, and when it does, it sends a "hold position" commmand. When the command is acknowledged, the FSM evolves to the CALCULATE PATH state.
* **CALCULATE PATH:** In this state, a flag is sent to the pathplanner. The flag indicates  that it has to generate a new path and send it to the GCS master. When this occurs, the FSM evolves to the UPLOAD MISSION state.
* **UPLOAD MISSION:** The shortened version of the current mission is uploaded to the drone. It is up to the user how many elements will be contained in the mission, although by default is 4. When the mission upload is acknowledged, the FSM evolves to the START MISSION state
* **START MISSION:** Sends the start mission command to the drone, and waits until it is acknowledged. When this happens, the FSM evolves to the FLY state
* **LAND:** Commands the drone to land. When the relative altitude is below a specific threshold e.g. 0.01[m], the FSM evolves to the START state. 


![States diagram](https://github.com/DronesForBlood/DronesForBlood/blob/develop/resources/states_diagram.png)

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

## Interface with UserLink

| Publisher or Subscriber | Topic | Msg Format | Rate of publishing |
|--|--|--|--|
| Subscriber | gcs_master/destination_ack   | std_msgs.msg.Bool  | -- |
| Subscriber | dronelink/start   | std_msgs.msg.Int16MultiArray   | -- |
| Subscriber | dronelink/destination   | mavlink_lora.msg.mavlink_lora_pos  | -- |


## Interface with UTM

| Publisher or Subscriber | Topic | Msg Format | Rate of publishing |
|--|--|--|--|
| Publisher | utm/fetch_tracking_data | utm.msg.utm_tracking_data | 1 Hz |
| Publisher | utm/number_of_zones | std_msgs.msg.Int64 | 1 Hz |
| Publisher | utm/fetch_no_flight_areas | utm.msg.utm_no_flight_area | -- |
| Publisher | utm/fetch_no_flight_circles | utm.msg.utm_no_flight_circle | -- |
| Publisher | utm/utm_is_up | std_msgs.msg.Bool | -- |
| Publisher | utm/fetch_rally_points | utm.msg.utm_rally_point_list | -- |
| Subscriber | utm/add_tracking_data | utm.msg.utm_tracking_data | -- |
| Subscriber | utm/request_no_flight_zones | std_msgs.msg.Bool | -- |
| Subscriber | utm/request_utm_is_up | std_msgs.msg.Bool | -- |
| Subscriber | utm/request_rally_points | std_msgs.msg.Bool | -- |


## Interface with pathplanner

| Publisher or Subscriber | Topic | Msg Format | Rate of publishing |
|--|--|--|--|
| Publisher| pathplanner/mission_list | mavlink_lora.msg.mavlink_lora_mission_list | -- |
| Publisher| utm/request_no_flight_zones | std_msgs.msg.Bool | -- |
| Publisher| pathplanner/is_ready | std_msgs.msg.Bool | -- |
| Publisher| pathplanner/emergency | std_msgs.msg.Bool | -- |
| Publisher| pathplanner/blocked_goal | pathplanner.msg.blocked_goal | -- |
| Publisher| utm/request_rally_points | std_msgs.msg.Bool | -- |
| Subscriber| mavlink_pos | mavlink_lora.msg.mavlink_lora_mission_list | -- |
| Subscriber| gcs_master/calculate_path | std_msgs.msg.Bool | -- |
| Subscriber| utm/number_of_zones | std_msgs.msg.Int64 | -- |
| Subscriber| utm/fetch_no_flight_circles | utm.msg.utm_no_flight_circle | -- |
| Subscriber| utm/fetch_no_flight_areas | utm.msg.utm_no_flight_area | -- |
| Subscriber| utm/fetch_tracking_data | utm.msg.utm_tracking_data | -- |
| Subscriber| utm/fetch_rally_points | utm.msg.utm_rally_point_list | -- |
| Subscriber| pathplanner/get_is_ready | mavlink_lora.msg.mavlink_lora_pos | -- |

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







