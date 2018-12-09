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


## 28/11 - GCS Master with pathplanner and partial endurance test
Attempts: 6
Weather: few clouds, wind ~7m/s, gusts to ~13m/s

Using the system:

Flight 1:
The drone took off and flew the mission as planned. During the flight, the communication was lost but got reestablished within seconds. The drone landed as planned using the GPS. When the drone was on the ground, the connection was lost and could not be reestablished.

Flight 2:
The drone took off and flew a short mission of 50 meters. Everything went as planned. When landing, the drone could not find the landing pad and therefore landed using the GPS about 1 meter from the target.


Using a flight mission:

Flight 3:
The drone took off and flew the planned mission without any errors. When landing, the drone could not find the landing pad and therefore landed using the GPS about 1 meter from the target.

Flight 4:
The drone took off and flew the planned mission without any errors. When landing, the drone clearly found the landing pad and attempted to land on it. Due to heavy winds it was unable to land precisely, but was still within 30 centimeters of the target. Due to a mix of heavy winds and only placing two legs on the landing pad, the drone tipped shortly after touching the ground. The drone did not take any damage due to this.

Flight 5:
The drone took off but stopped at waypoint 2. It stayed at this waypoint and flew back to it even after being moved manually. It is not known why. The flight was aborted and the drone was landed manually. After this flight the drone refused to take off again for unkown reasons. This was temporarily fixed after connecting the USB to the drone, but the error returned soon after. 

Flight 6:
Same results as flight 5.

Endurance test with flight missions. The voltage was recorded before/after each flight:

Measured: 16.8, px4: 16,62

Measured: 16.3, px4: 16,1

Measured: 15.8, px4: 15.72

Measured: 15.3, px4: 15.15   //Mission failed and it ended up loitering for some time before we flew it back. Took about 2-3 times the other flyings

Measured: 15.1, px4: 14.97   //mission failed. same as before. flew it back manually. Counts as one flying

## 3/11 Complete system test
Attemps: 1
Flight 1: Drone completed takeoff to 50m, GCS_Master threw an exception. All motors were cut. Crash. 

## 7/12 Complete system test
Attempts: 2
Flight 1: Drone took off to 20m. Flew to destination and landed as expected. Lost telemetry on landing so flight was aborted and drone was kill-switched and moved by hand to find a location with telemtry. The drone was not disarmed, which none noticed, and was what caused the incident in flight 2.

Flight 2: Unknowingly drone was still armed and in mission mode, but with kill-switch on. Drone was placed on takeoff point and made ready for takeoff. None confirmed disarm status before call for kill-switch to be taken off. Drone immediately flew off, nearly hitting a crew. As soon as the drone flew off unexpected the kill-switch was reengaged and drone fell to the ground and crashed. 1 propeller was bent, and the top-plate was broken.  

SOP was updated to ensure never to disengage kill-switch before a test-flight unless the drone is disarmed. Code was updated so it always clear current missions, before it can arm the drone, to ensure it doesn't tries to fly old missions. 

## 9/12 Complete system test
Attempts: 2  
Flight 1: Drone took off as expected, completed the mission and landed as expected. Lost telemetry as landed and couldn't regain it. Drone was manually collected. 
  
Flight 2: Drone took off and flew to destination as expected. When starting to land at destination drone aborted and started to fly back towards home position. Pilot took manual control, but drone seemed unstable. Looked like the GCS master was fighting to get control back over drone and put it in mission mode. GCS master was shutdown, and pilot flew drone safely back and landed in stabilized mode. 