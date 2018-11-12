Pictures of white board here : https://drive.google.com/drive/folders/1zGKyttQ36yTrK6qq5X8TIKGj73xzrifO?usp=sharing

# Intermodule Communication
**GCS > Pathplanning**
* Armed State -> Request new path.
* Flying State -> Reached waypoint, request new. 
* Battery Low State -> Request new path / landing site.

**Pathplanning > GCS** 
* New obstacle -> Publish new path. 

**GCS > MavLink**
* 1
* 2

**MavLink > GCS**
* 1
* 2

**GCS -> UI**
* None

**UI -> GCS**
* New route submitted - "/pathplanner/path", MultiFloatArray, [startLat, startLng, endLat, endLng]