Picture the L(left) stepper and the R(right) stepper are at the ends of a line LR.  LR runs horizontally across the top of the rectangular drawing area that measures W*H.  Halfway between L & R is point P.  Halfway between P and the bottom of the drawing area is point O, which should be in the middle of the board. The computer thinks O is at (0,0), L is at (-W/2,H/2).  It thinks P is at (0,H/2).
# Attach the shield to the Arduino. !https://github.com/i-make-robots/DrawBot/blob/master/wiring.jpg?raw=true(Drawbot Wiring Example)!
# Stepper L is connected to M1 (red & green) and M2 (blue & yellow) on the Adafruit shield.  Stepper R is attached to M3 & M4 in the same way.  If your wire colors differ, see the FAQ.
# Put the bobbins on the stepper shafts.  A small piece of tape around the stepper shafts will make a tight fit.
# Attach the string to the bobbins.
# Attach the plotter to the other end of the strings.  A slip knot will be easy to remove and never let go at the wrong moment.
# Center the plotter: gently turn the bobbins until the plotter is halfway between the steppers and halfway between the top and bottom of the area you will draw in.  I recommend you only do this with the power off.  Later versions will be self-centering.
# Measure the distance (cm) R-L.  This will be the X_SEPARATION value at the top of the arduino_code.ino file.
# Measure the distance (cm) P-O.  This will be the LIMYMAX value.
# Measure the distance (cm) LIMYMAX-H.  This will be the LIMYMIN value.
# Plug in your Arduino.  Plug in your Adafruit 12v power supply.
# Use the Arduino programming environment to update your configuration.  Look for the following lines: X_SEPARATION, LIMYMIN, and LIMYMAX.
# Use loadSpool() in setup() to wind 5m of thread onto your bobbin.  You can alter this to load more or less depending on your needs.
# Upload your changes to the Mega.  Open the Arduino Serial Interface.  You should see "== HELLO WORLD ==" followed by the minimum - maximum limits, the feed rate, and the acceleration, followed by instructions.
# Follow the on-screen prompts.