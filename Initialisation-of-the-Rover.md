## Low Level
1. After power on, the green LEDs on Pi Picos should turn on
2. When the three-way switch on **channel 7** is put to topmost position, the central hub (middle Pi Pico) should start blinking at 2Hz.
_(The following image shows control on CH5 but it should be CH7 on the left)_
![image](https://github.com/user-attachments/assets/fde977bd-b933-47c2-87fd-e6fdf2a437d1)

3. When the switch is put into middle position, the Central hub LED will blink at different rate depends on the operation mode. The summary of blinking frequency is in table below.

| Status | Blinking period (ms) |
|:------:|:--------------------:|
| Init - unknown | ON |
| Ready | 500 |
| Running, RC_ONLY | 1000 |
| Running, AIDED/AUTO | 2000 |
| E-Stop | 100 |

4. The three-way switch on **channel 5** is used to switch between RC_ONLY, AIDED and AUTO mode. The switch should be placed to the intended mode after the rover is turned on. The available modes configuration is shown in image below.

![image](https://github.com/user-attachments/assets/0df1dc2c-5898-4baf-bdfb-86a12e301350)

Note:  
A common reason stopping the low-level controller from turning on is the power connector could be loose.
For central hub Pico, you can check if the RC receiver is powered on, whereas for the left and right Pico, you can check if the front/rear wheels can be driven in RC_ONLY mode. 


## Flight Controller (ArduRover)
1. On power up, connect to "DroneBridge ESP32" (default password: dronebridge) and start QGroundControl or other ground control software to connect with the flight controller.
2. There is also an USB – C access board available inside of the rover located on the main upper shelf. It can be used to create faster and more stable connection, especially useful when PC connection is allowed.
3. The ArduRover parameters used in the project can be found [here](Level3_Run_20240109_1410.param).
