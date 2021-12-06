# Bill of Materials
..

# System Architecture 
The Haptic Feedback Module consist of two systems which interact with each other to simulate haptic effects; Sensor system and a Data Processing System.

![Final Architecture](https://github.com/aburt2/probatio_torque/blob/main/Images/system_architecture-Final%20Architecture.png)

The Image above shows the system architecture for the Module. An ArduinoNano Board is used to compute all the haptic effects and generate target velocity for the motor. This information is then sent to the L293D motor driver using the Accelstepper Library to control the motor speed. The motors current angle and velocity are sent to a Max patch over serial to act as inputs for sound synthesis.

## Electronic Diagram

