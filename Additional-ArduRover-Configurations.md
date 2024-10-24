## Specifying message rates in a file
In ArduPilot, it is possible to specify the message rates for MAVLink messages in a file. This is useful when you want to change the message rates without setting the message rates in the GCS. See [here](https://ardupilot.org/dev/docs/mavlink-requesting-data.html#specifying-message-rates-in-a-file) for more information.

Alternatively, the message rate can be configured using MAVLink commands. See  [Using REQUEST_MESSAGE](https://ardupilot.org/dev/docs/mavlink-requesting-data.html#using-request-message) or [Using SET_MESSAGE_INTERVAL](https://ardupilot.org/dev/docs/mavlink-requesting-data.html#using-set-message-interval) for more information.  
Note that conflicting requests might happen if multiple GCS or requests are made.

![image](https://github.com/user-attachments/assets/6ddbead1-093f-44bf-b708-b7b680f6ca9b)


More information can be found [here](https://ardupilot.org/dev/docs/mavlink-requesting-data.html).


## Add lua script to flight controller
Lua script can be added to the flight controller by uploading the scripts into `APM/scripts` through SD card or [MAVFtp](https://ardupilot.org/planner/docs/mission-planner-configuration-and-tuning.html#mavftp). Some parameters are required to be set in order to enable the lua script. See [here](https://ardupilot.org/rover/docs/common-lua-scripts.html) more information.

## Failsafe overwrite
These options allow user to disable certain failsafe options.

[FS_GCS_ENABLE](https://ardupilot.org/rover/docs/parameters.html#fs-gcs-enable-gcs-failsafe-enable) - Enable/Disable ground control station disconnect failsafe.

[FS_EKF_ACTION](https://ardupilot.org/rover/docs/parameters.html#fs-ekf-action-ekf-failsafe-action) - Failsafe action when EKF failsafe is triggered (including GPS failsafe). Alternatively, configure [FS_EKF_THRESH](https://ardupilot.org/rover/docs/parameters.html#fs-ekf-thresh-ekf-failsafe-variance-threshold) to have finer control over the EKF failsafe.

[FS_ACTION](https://ardupilot.org/rover/docs/parameters.html#fs-action-failsafe-action) - Action to take when failsafe is triggered. Set to 0 to **COMPLETELY DISABLE** failsafe.

## GPS configuration
According to [this](https://ardupilot.org/rover/docs/common-non-gps-to-gps.html#common-non-gps-to-gps), ArduRover supports GPS/non-GPS transitions as well using other sensors as the input source to the EKF3. 

[AHRS_GPS_MINSATS](https://ardupilot.org/rover/docs/parameters.html#ahrs-gps-minsats-ahrs-gps-minimum-satellites) - Minimum number of satellites required for GPS to be considered as valid.