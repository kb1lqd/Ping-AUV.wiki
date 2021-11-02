Per the discovery that ArduSub may not support a single thruster style submersible or a glider configuration it should be investigated how a custom controller would be implemented. This may also be needed in the long run to support very lower power UUV glider operations in a fairly low-dynamic environment where slow loops and lots of sleep time is beneficial in a controller.

Lets baseline a powered thruster submersible first.

# Basics

A submersible would need autonomous control first, control is maintaining a desired attitude of the vehicle using one or more PID loops. 

Control Degrees Needed for straight and level or basic manuvers.
* Depth control
* Attitude Control 
  * Roll - Maintain upright
  * Yaw - Turn Left/Right
  * Pitch - Maybe not needed if just passively level via buoyancy engine?
* Velocity
  * Maybe not

These PID loops would sense the vehicle attitude and control to maintain a desired command (level, turning, etc...)

Guidance control is a high level loop planning out needed attitude to achieve a future desired position/location

Navigation is a high level loop planning out waypoints to reach a mission destination or track.

Vehicle control is used by Guidance control to achieve vehicle movement/attitude which is used by the navigation control to reach specific waypoints.

# References