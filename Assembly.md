# Assembly
Picture the L(left) stepper and the R(right) stepper are at the ends of a line LR.  LR runs horizontally across the top of the rectangular drawing area that measures W*H.  Halfway between L & R is point P.  Halfway between P and the bottom of the drawing area is point O, which should be in the middle of the board. The computer thinks O is at (0,0), L is at (-W/2,H/2).  It thinks P is at (0,H/2).

There are four major parts to assembly: The Wiring, the software, the mechanics, and the GUI.

## Wiring

Attach the shield to the Arduino. ![Wiring Diagram](https://github.com/i-make-robots/DrawBot/blob/master/wiring.jpg?raw=true)  Notice how the M3M4 are on the same end as the (silver) USB connector.  This is the same for every kind of Arduino I've assembled.

Stepper L is connected to M1 (red & green) and M2 (blue & yellow) on the Adafruit shield.  Stepper R is attached to M3 & M4 in the same way.  If your kits came from us, match the colors in the picture.  If your wire colors differ, see the FAQ.

If you only have the power supply, cut the male end off, strip a few mm of the wires, and attach it to the Adafruit shield where it says M+/GND.  You can also use a female plug (as in the picture above) to avoid cutting your power supply.

Note: Don't get them backwards!  You can use a multimeter to double check positive goes to M+.

Remove the jumper on the adafruit shield next to the M+/GND.  This tells the board to use the power from the 12v2a supply, not the USB 5v0.3a.

Plug your Arduino to the PC with the USB cable.

Plug in your Adafruit 12v power supply.

## Software

Download and install [Arduino software](http://arduino.cc/hu/Main/Software).

Download and install the [Adafruit stepper shield library](https://github.com/adafruit/Adafruit-Motor-Shield-library).  In Windows, the files go in [the Arduino software]/libraries/AFMotor.  In OSX the library goes in /Documents/Arduino/libraries/AFMotor.

Download and install the [FrequencyTimer2 library](http://arduino.cc/playground/Code/FrequencyTimer2).  In Windows, the files go in [the Arduino software]/libraries/FrequencyTimer2.  In OSX the library goes in /Documents/Arduino/libraries/FrequencyTimer2.

In Arduino select Tools->Board and choose your board time (Duemilanove, Uno, Mega...)

In Arduino select Tools->Port and choose the port your Arduino is connected to.

Upload your Arduino code.  If you get a compile error, AFMotor is probably in the wrong place.  If you get an upload error you probably chose the wrong port in the previous step.

## Mechanics

Put the bobbins on the stepper shafts.  Bobbins have a hole in the side for an M3 screw.  

Attach some string to each bobbin.  The easiest way to attach string is to tie a loop into the end of the string and then hook the loop over the set screw in the bobbin.   Click Settings > Load bobbins and follow the prompts on screen.  Avoid loading more than your machine needs.  The diagonal distance across your drawing area is enough.

Attach the plotter to the other end of the strings.  Another loop will be easy to detach when necessary and never let go at the wrong moment.

## Calibration

Make a small mark on the your drawing surface that will mark calibration point O.

Center the plotter: gently turn the bobbins until the plotter is at O.  I recommend you only do this with the power off.

## GUI

Double click ./java/DrawbotGUI.jar. *At present DrawbotGUI.jar is only confirmed to work in Windows.*

In GUI Settings > Config tell the robot how far from point O to each edge of the drawing area.  Top is from O straight up to the line M1M2.  Left is from O horizontally to M1.  Right is from O horizontally to M2.  Bottom is from O down to whatever you like.

File > Open a sample file from ./gcode/ or load one of your own creations.

Draw > Start.

If your drawing is coming out wierd, check the [FAQ](../wiki/FAQ).