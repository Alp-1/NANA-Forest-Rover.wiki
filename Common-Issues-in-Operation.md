<html>
<body>
<!--StartFragment--><p dir="auto" data-sourcepos="1:1-1:94">This page contains some common issues and tips that may be useful when working with the rover.</p>
<ul class="section-nav">
<li><a href="#jerking-motion-of-the-rover">Jerking motion of the rover</a></li>
<li><a href="#mavlink-connection-not-found-by-rpi">Mavlink connection not found by Rpi</a></li>
<li><a href="#weighting-of-ekf-sources-in-ardurover">Weighting of EKF sources in ArduRover</a></li>
<li><a href="#setting-ekf-sources">Setting EKF sources</a></li>
<li><a href="#compass-issue">Compass issue</a></li>
<li><a href="#bypass-encoder-low-level">Bypass Encoder (Low-level)</a></li>
</ul>
<h1 dir="auto" data-sourcepos="5:1-5:29">
<a id="user-content-jerking-motion-of-the-rover" class="anchor" aria-hidden="true" href="#jerking-motion-of-the-rover"></a>Jerking motion of the rover</h1>
<p dir="auto" data-sourcepos="7:1-7:595">Sometimes the rover may exhibit jerking motion when it is stationary. This might caused by the noise present in the RC signal carried from RC receiver to Pi Picos. The noise can be filtered out by using an average filter. The filter is implemented in <a href="https://git.soton.ac.uk/gdp-16/gdp_software/-/blob/main/low_level_control/central_hub/central_hub.py?ref_type=heads" data-sourcepos="7:252-7:384">central_hub.py</a> with the window size (RC_FILTER_WINDOW_SIZE) currently set to 3. To achieve better filtering, the window size can be increased. However, increasing the window size will increase the delay in the control signal.</p>
<h1 dir="auto" data-sourcepos="9:1-9:37">
<a id="user-content-mavlink-connection-not-found-by-rpi" class="anchor" aria-hidden="true" href="#mavlink-connection-not-found-by-rpi"></a>Mavlink connection not found by Rpi</h1>
<p dir="auto" data-sourcepos="11:1-11:251">If the return value of the function initialise_mavlink() is (system 0 component 0) and the error message of "Message HEARTBEAT not found" is displayed, it means that the Rpi is not able to connect to the flight controller. Some possible solutions are:</p>
<ol dir="auto" data-sourcepos="13:1-16:0">
<li data-sourcepos="13:1-13:92">Try to establish the connection again by calling the function initialise_mavlink() again.</li>
<li data-sourcepos="14:1-14:212">Try to connect to the flight controller using mavproxy (e.g. <code data-sourcepos="14:66-14:115">mavproxy.py --master=/dev/ttyAMA0 --baudrate 57600</code>) and check if the connection is established. Reboot the flight controller and rerun the script.</li>
<li data-sourcepos="15:1-16:0">Power cycle the entire rover.</li>
</ol>
<p dir="auto" data-sourcepos="17:1-17:91">A working connection should display "Heartbeat from MAVLink system (system 1 component 0)".</p>
<h1 dir="auto" data-sourcepos="19:1-19:39">
<a id="user-content-weighting-of-ekf-sources-in-ardurover" class="anchor" aria-hidden="true" href="#weighting-of-ekf-sources-in-ardurover"></a>Weighting of EKF sources in ArduRover</h1>
<p dir="auto" data-sourcepos="21:1-21:367">The weigth of the sources in the EKF can be adjusted by the respective noise parameters such as EK3_MAG_M_NSE, EK3_WENC_VERR etc. The noise are related to the resolution of the sensors but there are other factors that can affect the RMS noise of each sensor. The following table contains the datasheets of the sensors used in the rover and the noise values estimated.</p>
<p dir="auto" data-sourcepos="23:1-23:145">Detailed information on the noise parameters can be found in <a rel="nofollow noreferrer noopener" href="https://ardupilot.org/dev/docs/extended-kalman-filter.html" data-sourcepos="23:62-23:144" target="_blank">the EKF documentation</a>.</p>

Sensor | Noise (minimum) | Datasheet | Notes
-- | -- | -- | --
Magnetometer RM3100 | 15nT = 0.00015 gauss | https://www.tri-m.com/products/pni/RM3100-User-Manual.pdf | Cycle counts of Magnetometer is assumed to be the default value of 200.Ardupilot param EK3_MAG_M_NSE only allows minimum of 0.01 gaussEK3_YAW_M_NSE takes the noise in yaw angle measurement in radians
Optical flow PMW3901 | N/A | https://wiki.bitcraze.io/\_media/projects:crazyflie2:expansionboards:pot0189-pmw3901mb-txqt-ds-r1.00-200317_20170331160807_public.pdf | EK3_FLOW_M_NSE has a min value of 0.05 rad/sThe issue is to convert the information below into noise:Speed = 7.4 rad/sResolution = 16-bit
IMUMPU6000ICM42605 | ICM:Gyro: 0.001 rad/sAcc: 0.005 m/s^2MPU:Gyro: 0.001 rad/sAcc: 0.005 m/s^2 | https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdfhttps://invensense.tdk.com/wp-content/uploads/2022/09/DS-000292-ICM-42605-v1.7.pdf | Unsure of the IMU configuration used by the h743 flight controller, assuming the largest range (lower sensitivity, higher noise) and the noise is assumed to be equivalent to 1 LSB
Wheel encoders | No spec found |   | EK3_WENC_VERR is set to 0.1 m/s


<h1 dir="auto" data-sourcepos="32:1-32:21">
<a id="user-content-setting-ekf-sources" class="anchor" aria-hidden="true" href="#setting-ekf-sources"></a>Setting EKF sources</h1>
<p dir="auto" data-sourcepos="34:1-34:228">The EKF sources can be set in the ArduRover parameters as listed in <a rel="nofollow noreferrer noopener" href="https://ardupilot.org/rover/docs/common-ekf-sources.html" data-sourcepos="34:69-34:132" target="_blank">here</a>. Care should be taken when fusing the velocity sources as shown below: <a data-canonical-src="image-1.png" rel="noopener noreferrer" href="/gdp-16/gdp_software/-/wikis/image-1.png" class="no-attachment-icon" target="_blank"><img data-canonical-src="image-1.png" class="js-lazy-loaded" decoding="async" alt="alt text" data-sourcepos="34:205-34:228" loading="lazy" src="/gdp-16/gdp_software/-/wikis/image-1.png" data-testid="js-lazy-loaded-content"></a></p>
<h1 dir="auto" data-sourcepos="36:1-36:15">
<a id="user-content-compass-issue" class="anchor" aria-hidden="true" href="#compass-issue"></a>Compass issue</h1>
<p dir="auto" data-sourcepos="38:1-38:402">The compass may not be calibrated properly if there is a magfield error on ground station which will prevent arming of the rover. The compass can be calibrated by rotating the rover in different axis as per the instructions in the <a rel="nofollow noreferrer noopener" href="https://ardupilot.org/rover/docs/common-compass-calibration-in-mission-planner.html" data-sourcepos="38:232-38:341" target="_blank">ArduPilot documentation</a>. It can be done using the Mission Planner or QGroundControl.</p>
<p dir="auto" data-sourcepos="40:1-40:414">Another faster way of calibrating the compass can be achieved using the Quick Calibration feature in QGroundControl (not available in IOS). The rover should be oriented towards North (<a rel="nofollow noreferrer noopener" href="https://ardupilot.org/rover/docs/common-compass-calibration-in-mission-planner.html#large-vehicle-magcal" data-sourcepos="40:185-40:304" target="_blank">More details</a>). However, this method requires known GPS location and seems to be less accurate than the manual calibration.</p>
<p dir="auto" data-sourcepos="42:1-42:341">Another factor that might affect the accuracy of this internal compass is the power supply cables and motors. This can be checked using Mission Planner's CompassMot feature as described <a rel="nofollow noreferrer noopener" href="https://ardupilot.org/copter/docs/common-compass-setup-advanced.html#compassmot-compensation-for-interference-from-the-power-wires-escs-and-motors" data-sourcepos="42:187-42:340" target="_blank">here</a>.</p>
<h1 dir="auto" data-sourcepos="44:1-44:28">
<a id="user-content-bypass-encoder-low-level" class="anchor" aria-hidden="true" href="#bypass-encoder-low-level"></a>Bypass Encoder (Low-level)</h1>
<p dir="auto" data-sourcepos="46:1-46:501">The encoders are currently bypassed as the front left wheel encoder is faulty. To reenable wheel encoders and allow speed control, either setting the parameter <a href="https://git.soton.ac.uk/gdp-16/gdp_software/-/blame/main/low_level_control/motor_controller/motor_controller.py?ref_type=heads#L29" data-sourcepos="46:161-46:308">BYPASS_ENCODER</a> to false or remove if clause everywhere in <a href="https://git.soton.ac.uk/gdp-16/gdp_software/-/blob/main/low_level_control/motor_controller/motor_controller.py?ref_type=heads" data-sourcepos="46:353-46:500">motor_controller.py</a>.</p><!--EndFragment-->
</body>
</html>This page contains some common issues and tips that may be useful when working with the rover.

[Jerking motion of the rover](https://github.com/Alp-1/NANA-A-Low-Cost-Approach-For-Autonomous-Forest-Navigation-Using-Mobile-Robotics-/wiki/_new#jerking-motion-of-the-rover)
[Mavlink connection not found by Rpi](https://github.com/Alp-1/NANA-A-Low-Cost-Approach-For-Autonomous-Forest-Navigation-Using-Mobile-Robotics-/wiki/_new#mavlink-connection-not-found-by-rpi)
[Weighting of EKF sources in ArduRover](https://github.com/Alp-1/NANA-A-Low-Cost-Approach-For-Autonomous-Forest-Navigation-Using-Mobile-Robotics-/wiki/_new#weighting-of-ekf-sources-in-ardurover)
[Setting EKF sources](https://github.com/Alp-1/NANA-A-Low-Cost-Approach-For-Autonomous-Forest-Navigation-Using-Mobile-Robotics-/wiki/_new#setting-ekf-sources)
[Compass issue](https://github.com/Alp-1/NANA-A-Low-Cost-Approach-For-Autonomous-Forest-Navigation-Using-Mobile-Robotics-/wiki/_new#compass-issue)
[Bypass Encoder (Low-level)](https://github.com/Alp-1/NANA-A-Low-Cost-Approach-For-Autonomous-Forest-Navigation-Using-Mobile-Robotics-/wiki/_new#bypass-encoder-low-level)


Jerking motion of the rover
Sometimes the rover may exhibit jerking motion when it is stationary. This might caused by the noise present in the RC signal carried from RC receiver to Pi Picos. The noise can be filtered out by using an average filter. The filter is implemented in [central_hub.py](https://git.soton.ac.uk/gdp-16/gdp_software/-/blob/main/low_level_control/central_hub/central_hub.py?ref_type=heads) with the window size (RC_FILTER_WINDOW_SIZE) currently set to 3. To achieve better filtering, the window size can be increased. However, increasing the window size will increase the delay in the control signal.

Mavlink connection not found by Rpi
If the return value of the function initialise_mavlink() is (system 0 component 0) and the error message of "Message HEARTBEAT not found" is displayed, it means that the Rpi is not able to connect to the flight controller. Some possible solutions are:

Try to establish the connection again by calling the function initialise_mavlink() again.
Try to connect to the flight controller using mavproxy (e.g. mavproxy.py --master=/dev/ttyAMA0 --baudrate 57600) and check if the connection is established. Reboot the flight controller and rerun the script.
Power cycle the entire rover.

A working connection should display "Heartbeat from MAVLink system (system 1 component 0)".

Weighting of EKF sources in ArduRover
The weigth of the sources in the EKF can be adjusted by the respective noise parameters such as EK3_MAG_M_NSE, EK3_WENC_VERR etc. The noise are related to the resolution of the sensors but there are other factors that can affect the RMS noise of each sensor. The following table contains the datasheets of the sensors used in the rover and the noise values estimated.
Detailed information on the noise parameters can be found in [the EKF documentation](https://ardupilot.org/dev/docs/extended-kalman-filter.html).



Sensor
Noise (minimum)
Datasheet
Notes




Magnetometer RM3100
15nT = 0.00015 gauss
https://www.tri-m.com/products/pni/RM3100-User-Manual.pdf
Cycle counts of Magnetometer is assumed to be the default value of 200.Ardupilot param EK3_MAG_M_NSE only allows minimum of 0.01 gaussEK3_YAW_M_NSE takes the noise in yaw angle measurement in radians


Optical flow PMW3901
N/A
[https://wiki.bitcraze.io/\_media/projects:crazyflie2:expansionboards:pot0189-pmw3901mb-txqt-ds-r1.00-200317_20170331160807_public.pdf](https://wiki.bitcraze.io/%5C_media/projects:crazyflie2:expansionboards:pot0189-pmw3901mb-txqt-ds-r1.00-200317_20170331160807_public.pdf)
EK3_FLOW_M_NSE has a min value of 0.05 rad/sThe issue is to convert the information below into noise:Speed = 7.4 rad/sResolution = 16-bit


IMUMPU6000ICM42605
ICM:Gyro: 0.001 rad/sAcc: 0.005 m/s^2MPU:Gyro: 0.001 rad/sAcc: 0.005 m/s^2
[https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdfhttps://invensense.tdk.com/wp-content/uploads/2022/09/DS-000292-ICM-42605-v1.7.pdf](https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf)
Unsure of the IMU configuration used by the h743 flight controller, assuming the largest range (lower sensitivity, higher noise) and the noise is assumed to be equivalent to 1 LSB


Wheel encoders
No spec found

EK3_WENC_VERR is set to 0.1 m/s




Setting EKF sources
The EKF sources can be set in the ArduRover parameters as listed in [here](https://ardupilot.org/rover/docs/common-ekf-sources.html). Care should be taken when fusing the velocity sources as shown below: 

Compass issue
The compass may not be calibrated properly if there is a magfield error on ground station which will prevent arming of the rover. The compass can be calibrated by rotating the rover in different axis as per the instructions in the [ArduPilot documentation](https://ardupilot.org/rover/docs/common-compass-calibration-in-mission-planner.html). It can be done using the Mission Planner or QGroundControl.
Another faster way of calibrating the compass can be achieved using the Quick Calibration feature in QGroundControl (not available in IOS). The rover should be oriented towards North ([More details](https://ardupilot.org/rover/docs/common-compass-calibration-in-mission-planner.html#large-vehicle-magcal)). However, this method requires known GPS location and seems to be less accurate than the manual calibration.
Another factor that might affect the accuracy of this internal compass is the power supply cables and motors. This can be checked using Mission Planner's CompassMot feature as described [here](https://ardupilot.org/copter/docs/common-compass-setup-advanced.html#compassmot-compensation-for-interference-from-the-power-wires-escs-and-motors).

Bypass Encoder (Low-level)
The encoders are currently bypassed as the front left wheel encoder is faulty. To reenable wheel encoders and allow speed control, either setting the parameter [BYPASS_ENCODER](https://git.soton.ac.uk/gdp-16/gdp_software/-/blame/main/low_level_control/motor_controller/motor_controller.py?ref_type=heads#L29) to false or remove if clause everywhere in [motor_controller.py](https://git.soton.ac.uk/gdp-16/gdp_software/-/blob/main/low_level_control/motor_controller/motor_controller.py?ref_type=heads).