## If this is your first time using the robot

1. Connect the robot to the computer via USB cable and start the software.

Mac: (install path)/java/>**java -classpath RXTXcomm.jar -Djava.library.path=classes/rxtxnative/Mac_OS_X -jar DrawbotGUI.jar**

Win: (install path)/java/>**java -classpath RXTXcomm.jar -Djava.library.path=classes/rxtxnative/Windows -jar DrawbotGUI.jar**

1. Click Settings > Port > and choose the one your robot is connected to.

Mac: /dev/tty.usbmodem*** (the *** part changes)

Win: COM# (where # is a number.  You probably want the last one in the list)

When you get the port right green text should appear at the bottom of the screen, including the phrase "HELLO WORLD".  The menu item "Draw" at the top of the window should turn from grey to black.  If this is your first time running this robot, the next two steps will happen automatically.
1. A popup box will appear.  (Click Settings > "Configure machine limits" to return here.)  The four values are TOP, BOTTOM, LEFT, and RIGHT.  Mark a dot in the center of your drawing area (C).  Imagine a line going from the center of the left motor (L) to the center of the right motor (R).  

TOP is the distance from C straight up to line LR.  

BOTTOM is the distance from from C down to the end of your drawing area (wherever the pen holder would hit something).  This should be the same as TOP, unless you're getting fancy and put C somewhere interesting on the board.

LEFT is the distance from C to a line straight down from the center of L.

RIGHT is the distance from C to a line straight down from the center of R.

_add picture to explain_

1. A popup will appear.  (Click Settings > "Configure paper limits" to return here.)  This process is the same as configuring your machine limits (see previous step) and are relative to the same point on the board.  I find it very helpful to mark the drawing area so I know how to line up the next piece of paper without re-measuring.
1. Attach some string to each bobbin.  The easiest way to attach string is to tie a loop into the end of the string and then hook the loop over the set screw in the bobbin.   Click Settings > Load bobbins and follow the prompts on screen.  Avoid loading more than your machine needs.  The diagonal distance across your drawing area is enough.

## Loading an image

1. Click File > Open File... 
1. Change the file format to "images".
1. Select your image on the computer.
1. Wait while the program converts it for you.  Some images turn out better than others.  That's life!

## Loading gcode

1. click File > Open File...
1. Select your gcode file.

## Previewing your image

1. Left click & drag to move the image around.
1. Right click & drag to zoom in and out.

## Drawing

1. Click Draw > Start.
1. Click Draw > Pause if needed.  You can later Draw > Unpause to resume.  If you turn off the program or disconnect the robot while paused you will not be able to resume from the same location.
1. Click Draw > Halt to stop a drawing.
1. The preview will turn red to show which parts are finished.  The image will turn green in the parts the robot is drawing right now.  The green text at the bottom will show the conversation between the robot and the program.  The status bar at the bottom will show % complete, gcode line number, and time running.
 