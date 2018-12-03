# Introduction 

In order to enable the drone to land,  on a specific landing pad, a a way of assisting the landing procedure has to be thought of. The landing could be assisted in a number of ways such as; vision assisted and radio wave navigation. This part of the wiki will walk the reader through the train of thought, of which method should be used. 

## Criteria assisted landing 

* The UAS should be able, to land within 10 cm of its target.

* The system should not be affected by the weather, ie rain, fog and sunshine.
 
* The landing system should be able to be interfaced with the Pixhawk flight controller, quite easily.  


## Radio wave based navigation 

Firstly ultra wide band navigation was looked into, because it is a navigation system which can yield a high precision (<10 cm). UWB radio propagation is base on time or position modulation, which means that UWB does not interfere with other systems using the same band (https://en.wikipedia.org/wiki/Ultra-wideband). 

## Vision based system

### Raspberry + MarkerLocator 

Using Henrik Midtiby's MarkerLocator with a Raspberry Pi 3+ and a Raspberry camera and a 80cm wide target we would be able to precisely locate the marker and its orientation from pretty high. According to Henrik's tests and my calculations we would be able to see it from : 
- 205m using a raw 8Mpxl of the camera 
- 67m using the 1080p/30fps video feed from the camera 
- 45m using the 720p/60fps video feed from the camera 
- 22.5m in 360p 
- 11.25m in 180p

These could be adjusted depending on the altitude and the processing speed (high definition at high altitude and low def at low altitude).

Using LEDs would make it still reliable by night. Fog and rain could be problematic though. Maybe using different materials could make it more reliable in the rain, but no solutions could counter the fog.

One of the main issues would be that nothing big could be sitting on the marker. The best advantage would be that the detection of position and orientation would be more precise than the IR lock and from a greater distance. We still don't know if the PixHawk and the drone platform are themselves precise enough to use this gain in precision.

# IRLock
## Setup
The IRlock and target estimator has to be enabled upon startup, which is done by adding a folder /etc which contains extras.txt, these files can just be added anywhere on the SD-card 

## Before starting a mission 
check if Irlock is running using following the commands in QGC,  `Irlock info`
 and `Sf1xx test`


## How IRlock works 

Upon startup a driver is launched which reads the value which the IRlock camera is publishing, which are x and y coordinates of the beacon which the drone is trying to land on. These coordinates are read by px4 module called > landing_target_estimator 



NTS: Line 675 in the `navigator` module, is where  precision landing is initiated. (https://github.com/PX4/Firmware/blob/master/src/modules/navigator/navigator_main.cpp) 

NTS:` Landing_target_estimator` is module responsible for landing the drone on the target, using a Kalman filter to remove noise from the camera 

https://github.com/PX4/Firmware/tree/master/src/modules/landing_target_estimator