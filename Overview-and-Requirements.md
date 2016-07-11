### Brief description
AutoCam is an autonomous multi-copter drone platform for recording video of moving subjects in outdoor environments.

### Use case

Brandon is an extreme sports enthusiast. He wants to get quality action video of himself riding laps around a motocross track. He wants a 3rd person perspective using a dynamic camera pose, which is important for conveying the intensity of the sport to the viewer. Brandon's casual riding style doesn't warrant complicated production arrangements (e.g. requesting permission to install camera rigging on the property, or hiring film crews to follow him around). Using the AutoCam platform, Brandon is able to independently setup a filming session that captures both himself and his surroundings from a dynamic perspective.

### Requirements

* The platform must function in an outdoor environment, capable of operating in an area of at least 100m², with a separation distance from the subject of 1-10m. 

* The camera must be able to capture both the subject and the surface underneath the subject. Disregarding extreme field-of-view lens tricks, this requires the camera to be positioned somewhat higher off the surface than the subject. Since the surface elevation changes, the platform must be capable of vertical motion or maintain a minimum altitude.

* The platform must be able to track the subject's motion for two purposes:
    1. so that the subject can be kept within the camera's view, and
    1. so that the platform can follow the subject to maintain the desired separation distance.

* The platform must be self-stabilizing, requiring no human interaction to maintain safe flight.

* The platform must respond to external emergency commands (i.e. stop motors).

### Stretch goals

* Camera mounted on gimbal for more stable video and accurate tracking.

* Obstacle avoidance, either dynamic or static. Mapping information could potentially be manually specified before the flight, or developed in realtime with a SLAM algorithm.

* Subject path modelling and prediction, which could improve tracking ability, give variety to camera angles, and reduce flight cost. For example, if the subject is on a winding, closed loop course, the platform can avoid back and forth flights through 180° turns. Instead, it can stop short of the turn and wait for the subject to return before resuming a chase pattern.

* High-level flight pattern controls, which can be sent live, such as:
    1. Closeup
    1. Overhead
    1. Chase
    1. Lead
    1. Orbit
    1. Stationary

### Notable drawbacks
1. FAA regulations
1. Rotor noise

### Related
1. [Spidercam](http://www.spidercam.org) (cable camera)
1. [AR Drone](http://ardrone2.parrot.com/) (drone with "Director Mode" high-level flight controls)
1. [DJI Phantom](http://www.dji.com/product/phantom-2-vision-plus) (drone with GPS and camera gimbal)
1. [ArduPilot](http://ardupilot.com/) (open source piloting hardware and software)
1. [AirDog](https://www.airdog.com/) (Action sports camera drone with sport-specific follow modes)