## Motor Connection
The existing code works with the following connection:

| Motor wire - colour | Motor Driver Connection |
| :---: | :---: |
| Front Left - white | Front motor driver M1B |
| Front Right - white | Front motor driver M2B |
| Rear Left - white | Rear motor driver M1B |
| Rear Right - white | Rear motor driver M2B |

| Motor wire - colour | Current Sensor Connection |
| :---: | :---: |
| Front Left - yellow | Positive |
| Front Right - yellow | Negative |
| Rear Left - yellow | Positive |
| Rear Right - yellow | Negative |

The remaining wire connects between the Terminal A of motor driver to the current sensor.

## Low Level Controller connection
![image](https://github.com/user-attachments/assets/97a34771-bb03-4de7-b9c8-bd304ad2a0cc)


There are two short IDC 10-pin connectors to connect between Pi Pico stripboards. Then the connectors going to top level is a 6-pin IDC connector between central hub and RC receiver, and a 10-pin IDC connector linking low-level to flight controller. The orientation of the plug is shown below and labelled with electrical tape.

![image](https://github.com/user-attachments/assets/6a1204a1-ea6f-437f-bc08-6d3553956ded)

Note:

The tricky connection is the one between central Pi Pico to flight controller. The 10 pins carries different information hence jumper is required to put them in different ports on flight controller. Then the jumpers are grouped on a 10-pin 0.1" header that goes to a IDC connector. The orientation is same as the receiver's IDC connector, with the flat side labelled with tape as well.

A plug is being developed to replace the jumper wires as it is difficult for one to identify the correct connection in the field. However, we realised that it would be much easier (mechanically and electronic-wise) to manufacture a PCB that act as a shield on top of the flight controller and create a 10-pin breakout on it  that can goes to the central hub using IDC connector.