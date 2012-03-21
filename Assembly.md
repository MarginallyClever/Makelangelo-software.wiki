# Assembly
Picture the L(left) stepper and the R(right) stepper are at the ends of a line LR.  LR runs horizontally across the top of the rectangular drawing area that measures W*H.  Halfway between L & R is point P.  Halfway between P and the bottom of the drawing area is point O, which should be in the middle of the board. The computer thinks O is at (0,0), L is at (-W/2,H/2).  It thinks P is at (0,H/2).

1. Attach the shield to the Arduino. ![Wiring Diagram](https://github.com/i-make-robots/DrawBot/blob/master/wiring.jpg?raw=true)  Notice how the M3M4 are on the same end as the (silver) USB connector.  This is the same for every kind of Arduino I've assembled.
2. Stepper L is connected to M1 (red & green) and M2 (blue & yellow) on the Adafruit shield.  Stepper R is attached to M3 & M4 in the same way.  If your kits came from us, match the colors in the picture.  If your wire colors differ, see the FAQ.
3. Put the bobbins on the stepper shafts.  A small piece (5cm?) of electrical tape around the stepper shafts will make a tight fit.
4. Cut the small male end of the power supply off, strip the wires, and attach it to the Adafruit shield where it says M+/GND.  Don't get them backwards!  You can use a multimeter to double check positive goes to M+.  You can also use a female plug as in the picture above and that way you won't have to cut your power supply.
5. Remove the jumper on the adafruit shield next to the M+/GND.  This tells the board to use the power from the 12v2a supply, not the USB 5v0.3a.
6. Plug your Arduino to the PC with the USB cable.
7. Plug in your Adafruit 12v power supply.
8. Download and install [Arduino software](http://arduino.cc/hu/Main/Software) and the [Adafruit stepper shield library](https://github.com/adafruit/Adafruit-Motor-Shield-library).  The library goes in Arduino/libraries/AFMotor/
9. Measure the distance (cm) R-L.  This will be the X_SEPARATION value at the top of the arduino_code.ino file.
10. Measure the distance (cm) P-O.  This will be the LIMYMAX value.
11. Measure the distance (cm) LIMYMAX-H.  This will be the LIMYMIN value.
23. Use the Arduino programming environment to update your configuration.  Search for and change the value for X_SEPARATION, LIMYMIN, and LIMYMAX.  All measurements are in centimeters (cm).
14. In Arduino select Tools->Board and choose your board time (Duemilanove, Uno, Mega...)
15. In Arduino select Tools->Port and choose the port your Arduino is connected to.  Don't worry about picking the wrong one - if that happens the next step will not work.
15. Upload your Arduino code.  If you get a compile error, AFMotor is probably in the wrong place.
16. Attach the string to the bobbins.
17. Attach the plotter to the other end of the strings.  A slip knot will be easy to remove and never let go at the wrong moment.
18. Center the plotter: gently turn the bobbins until the plotter is halfway between the steppers and halfway between the top and bottom of the area you will draw in.  I recommend you only do this with the power off.  Later versions will be self-centering.
19. Use loadSpool() in setup() to wind 5m of thread onto your bobbin.  You can alter this to load more or less depending on your needs.  (I know this step sucks, I am working on improving it)
20. Upload your changes to the Mega.  Open the Arduino Serial Interface.  You should see "== HELLO WORLD ==" followed by the limits, the feed rate, and the acceleration.  If you are running without SMALL_FOOTPRINT defined, you should also see the help instructions.
21. Open the serial communication window in Arduino.  Change the Baud rate to 57600.  Text should appear on screen.
22. Start sending g-code commands.  Remember +X is right and +Y is up.
23. Check that your machine is calibrated.
24. Try the GUI to draw large pictures or run it etch-a-sketch style.