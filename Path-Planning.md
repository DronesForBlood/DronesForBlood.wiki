Papers:

Path planning with UAVs based on risks
http://www.seas.ucla.edu/coopcontrol/papers/02cn04.pdf

Path planning with UAVS based on stability of connection
https://hal-univ-paris13.archives-ouvertes.fr/hal-01415634/file/WD2016_HAL.pdf


Asynchronous Bellman-Ford
https://www.slideserve.com/luke-boyer/distributed-asynchronous-bellman-ford-algorithm 

# Conditions for Calculating a new path:

* If drone is landed:
   
    * Drone is armed, a new destination is requested, battery is ok, communication is ok.

* If drone is flying:

     * If waypoint changes

     * UTM changes the conditions

     * If there is low battery, or connection was lost for a long time.