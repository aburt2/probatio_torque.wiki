Two Sound Examples were developed using Max/MSP. The examples can be found in the repository under the Examples folder.

# Turntable
__Description:__ Control the playback of a module by spinning the motor. The readData patch shared by both examples reads Serial data from the module and separates the velocity and angle data. If the velocity is constantly above a threshold value the sample plays at a regular speed. Alternatively, when you manually stall the motor or spin it the sample speed is determined by the measure motor velocity.
__Haptic Mode:__ Spin

![turntablePatch](![pitchBendPatch](https://github.com/aburt2/probatio_torque/blob/main/Images/turntable.png))

![readDataPatch](https://github.com/aburt2/probatio_torque/blob/main/Images/readData.png)

# Pitch Bend
__Description:__ Control the Pitch Bend of a MIDI channel using the Module. The angle of the motor is used to control the pitch bend of a note. The linear spring effect ensures the motor always returns to equilibrium once you let go of the motor.
__Haptic Mode:__ Linear Spring

![pitchBendPatch](https://github.com/aburt2/probatio_torque/blob/main/Images/pitchBend.png)