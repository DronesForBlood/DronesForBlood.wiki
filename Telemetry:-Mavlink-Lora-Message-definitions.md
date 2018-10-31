## Mavlink_lora_attitude (\#30)
| Field Name | Type | Units | Description |
|--|--|--|--|
| header | Header | -- | -- |
| time_usec | uint64 | -- | -- |
| roll |float64|rad|Roll angle (-pi..+pi)|
| pitch |float64|rad|Pitch angle (-pi..+pi)|
| yaw |float64|rad|Yaw angle (-pi..+pi)|

## Mavlink_lora_pos (\#33)
| Field Name | Type | Units | Description |
|--|--|--|--|
| header | Header | -- | -- |
| time_usec | uint64 | -- | -- |
| lat | float64 | degE7 | Latitude, expressed |
| lon | float64 | degE7 | Longitude, expressed |
| alt | float64 | m | Altitude (AMSL). Note that virtually all GPS modules provide both WGS84 and AMSL.|
| relative_alt | float64 | mm | Altitude above ground |
| heading | float64 | cdeg | Vehicle heading (yaw angle), 0.0..359.99 degrees. If unknown, set to: UINT16_MAX |

## Mavlink_lora_status (\#1)
| Field Name | Type | Units | Description |
|--|--|--|--|
| header | Header | -- | -- |
| last_heard | time | -- | -- |
| last_heard_sys_status | time | -- | -- |
| batt_volt | uint16 | volt | Current battery voltage |
| msg_sent_gcs | uint32 | -- | Messages sent from GCS |
| msg_received_gcs | uint32 | -- | Messages received from drone |
| msg_dropped_gcs | uint32 | -- | Messages dropped from GCS |
| msg_dropped_uas | uint32 | -- | Messages dropped from UAS |

## Mavlink_lora_statustext (\#253)
| Field Name | Type | Units | Description |
|--|--|--|--|
| severity | uint8 | -- | Severity of status. Relies on the definitions within RFC-5424.|
| text | string | -- | Status text message, without null termination character |

## Mavlink_lora_heartbeat (\#0)
| Field Name | Type | Units | Description |
|--|--|--|--|
| type | uint8 | -- | --|
| autopilot | uint8 | -- | -- |
| base_mode | uint8 | -- | -- |
| custom_mode | uint32 | -- | -- |
| system_status | uint8 | -- | -- |
| system_id | uint8 | -- | -- |

## Mavlink_lora_mission_item_int (\#73)
| Field Name | Type | Units | Description |
|--|--|--|--|
| param1 | float | -- | --|
| param2 | float | -- | --|
| param3 | float | -- | --|
| param4 | float | -- | --|
| x | int32 | -- | -- |
| y | int32 | -- | -- |
| z | float | -- | -- |
| seq | uint16 | -- | -- |
| command | uint16 | -- | -- |
| target_system | uin8 | -- | -- |
| target_component | uint8 | -- | -- |
| frame | uint8 | -- | -- |
| current | uint8 | -- | -- |
| autocontinue | uint8 | -- | -- |

## Mavlink_lora_mission_list (\#)
| Field Name | Type | Units | Description |
|--|--|--|--|
| header | Header | -- | --|
| time_usec | uint64 | -- | --|
| waypoints | vector/list of mavlink_lora_mission_item_int | -- | --|

## Mavlink_lora_command_ack (\#77)
| Field Name | Type | Units | Description |
|--|--|--|--|
| command | uint16 | -- | --|
| result | uint8 | -- | --|
| result_text | string | -- | --|

## Mavlink_lora_command_land (\#21)
| Field Name | Type | Units | Description |
|--|--|--|--|
| abort_alt | float | -- | --|
| precision_land_mode | float | -- | --|
| yaw_angle | float | -- | --|
| lat | float | -- | --|
| lon | float | -- | --|
| altitude | float | -- | --|

## Mavlink_lora_command_set_mode (\#176)
| Field Name | Type | Units | Description |
|--|--|--|--|
| mode | float | -- | --|
| custom_mode | float | -- | --|
| custom_sub_mode | float | -- | --|

## Mavlink_lora_command_start_mission (\#300)
| Field Name | Type | Units | Description |
|--|--|--|--|
| first_item | float | -- | --|
| last_item | float | -- | --|

## Mavlink_lora_command_takeoff (\#22)
| Field Name | Type | Units | Description |
|--|--|--|--|
| pitch | float | -- | --|
| yaw_angle | float | -- | --|
| latitude | float | -- | --|
| altitude | float | -- | --|

## Mavlink_lora_set_position_target_local_ned (\#84)
| Field Name | Type | Units | Description |
|--|--|--|--|
| time_boot_ms | uint32 | -- | --|
| target_system | uint8 | -- | --|
| target_component | uint8 | -- | --|
| coordinate_frame | uint8 | -- | --|
| type_mask | uint16 | -- | --|
| x | float | -- | --|
| y | float | -- | --|
| z | float | -- | --|
| vx | float | -- | --|
| vy | float | -- | -- |
| vz | float | -- | -- |
| afx | float | -- | -- |
| afy | float | -- | -- |
| afz | float | -- | -- |
| yaw | float | -- | -- |
| yaw_rate | float | -- | -- |

## Mavlink_lora_enable_offboard (\#92)
| Field Name | Type | Units | Description |
|--|--|--|--|
| enable | bool | -- | --|
| target | mavlink_lora_set_position_target_local_ned | -- | --|

## Mavlink_lora_msg  
Raw mavlink messages(bytes) sent over telemetry  

| Field Name | Type | Units | Description |
|--|--|--|--|
| header | Header | -- | --|
| payload_len | uint8 | -- | --|
| seq | uint8 | -- | --|
| sys_id | uint8 | -- | --|
| comp_id | uint8 | -- | --|
| msg_id | uint32 | -- | --|
| payload | uint8[] | -- | --|
| checksum | uint16 | -- | --|

