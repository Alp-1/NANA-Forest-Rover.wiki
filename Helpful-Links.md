
## Project resources
The Github [repository](https://github.com/Alp-1/NANA-A-Low-Cost-Approach-For-Autonomous-Forest-Navigation-Using-Mobile-Robotics-) contains latest code for the project with related software issue/discussions


## ArduPilot
[ArduPilot](https://ardupilot.org/) is the open source autopilot software used for this project. The [ArduPilot forum](https://discuss.ardupilot.org/) is a great resource for any questions you may have.

To get started, download the firmware from [here](https://firmware.ardupilot.org/). The firmware is available for a range of different vehicles, including the ArduRover used in this project. 

The [Mission Planner](https://ardupilot.org/planner/) is a useful tool for configuring the autopilot and viewing telemetry data on a PC.

In the autonomous navigation mode (GUIDED), the ArduRover uses MAVLink commands to navigate to a waypoint. The full list of MAVLink commands can be found [here](https://ardupilot.org/dev/docs/mavlink-rover-commands.html).

The full list of parameters for the ArduRover can be found [here](https://ardupilot.org/rover/docs/parameters.html).

## MavProxy
[MavProxy](https://ardupilot.org/mavproxy/) is a MAVLink proxy and command line ground station. It can be used to send MAVLink commands directly to the flight controller on the Raspberry Pi or host PC.

## Pymavlink
[Pymavlink](https://github.com/ArduPilot/pymavlink) is a python library for handling MAVLink messages. It is used to send and receive MAVLink messages between the Raspberry Pi and the flight controller. The [MAVLink message definitions](https://mavlink.io/en/messages/common.html) can be found on the MAVLink website. The message definitions implemented can be found in the [dialects file](https://github.com/owenson/ardupilot-sdk-python/blob/master/pymavlink/dialects/v10/ardupilotmega.py)

## QGroundControl
[QGroundControl](http://qgroundcontrol.com) is another ground control station for ArduPilot. It is more user friendly than other ground control stations on Android and iOS devices. 

## GPS
The [integration manual](https://content.u-blox.com/sites/default/files/ZED-F9P_IntegrationManual_UBX-18010802.pdf) for the ZED-F9P provides useful information on how to configure the GPS module. The [u-center](https://www.u-blox.com/en/product/u-center) software can be used to configure the GPS module. There is also an [Android app](https://play.google.com/store/apps/details?id=com.droid.acenter&hl=en_GB&gl=US) that is equivalent to u-center, capable of acting as an NTRIP client and injecting RTK corrections to the GPS module through the phone's ports.

The [taming of the u-blox ZED-F9P](https://deepsouthrobotics.com/2019/06/03/the-taming-of-the-u-blox-zed-f9p/) is a good account of the ZED-F9P setup. There are some [accuracy results](https://www.mdpi.com/1424-8220/23/13/6074#:~:text=Results%20showed%20that%20the%20u,s%20in%20PPP%2DRTK%20mode) for the ZED-F9P that can be useful.