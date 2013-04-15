# Assembly

There are five major parts to assembly: The theory, the wiring, the software, the mechanics, and the GUI.

## Ain't Got No Time For That!

[Soldering the motor shield](http://www.youtube.com/watch?v=9cRiswOgd-E)

[Assembling the box](http://www.youtube.com/watch?v=f1BX8GT2AQU)

[Assembling the pen holder](http://www.youtube.com/watch?v=YYBOPB8tsi8)

## Theory

Imagine a grid on the surface where you will be drawing.  The grid is W wide and H tall.  The center of the drawing area O is (0,0).  The left motor L is at (-W/2,H/2).  R is at (W/2,H/2).

## Wiring

_Note: If you have purchased your Adafruit Motor Shield directly from Adafruit, you will have to assemble it yourself.  Please follow [their documentation](http://www.ladyada.net/make/mshield/make.html)._

Attach the shield to the Arduino. ![Wiring Diagram](https://github.com/MarginallyClever/Makelangelo/blob/master/wiring.jpg?raw=true)  Notice how the M3M4 are on the same end as the (silver) USB connector.  This is the same for every kind of Arduino I've assembled.

If your wire colors are red/green/blue/yellow: Stepper L is connected to M1 (red & green) and M2 (blue & yellow) on the Adafruit shield.  Stepper R is attached to M3 & M4 in the same way.  Match the colors in the picture.

If your wire colors are red/blue/green/black: Stepper L is connected to M1 (red & blue) and M2 (green & black) on the Adafruit shield.

If you only have the power supply, cut the male end off, strip a few mm of the wires, and attach it to the Adafruit shield where it says M+/GND.  You can also use a female plug (as in the picture above) to avoid cutting your power supply.

_Note: Don't get them backwards!  You can use a multimeter to double check positive goes to M+._

Remove the jumper on the adafruit shield next to the M+/GND.  This tells the board to use the power from the 12v2a supply, not the USB 5v0.3a.  A jumper is a little black rectangle piece that makes two pins touch each other.  You shouldn't have to force anything to slide it off.

Plug in your Adafruit 12v power supply.

Plug your Arduino to the PC with the USB cable.

Read here for information on [how to add limit switches](Adding-limit-switches).

## Software

Download and install [Arduino software](http://arduino.cc/hu/Main/Software).

Download and install the code in this GitHub repository.

Copy the AFMotorDrawbot files (./arduino/libraries/AFMotorDrawbot) to the Arduino libraries.  In Windows, the files go in [the Arduino software]/libraries/AFMotorDrawbot.  In OSX the library goes in /Documents/Arduino/libraries/AFMotorDrawbot.

In Arduino select Tools->Board and choose your board time (Duemilanove, Uno, Mega...)

In Arduino select Tools->Port and choose the port your Arduino is connected to.

Upload your Arduino code.  If you get a compile error, AFMotor is probably in the wrong place.  If you get an upload error you probably chose the wrong port in the previous step.

## Mechanics

Put the bobbins on the stepper shafts.  Bobbins have a hole in the side for an M3 screw.  

Mount the motors on the wall.  Your kit should include L brackets that make wall assembly a little easier.
Screw the M3 spacers into the motor face.  Screw the M3s through the L brackets and into the spacers.  Put some other screws (drywall screws?) through the front of the L bracket and into your wall/board.

Attach some string to each bobbin.  The easiest way to attach string is to tie a loop into the end of the string and then hook the loop over the set screw in the bobbin.   To make a loop, fold the end of the string over on itself and then tie [an overhand knot](http://www.animatedknots.com/overhand/index.php).

Wind the string on each bobbin.  Click Settings > Jog Motors and click "IN" until you've wound enough string that it holds on its own.  Loading more than your machine needs may make your machine less accurate.  The diagonal distance across your drawing area is long enough.

Attach the plotter to the other end of the strings.  Another loop will be easy to detach when necessary and never let go at the wrong moment.

