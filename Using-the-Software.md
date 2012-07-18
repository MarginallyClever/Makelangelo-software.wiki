## If this is your first time using the robot

1. Connect the robot to the computer via USB cable and start the software.

Mac: (install path)/java/>**java -classpath RXTXcomm.jar -Djava.library.path=classes/rxtxnative/Mac_OS_X -jar DrawbotGUI.jar**

Win: (install path)/java/>**java -classpath RXTXcomm.jar -Djava.library.path=classes/rxtxnative/Windows -jar DrawbotGUI.jar**

1. Green text should appear at the bottom of the screen, including the phrase "== HELLO WORLD ==".  The menu item "Draw" at the top of the window should turn from grey to black.  If this does not happen, click Settings > Port > and choose the one your robot is connected to.  When you get the port right it will connect automatically and remember your settings.
1. Click Settings > Configure machine limits.  Follow the on screen instructions to tell the robot how big it is._add picture to explain_
1. Click Settings > Configure paper limits.  Follow the on screen instructions to tell the robot where your paper is on the wall.  Remember that both configurations are relative to the same spot on the wall.
1. Attach some string to each bobbin and click Settings > Load bobbins.  Avoid loading more than your machine needs.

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
 