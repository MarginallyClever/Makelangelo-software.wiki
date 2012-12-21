## If this is your first time using the robot

Start the software.  On Mac, double click on (install path)/java/OSX/start.sh.  On Windows, double click on (install path)/java/Windows/start.bat.

Tell the software how to "phone" the robot.  Click Settings > Port > and choose the one your robot is connected to.  

On OSX it should say something like /dev/tty.usbmodem121. You probably want the first one on the list.

On Windows it should say something like COM9.  You probably want the last one in the list.

When you get the port right green text should appear at the bottom of the screen, including the phrase "HELLO WORLD, I AM DRAWBOT #".  The menu item "Draw" at the top of the window should turn from grey to black.  If this is your first time running this robot, the next two steps will happen automatically.

A popup box will appear.  (Click Settings > "Configure limits" to return here.)  Remember the theory discussed in the assembly instructions?  The outside values are for the distance from O to the edges of your drawing area.  So the top should be H/2, the bottom -H/2, the right W/2, and the left -W/2.  The inside values are the distance from O to the edges of your paper.

Mark point O on your board.  This will make it easy to recenter your plotter in the future.

I like to mark the edges of where the paper will go with a piece of tape.  That makes it easy to line up the next piece of paper without re-measuring._

Your java program will now remember your machine limits, paper position, and USB port for next time.

## Centering the plotter

1. Click Settings > Drive Manually
1. Click the buttons to move the plotter in each direction.
1. Click "This is home" when the plotter is centered.

## Loading an image

1. Click File > Open File... 
1. Change the file format to "images".
1. Select your image on the computer.
1. Wait while the program converts it for you.  Maximum time is ten minutes.  Some images turn out better than others.  That's life!

## Loading gcode

1. click File > Open File...
1. Select your gcode file.

## Previewing your image

1. Left click & drag to move the image around.
1. Right click & drag to zoom in and out.  On a device with a touch pad you can use ALT- and ALT+ to zoom.

## Drawing

1. Load an image/gcode.
1. Click Draw > Start.
1. Click Draw > Pause if needed.  You can later Draw > Unpause to continue.  If you turn off the program or disconnect the robot while paused you will not be able to resume from the same location.
1. Click Draw > Halt to stop a drawing.
1. The preview will turn red to show which parts are finished.  The image will turn green in the parts the robot is drawing right now.  The green text at the bottom will show the conversation between the robot and the program.  The status bar at the bottom will show % complete, gcode line number, and time running.
 