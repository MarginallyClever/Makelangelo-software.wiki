# FAQ

## My code won't upload.

Assuming you don't have a programming error, check that Tools->Board = Arduino Mega 2560 or Mega ADK and that Tools->Serial Port is on the correct COM port.

### I open the serial interface but there's only garbled text.

Change the baud rate to 57600.

### My steppers make a grinding sound and/or don't move right.

a) There is one or more loose or incorrect connection(s) between the Adafruit shield and the steppers.  Screw terminals and Molex connectors are often the culprit.
b) Crimping wires together is not as good as soldering.

### I run "demo" and my picture is small on top, big on the bottom.

Your motors are turning the wrong way and your picture is upside down.

#define REEL_IN         FORWARD
#define REEL_OUT        BACKWARD

should be reversed

#define REEL_IN         BACKWARD
#define REEL_OUT        FORWARD

like so.

### I run "demo" and my pictures are tall & thin / short & fat

LIMYMIN is not quite right.  Remeasure distance PO.

### I run "demo" and my pictures are skewed to one side.

The pen must start at O.  Even a little to one side and the simulation will not match reality.

### I tried "line x5" and the plotter moved to the left.

Motor 1 is wired to M3M4 and motor 2 is wired to M1M2.  They're backwards.

#define M1_PIN          (2)
#define M2_PIN          (1)

should be reversed.

### Where can I find more info about DrawBot?

"Marginally Clever":http://www.marginallyclever.com/