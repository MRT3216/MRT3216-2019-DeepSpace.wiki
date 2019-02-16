# Product Description:

 

# Two new sensor types for CTRE Magnetic Encoder (absolute and relative).

The CTR Magnetic Encoder is a rotary sensor that can be used to measure rotational position and velocity. The device senses the magnetic field of a diametrically polarized magnet to determine rotational position with 12 bit precision. The device provides both a Quadrature interface that may be used for relative position measurement and a Pulse Width Modulated output for absolute position measurement. The device connects directly to the Talon SRX data port and is directly supported in the Talon’s firmware.

Voltage Compensation Mode. Motor Output is expressed in output volts, and Talon will modulate the output based on battery voltage measurement.

Current Closed-Loop Mode. Talon will servo to a target current-draw.

User can now select the nominal forward and reverse output during Closed-Loop. This means that if the Closed Loop Error is nonzero (or outside of the Allowable Closed-Loop Error) but the Closed-Loop calculates a motor output that is weaker than the specified nominal value, Talon will promote the motor output to the nominal value.

Use can now specify the peak forward and reverse output during Closed-Loop.

User can now select the Allowable Closed-Loop error so that the motor drive remains neutral even if closed-loop error is nonzero.

Talon supports an advanced control mode called Motion Profile, that allows streaming the trajectory points of a motion profile into a Talon, while the Talon executes it. This ensures accurate timing between trajectory points.

Robot API supports unit scaling so sensor position/velocity and Closed-loop target position and velocity can be expressed in rotations and RPM. roboRIO Web-based config also will decode in rotations and RPM.

# Talon Firmware:

## FRC Firmware That is Available:

Talon SRX Firmware 4.17 CRF - FRC2019 

Talon SRX Firmware 4.15 CRF - FRC2019 

Talon SRX Firmware 4.11 CRF - FRC2019 

## Helpful Information:

* [Phoenix Installer](http://www.ctr-electronics.com/hro.html#product_tabs_technical_resources)
* [2019 Software Documentation](https://phoenix-documentation.readthedocs.io/en/latest/index.html)
* [FRC Teams: Using Phoenix with the roboRIO](https://phoenix-documentation.readthedocs.io/en/latest/ch06_PrepRobot.html)
* [Software Examples](https://github.com/CrossTheRoadElec/Phoenix-Examples-Languages)
* API Docs: [C++](http://www.ctr-electronics.com/downloads/api/cpp/html/index.html) / [Java](http://www.ctr-electronics.com/downloads/api/java/html/index.html)

 

 

 

 

 

Github:

             

              https://github.com/CrossTheRoadElec

https://github.com/CentrevilleRobotics/Steamworks

 

Helpful Links:

https://www.chiefdelphi.com/t/how-do-i-program-can-for-talon-srx-in-java/148910

https://www.chiefdelphi.com/t/how-to-program-talon-srx-encoders/150277

 

File:

              Example code to demonstrate how to program the encoders.