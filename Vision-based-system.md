Using Henrik Midtiby's MarkerLocator with a Raspberry Pi 3+ and a Raspberry camera and a 80cm wide target we would be able to precisely locate the marker and its orientation from pretty high. According to Henrik's tests and my calculations we would be able to see it from : 
205m using a raw 8Mpxl of the camera 
67m using the 1080p/30fps video feed from the camera
45m using the 720p/60fps video feed from the camera
22.5m in 360p
11.25m in 180p


These could be adjusted depending on the altitude and the processing speed (high definition at high altitude and low def at low altitude).

Using LEDs would make it still reliable by night.
Fog and rain could be problematic though. Maybe using different materials could make it more reliable in the rain, but no solutions could counter the fog.

One of the main issues would be that nothing big could be sitting on the marker.
The best advantage would be that the detection of position and orientation would be more precise than the IR lock and from a greater distance. We still don't know if the PixHawk and the drone platform are themselves precise enough to use this gain in precision.