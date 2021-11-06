STATUS: 11/2/21 - Unclear if Ardupilot/Ardusub actually supports a glider/single thruster configuration. I posted on the Blue Robotics forum 11/1/21.

----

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
The heart of the project is the autonomous GNC that utilizes sensor and actuators to perform the predefined waypoint mission. This in a fairly intensive and involved sub-system and Phase 1 will utilize existing platforms to achieve its goals to minimize the effort needed to fulfil the high level vehicle assembly and mission goals. Future project phases may incorporate custom forks or completely custom GNC control code either for long duration support (i.e to support very low power consumption) or for learning.

Existing GNC Computing Platforms:

* [Ardupilot](https://ardupilot.org/) (Ardusub)
** Focused on autonomy - Powerhouse use and community
** "Ardusub" works on a specific APM software and specific hardware
* [PX4](https://px4.io/)
** Essentially a BSD version of Ardupilot (not a clone though) - Focused on autonomy
** Apparently used on AUV's
* [LibrePilot](https://www.librepilot.org/site/index.html) (running [CleanFlight](https://github.com/cleanflight/cleanflight)
** Focused on FPV - not autonomous
* There are several others like LibrePilot that are again focused on FPV not autonomous vehicles.


### Ardupilot
**Pro's**
* Well supported as a generic open source project with "Ardusub" being a specific variant focusing on UUV operations.
** Ardusub is maintained by Blue Robotics - Using somewhat older official hardware support as of October 2021
** Ardusub supports basic functions needed (Waypoint following, depth control, some IO control)
* Appears to be relatively easy to develop - large community to support - basic functions already exist.

**Con's**
* Ardusub is a relatively niche use of Ardupilot

### PX4

**Pro's**
* Highly developed and professional supporting many "airframe" configurations including UUV's (submersibles)
** Used on Blue Robotics BlueROV2
** Used on "Sub" "[Hippocampus UUV](http://dronecode.diyrobocars.com/hippocampus-auv-swarm-px4/)"
*** Using a customized version of the PX4 code ([PX4 UUV Fork](https://github.com/EugenSol/HippoC), [PX4 UUV Airframe](https://docs.px4.io/master/en/airframes/airframe_reference.html#underwater-robot-2))
* Supports MAVLink communications

**Con's**
* UUV support is very limited - Appears to be specific BlueROV2 support and a custom fork for Hippocampus UUV
** Not officially supported by Blue Robotics
* Appears to be limited UUV support

## GNC Computing Selection - ArduPilot

The Ardupilot GNC computing was selected as the barrier to entry is the lowest, already supporting the main functions desired (depth control, waypoint following, communications). It appears that the primary power use is the companion computer that is not actually "needed" as it provides the MAVLink communications support and other high level functions such as video transmission or custom computer vision computing.

## Ardupilot - Hardware Support

To take full advantage of ArduSub the project will use the Pixhawk 4.

NOTE 11-1-2021: [2018 - Ardusub doesn't explicitly support forward moving submersibles using control surfaces](https://discuss.bluerobotics.com/t/scale-remote-control-submarine-application/2668/2) 

NOTE 11-1-2021: [2020 - Underwater Glider is not supporterd](https://discuss.bluerobotics.com/t/ardusub-for-glider-control/8180/2)

Required Hardware (Autonomous Use):

* Autopilot Computer (Pixhawk 4)
  * $170, Dimensions: 44x84x12mm, Weight(plastic case): 33.3g, Weight(aluminum case): 49g, [Link](https://shop.holybro.com/pixhawk-4_p1089.html?)
  * Pixhawk 1 is end-of-life and only available in kits if even in stock
  * No direct replacement but Blue Robotics is in design phase of a replacement
  * Alternatives
  * Pixhawks 2.4.8 may be possible: [Link](https://discuss.bluerobotics.com/t/using-a-pixhawk-2-4-8-as-the-autopilot/10788/7)
  * Pixhawk 4 possible using ArduSub branch: [Link](https://discuss.bluerobotics.com/t/leak-detector-bar30-firmware-pixhawk4/10143)
     * Pixhawk 4 confirmed working in BR forum [Link](https://discuss.bluerobotics.com/t/ardusub-is-v4-0-1-support-for-pixhawk/9770/4)
     * "[Pixhawk 4 works](https://discuss.bluerobotics.com/t/leak-detector-bar30-firmware-pixhawk4/10143)"
     * [2018 development ArduSub works with Pixhawk 4 - ArduSub 3.6 will be compatible](https://discuss.bluerobotics.com/t/is-ardusub-compatible-with-pixhawk-4/2985)
     * Ardusub 3.6 Apparently release in 2020: [Link](https://github.com/ArduPilot/ardupilot/milestone/37?closed=1)
     * Pixhawks 4 BR ~kinda Support: [Link](https://discuss.bluerobotics.com/t/ardusub-compatible-with-pixhawk-4/8409)

* Companion Computer (Raspberry Pi 3)
* ESC's (For thruster(s) control)
* Power Sense Module (battey V and I sense required)
* Power Supply (DC/DC converter)
* Tether (for topside computer high bandwidth) - Not needed for Autonomous operation.


Note, using the PixHawk 4 may need some mix-match/custom boards. The Pixhawk 4 has a $50 Power Management Board that combines the Power Supply and Power Sense module functions but I'm not sure if it's compatible with Ardusub? Can I / Should I just make this on a custom board? http://www.holybro.com/product/pixhawk-4-power-module-pm07/

![](https://docs.px4.io/master/assets/img/pixhawk4-connectors.6ec2ef1d.jpg)

### Connectors

Pixhawk 4 uses the JST GH series connectors with option latch. 

## Power Sense Module

The required power sense module is simply a voltage and current monitor as described by Blue Robotics. Reading the Pixhawk 4 documentations there are 3 methods of supported power monitoring (worst to best).

* Basic Battery Settings
  * Voltage based battery estimation (Blue Robotics Power Sense Module)
* Voltage Base With Load Estimation
  * Voltage sense capacity accounting for current loading of the battery
* Voltage based Estimation with Current Integration
  * Integrating power used over time


It appear that Ardupilot (Ardusub) [mission planner configures the power module configuration](https://ardupilot.org/copter/docs/common-power-module-configuration-in-mission-planner.html) based on predefined modules or a "Other" custom setting. Implementing a custom power module would simply need to provide a the correct ADC input voltage range to the Pixhawk 4 and provide configuration scaling to the voltage and current sense. Per the [Pixhawk 4 connector documentation](https://github.com/pixhawk/Pixhawk-Standards/blob/master/DS-009%20Pixhawk%20Connector%20Standard.pdf#dronecode_debug) the signals into the power module input are:

* **Voltage:** 0-3.3V for a range of 0-50A (Assumed typo in document, 0-50V)
  * Clearly they don't have much about low end accuracy with a single voltage rail op-amp
* **Current:** 0-3.3V for a range of 0-60A, 0-3.3V for a range of 0-120A
  * Clearly they don't have much about low end accuracy with a single voltage rail op-amp

## Power Supply

This hardware specifies the battery used and the DC/DC regulator(s). For the Pixhawk 4 (and Blue Origin specified Pixhawk 1) there is only a need for a 5V regulator. I'm baselining making this into a custom PCB with the power sense module so I need to provide +5V at ~Amps at minimium. The Blue Robotics regulator is +5V at 6A. 

This regulator powers:

* Pixhawk 4
* Raspberry Pi
* Servos (expected)

## Electronic Speed Controllers (ESC's)

Blue Robotics states that only the Blue Robotics ESC is known to work with ArduSub but this appears like a standard ESC. The [Blue Robotics ESC open sourced apparently](https://github.com/bluerobotics/BlueESC).

* ESC accepts battery voltage for power input
  * Regulates via TPS70950 LDO +5V logic power for onboard electronics
* Atmega8 MCU for control
  * Accepts PWM for input control based (1100us reverse, 1500us stopped, 1900us forward)
  * Bi-directional control is not common in hobby ESC's
  * I2C
* Potted, heatsunk, supports 25A in air 35A+ cooling into water
* Made to work with the [Blue Robotics T200 Thruster](https://bluerobotics.com/store/thrusters/t100-t200-thrusters/t200-thruster-r2-rp/)
  * 7-20V, 24A-32A (390W-645W) - 12V-16V is recommended efficiency operation
  * 5.25 kg f of force

The schematic shows:

* Atmega8A MCU
  * Programmable via PWM pin using bootloader (usblinker)
* LEDs
* ESC Current Sense (ACS7XX12-WFQFN)
* Temperature Sense
* 5V LDO Regulator
* 3-Phase motor voltage sense
* 3-Phase Push-Pull MOSFET drivers

For the first design I should just buy a thruster and ESC as they work. I would like to both integrate the thruster into a PCBA and possible replace the thruster with a more low-power design.


## Tether Cable (Engineering)

Neutrally buoyant cable per Blue Robotics [Link](https://bluerobotics.com/product-category/cables-connectors/cables/)



