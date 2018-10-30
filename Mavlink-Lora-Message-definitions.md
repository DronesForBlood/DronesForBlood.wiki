# Mavlink_lora_attitude (\#30)
| Field Name | Type | Units | Description |
|--|--|--|--|
| header | Header | -- | -- |
| time_usec | uint64 | -- | -- |
| roll |float64|rad|Roll angle (-pi..+pi)|
| pitch |float64|rad|Pitch angle (-pi..+pi)|
| yaw |float64|rad|Yaw angle (-pi..+pi)|

# Mavlink_lora_pos (\#33)
| Field Name | Type | Units | Description |
|--|--|--|--|
| header | Header | -- | -- |
| time_usec | uint64 | -- | -- |
| lat | float64 | degE7 | Latitude, expressed |
| lon | float64 | degE7 | Longitude, expressed |
| alt | float64 | m | Altitude (AMSL). Note that virtually all GPS modules provide both WGS84 and AMSL.|
| relative_alt | float64 | mm | Altitude above ground |
| heading | float64 | cdeg | Vehicle heading (yaw angle), 0.0..359.99 degrees. If unknown, set to: UINT16_MAX |
