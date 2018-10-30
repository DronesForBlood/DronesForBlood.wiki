# General status messages from Telemetry
| Publisher or Subscriber | Topic | Msg Format | Rate of publishing |
|--|--|--|--|
| Publisher | mavlink_pos | mavlink_lora_pos | As received, 10hz |
| Publisher | mavlink_attitude | mavlink_lora_attitude | As received |
| Publisher | mavlink_status   | mavlink_lora_status   | 1 hz |
| Publisher | mavlink_statustext | mavlink_lora_statustext | As received |
| Publisher | mavlink_attitude | mavlink_lora_attitude | As received |
| Publisher | mavlink_attitude | mavlink_lora_attitude | As received |
| Publisher | mavlink_attitude | mavlink_lora_attitude | As received |


# Interface messages from Telemetry
| Publisher or Subscriber | Topic | Msg Format | Rate of publishing |
|--|--|--|--|
| Publisher | mavlink_interface/mission/ack | std_msgs::String | As received |
| Publisher | mavlink_interface/mission/current | std_msgs::Uint16 | As received |
| Publisher | mavlink_interface/command/ack   | mavlink_lora_command_ack   | As received |
| Subscriber| mavlink_interface/mission/mavlink_upload_mission | mavlink_lora_mission_list | -- |
| Subscriber| mavlink_interface/mission/mavlink_clear_all | std_msgs::Empty | -- |
| Subscriber| mavlink_interface/command/arm_disarm | std_msgs::Bool | -- |
| Subscriber| mavlink_interface/command/start_mission | mavlink_lora_command_start_mission | -- |
| Subscriber| mavlink_interface/command/set_mode | mavlink_lora_set_mode | -- |
| Subscriber| mavlink_interface/command/enable_offboard | std_msgs::Bool | -- |
| Subscriber| mavlink_interface/command/set_target_position_local_ned | mavlink_lora_set_position_target_local_ned | -- |
| Subscriber| mavlink_interface/command/takeoff | mavlink_lora_command_takeoff | -- |
| Subscriber| mavlink_interface/command/land | mavlink_lora_command_land | -- |

# Heartbeat - Required for keeping data-link out of failsafe
| Publisher or Subscriber | Topic | Msg Format | Rate of publishing | Description |
|--|--|--|--|--|
| Publisher | mavlink_heartbeat | mavlink_lora_heartbeat | 1hz | Publish all heartbeats received from drone to GCS system |
| Subscriber | mavlink_heartbeat | mavlink_lora_heartbeat | 1hz | Takes heartbeats from GCS master and transmit to drone, to ensure drone knows when datalink is valid |