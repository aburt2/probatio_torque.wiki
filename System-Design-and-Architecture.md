# Bill of Materials
| Qty | Type                | Description             |
|-----|---------------------|-------------------------|
| 1   | motor               | NEMA-8 Stepper Motor    |
| 1   | sensor              | AS5600 Magnetic Encoder |
| 1   | electronics         | L293D H-Bridge          |
| 1   | electronics         | Arduino Nano            |
| 1   | electronics         | button                  |
| 1   | electronics         | 1K Ohm resistor         |
| 4   | manufacturing parts | NiMH batteries          |
| 1   | manufacturing parts | 4mm magnet              |
| 1   | manufacturing parts | 3D printed knobs        |
| 1   | manufacturing parts | 3D printed base         |
| 1   | manufacturing parts | 3D printed top          |
| 1   | manufacturing parts | ON/OFF switch           |
| 6   | manufacturing parts | M2 mounting screws      |
# System Architecture 
The Haptic Feedback Module consist of two systems which interact with each other to simulate haptic effects; Sensor system and a Data Processing System.

![Final Architecture](https://github.com/aburt2/probatio_torque/blob/main/Images/system_architecture-Final%20Architecture.png)

The Image above shows the system architecture for the Module. An ArduinoNano Board is used to compute all the haptic effects and generate target velocity for the motor. This information is then sent to the L293D motor driver using the Accelstepper Library to control the motor speed. The motors current angle and velocity are sent to a Max patch over serial to act as inputs for sound synthesis. Currently the motor is only able to manipulate the motor speed and not the torque limiting the full extent of the Haptic effects. However, two effects still mostly function even under these restrictions

## Haptic Effects

Currently only two effects from Torquetuner work on the system: Linear Spring and Spin. The linear spring effect keeps the motor at an equilibrium position and resists changes to the motor movement increasing the torque linearly the further it is from the equilibrium position. The spin effect maintains the motor speed at a constant velocity.
