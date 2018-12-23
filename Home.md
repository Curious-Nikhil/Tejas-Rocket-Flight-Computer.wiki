## Welcome to the Tejas-Flight-Computer wiki!

# Software Design
In total there will be two flight controllers. One for LaunchPad and one for the rocket guidance and retrieval. Launchpad computer is fairly simple to design and fabricate. The challenge, however, lies with the Flight Controller. 

**Goals**
* Know the orientation
* Know the Altitude 
* Control the Pyros
* Control 2 Servo Motor
* Log Flight Data - Black Box
* Epic Star Wars Launch sound! 

**Challenges:**
* Zero - Fault System
* Low memory
* Less Processing Power

The Flight Computer has 3 sensors in total working in tandem with a filter on top to give inputs to the control system. A second MPU 6050 sensor or ADXL335 sensor can be used to check if the error is TVC has come to zero or not, Closed Loop TVC Calibration.

Staging

1. Standby Mode - YT
1. Hold Down/Scrub - Pauses the Countdown
1. Alarmed - Countdown of 10 seconds
1. Launch - Flight Mode - TVC is online and data is logged at 2 times/seconds
1. Detects Apogge - Triggers Parachute
1. Detects Landing - Starts exporting data to SD Card
1. Switches to Idle Mode
1. Beeps

***

# Development Phases
## Phase Zero
**“Make all the components talk with arduino”**

## Phase One
**“Make sense of the data coming through”**

