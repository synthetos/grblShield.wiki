## Background and Shorthand
The following shorthand is used in these instructions:

	Term | Description
	-----|--------------
	DUT | Device Under Test. They gShield board that is being programmed and tested
	TESTER | The green board with the single inline connecters, 18 pogo pins, and the wired motor and power connectors
	DUT POWER | The switch that supplies power to the DUT is located on the upper right hand side of the tester board
	ARDUINO | An Arduino UNO is seated on the left hand side of the tester. It is pre-loaded with the test sequence and should run the test sequence whenever the DUT POWER is applied, or the RESET button is pressed

## Test Instructions
### Setup Test Rig 

These steps only need to be completed once at the start of a test run. 

![Tester](http://farm4.staticflickr.com/3674/12121430114_7205fb38bc_b.jpg)

* **SETUP STEP 1** Inspect the test rig and verify against the picture above
 1. Verify there is one TESTER board with 18 cup head pogo pins
 1. Verify there is an Arduino UNO mounted on the tester
 1. Verify there is an AC power adapter connected to the tester
* **SETUP STEP 2** Connect three stepper motors to the tester as per the picture
* **SETUP STEP 3** Align motor flags so they all point in the same direction - e.g. the 12:00 position. 
* **SETUP STEP 4** Turn off DUT POWER using switch on upper right side of tester and connect the AC power cord
* **SETUP STEP 5** Turn on DUT POWER and verify that the blue LED on the tester is lit. Turn off DUT POWER.

Setup is now complete.

### Instructions for Each gShield Board
Run these steps for each board to be tested. Each DUT should take less than 1 minute to complete testing.

#### Prepare the board for test

* **STEP 1** Turn the power setting potentiometers (P1, P2, P3) to the 4:00 position as shown in the folliwing pictures:

![POT1](http://farm6.staticflickr.com/5523/12121756836_998b0a6026_b.jpg)

![POT2](http://farm8.staticflickr.com/7327/12121547194_8c51fa7744_b.jpg)

* **STEP 2** Place a jumper on Motor3 as per the picture

![JUMPER](http://farm8.staticflickr.com/7327/12121547194_8c51fa7744_b.jpg)


#### Run the test

![DUT](http://farm8.staticflickr.com/7361/12121339533_87e5ae3d16_b.jpg)

* **STEP 1** Turn off DUT POWER using switch on right side of test jig
* **STEP 2** Plug the DUT into the tester. Make sure POGO pins make contact. You will need to hold down the DUT on the right hand side during test.
* **STEP 3** Turn on DUT POWER power using switch on upper right side of tester
 1. Verify that the DUT blue LED D2 is lit 
* **STEP 4** Watch the motors and make sure they complete this sequence:
 1. Motor 1 (top motor) turns clockwise at high speed for about 2 seconds, CCW for about 2 seconds and stops with the flag in the starting position (12:00). 
 1. Motor 2 does the same
 1. Motor 3 does the same
 1. All three motors do the same simultaneously
 1. All three motors turn clockwise at low speed for about 2 seconds, reverse for about 2 seconds and stop with the flags in the 12:00 starting positions
* **STEP 5** **Turn off DUT POWER** and wait until the blue power LED (D2) is completely off before proceeding to Step 6. 
* **STEP 6** Verify the blue power LED (D2) is completely off before removing DUT from the tester.

If you need to restart the motor sequnce press the RESET button located on the lower right side of the tester.

You can now go back to Step 1 for the next DUT board.

####Sample Status Report
<pre>
Line number:         0
X position:          0.000 mm
Y position:          0.000 mm
Z position:          0.000 mm
A position:          0.000 deg
Feed rate:           0.000 mm/min
Velocity:            0.000 mm/min
Units:               G21 - millimeter mode
Coordinate system:   G54 - coordinate system 1
Distance mode:       G90 - absolute distance mode
Feed rate mode:      G94 - units-per-minute mode (i.e. feedrate mode)
Motion mode:         G0  - linear traverse (seek)
Machine state:       Ready
tinyg [mm] ok> 
tinyg [mm] ok> 
</pre>

#### Alternate Steps

* **STEP 5R** Recover the BBB programmer by performing the following steps
 1. Verify the BBB has power applied. Verify the blue PWR LED next to the barrel connector should is lit
 1. Press the RESET button located at the left of the BBB. Wait 30-40 seconds. The right-most indicator light should light solid. The other 3 indicator LEDs should be off
 1. Verify the USB cable is properly connected between the BBB and the AVRISP. The USB A goes into the rear of the BBB. The USB B goes to the AVRISP
 1. Verify the green LED inside the AVRISP is lit solid. The LED on the AVRISP surface may be red or some other color