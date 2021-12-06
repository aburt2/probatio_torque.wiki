# Welcome to the probatio_torque wiki!

Probatio is a Digital Musical Instrument (DMI) prototyping toolkit for rapid testing for various DMI configurations. The system is composed of a base with 9 slots for modules all connected as part of a single I2C Hub. Each module is a self-contained DMI that includes a sensor interface such as buttons, rotary encoders, or Joysticks. These send information over I2C to an ESP32 controller. This controller sends this data in the form of OSC messages which can then be connected to other devices for sound production.

This project is for the development of a Haptic-Feedback Module for Probatio. This module will use a stepper motor to simulate various haptic feedback effects. Basic sound examples will also be produced to demonstrate the use of the module. Haptic feedback is important in an instrument as it aids with performer-instrument intimacy.

## Project Goals
1. Port TorqueTuner firmware design by Mathias to an Arduino Nano Board
2. Replicate the function of Mechaduino Platform using a NEMA-8 Stepper motor and magnetic encoder
3. Design and 3d print a 2x2 Probatio Block
4. Create basic Sound Examples for the Block

## Project Timeline
![Project Timeline](https://github.com/aburt2/probatio_torque/blob/main/Images/project_timeline.png)

## Project Progress
- [x] ~~Create System Architecture for Module~~
- [x] ~~Port TorqueTuner software~~
- [x] ~~Replicate Mechaduino Functionality~~
- [x] ~~Design Probatio Block~~
- [x] ~~3D print Probatio Block~~
- [x] ~~Create Basic Sound Examples~~

## Future Project Work
- [ ] Update Firmware to work on Probatio
- [ ] Update Hardware for NEMA17 Motor
- [ ] Update 3D printing models for larger NEMA 17 motor
- [ ] Add rubber washers and foam to minimize rattling
- [ ] Update knob for firmer attachment to motor shaft