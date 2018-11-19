##  8/10 - MavLink + SF10/A 
Attempts: 9

Results
1. MavLink protocol tested, arming, mission upload verified. 
2. SF10/A Reasonable readings. No further testing done. 
3. Drone hovers above takeoff, never starting to fly mission route. 
   - Fixed by adding auto_continue parameter to waypoint.
4. Behaviour when new mission is uploaded
   - When mission is cleared, drone will loiter. 
   - When new mission is uploaded without clearing old, drone will start new mission without stop. 

Crashes 
1. Crashed due to killswitch going from low to high, while a mission was armed/started. 

## 25/10 - SF10/A + IRLock
Attempts: 1

Results
1. 

Crashes
1. Crashed because of position drift due to poor signal in hangar.  


## 19/11 - GCS Master with simulated pathplanner
Attempts: 8
Weather: few clouds, wind ~7.4m/s, gusts to ~8.6m/s

Results
1. Lost telemetry in flight. Lost altitude when flying to first waypoint. Took manual control and flew back. 

2. Changed heartbeat timeout in GCS master to 5 seconds. 
Lost telemetry in flight. Failsafe landed it at the current position. Manual took off and flew it back.   

3. Lowered speed for flight, takeoff and landing. To avoid flying faster than it can keep the altitude. Changed placement of antenna for GCS. Put it 30cm higher on top of a box for better signal. Lost telemetry briefly, but regained and completed mission. 
GCS didn't disarm drone on landing and drone took off immediately after touchdown. Manual took control and landed. 

4. Changed flight and takeoff altitude to 50m. Lost telemetry when drone at the furthest point away from GCS. Had to manually take control and fly back. 

5. Route plan made shorter, to help test system without loosing telemetry. Changed battery, redid compass calibration. Successful flight, no telemetry loss. 

6. Increased flight height to 70m. GCS crashed due to no position from drone. Took manually control and landed.

7. Lost telemetry after two waypoints. Pickhawk didn't ack mission, or mission ack packet was dropped. Defaulted to land. Manually took control and flew back. 

8. Manual flight to get data for calibrating hover-parameter to not drop height when flying faster.  

