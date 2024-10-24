# ArduPilot Log Analysis
This is the main approach we used to analyse the performance of the rover after a mission.

## Getting Log
Ensure there are at least 500MB left on SD card to prevent wiping off old logfiles. The limit can be changed in the parameter [LOG_FILE_MB_FREE](https://ardupilot.org/rover/docs/parameters.html#log-file-mb-free-old-logs-on-the-sd-card-will-be-deleted-to-maintain-this-amount-of-free-space).

The fastest method is to transfer the logs from SD card to host machine directly.
The logs are stored in the SD card in the folder APM/LOGS. However, if the SD card is not accessible, the logs can be downloaded from the flight controller using ground control software e.g. MavProxy/MissionPlanner etc., albeit at a much slower rate. Another alternative is to use the telemetry logs (tlogs) from the ground control software as long as the option to save tlogs is enabled and the ground control software is connected to the flight controller during the mission.

## Log Analysis
Options:
1. [UAV Log Viewer](https://plot.ardupilot.org/): Good for visualisation and trim tlog files. Can even trace the messages & Params from the log file.
2. MATLAB:
You can use this [GUI app](https://uk.mathworks.com/help/uav/ref/flightloganalyzer-app.html) but it is only available for tlog files. Alternatively, you can use Mission Planner to export the binary log file to a .mat file and then use MATLAB to analyse the log file. (Navigate to DataFlash Logs tab in Mission Planner and click on the "Create MATLAB File" button, see [here](https://ardupilot.org/copter/docs/common-downloading-and-analyzing-data-logs-in-mission-planner.html#automatic-analysis-of-logs))

The MATLAB script in Appendix ([download](Analyse_UAV_log.mlx)) can be used to calculate some of the performance metrics used in the report. 
