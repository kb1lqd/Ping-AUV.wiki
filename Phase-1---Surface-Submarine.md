Phase 1 of the Ping AUV project is a surface operating AUV that never fully submerges, at minimum a conning tower or equivelent is above the surface to maintain communications.

# Requirements

_NOTE: As of 10-30-2021 this is an in-progress requirements capture._

1. Must be capable of performing 30 minutes of cruise speed operation
2. Must be capable of a minimum 2kt cruise speed operation
3. Must perform navigation between specified surface waypoints of a predefined mission route without external communication
4. Must be capable of providing engineering telemetry remotely
5. Must be capable of remote manual control

# System Overview

This section discusses the Ping Phase 1 system architecture at various levels of fidelity.

## Functional System Architecture

The functional system architecture lays our the high level required functions of the system needed to meet the design requirements. Functions may represent one or more physical sub-systems withing the vehicle.

![Ping AUV - Phase 1 - Functional Architecture](https://github.com/kb1lqd/Ping-AUV/raw/main/Wiki_Support/Phase%201/Architecture/Phase%201%20-%20Top%20Level%20System%20Architecture.png)

**Functional Architecture Blocks**

* **Guidance, Navigation, and Control (GNC) computing:** Provides computation that accepts sensor input (location, attitude, etc...) and provides actuation output based on the desired waypoint mission planned.
** This is required to achieve requirement 3

* **Wireless Communications:** Radio frequency communications suffient to achieve the project requirements
** This is required to achieve requirements 4 and 5

* **Battery Sub-System:** Provides electrical power for all vehicle operations.
** This is required to achieve requirement 1

* **Propulsion:** Submerged thruster that propels the vehicle through the water
** This is required to achieve requirements 2 and 3

* **Surface Control:** Actuator(s) that provide the vehicle the ability to modify its attitude.
** This is required to achieve requirement 3

* **Navigation Sensing:** Provides vehicle location information that enables the guidance and navigation system to know the current vehicle location

* **Control Sensing:** Sensors that enable the vehicle to know its current attitude (e.g. Pitch, Roll, Yaw) allowing vehicle stability, control, and guidance capability.
** This is required to achieve requirement 3

* **Engineering Sensing:** All sensing that is not required but provide for engineering development and fault detection/root cause analysis.
** This is a desirement

* **Environmental Sensing:** Sensing of the local environment (e.g. Air/water temperature).
** This is a desirement

## GNC Computing Selection
The heart of the project is the autonomous GNC that utilizes sensor and actuators to perform the predefined waypoint mission. This in a fairly intensive and involved sub-system and Phase 1 will utilize existing platforms to achieve its goals to minimize the effort needed to fulfil the high level vehicle assembly and mission goals.

Existing GNC Computing Platforms:

* [Ardupilot](https://ardupilot.org/) (Ardusub)
* 