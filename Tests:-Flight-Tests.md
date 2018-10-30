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

