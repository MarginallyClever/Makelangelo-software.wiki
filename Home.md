h1. Everybody not a developer

Please visit http://www.makelangelo.com/ for more information.

h1. Developers

_How to get started hacking on the Makelangelo project_

h2. Thanks

Thank you to Chris Mills for contributing these instructions.

h2. Download

Eclipse IDE for Java Developers
https://www.eclipse.org/downloads/

Java Development Kit (7 or 8)
http://www.oracle.com/technetwork/java/javase/downloads/index.html

Java Simple Serial Connector Library
https://code.google.com/p/java-simple-serial-connector/
http://search.maven.org/#browse|1137382833, "jssc-2.8.0.jar"

h2. Steps

Install the JDK, then Eclipse
In Eclipse, note your Workspace location on first startup and move "jssc-2.8.0.jar" to this folder.

Navigate to _Window > Preferences > Java > Installed JREs_.
If "jre..." is installed rather than "jdk...", select _Add > Standard VM_ and locate your JDK install. The other fields should fill in automatically.
Checkmark "jdk..." in the _Installed JREs_ pane to select as default.

Choose _File > Import > General > Existing Projects into Workspace and select _Next_.
Choose _Browse_ next to _Select root directory_ and select the root folder of your "Makelangelo-master" download/clone from Github.
Eclipse will scan the folder and find the project. Choose _Finish_.

In the Package Explorer on the left, navigate to the Makelangelo project's _Properties > Java Build Path > Libraries_.
Remove any entries currently attached.
Select _Add Library > JRE System Library > Workspace default JRE_, and it should select the JDK we set up.
Select _Add External JARs_ and navigate to your Workspace folder. Select "jssc-2.8.0.jar" to add it to your project.

Select _Makelangelo > Run As > Java Application_
Makelangelo should run!

h2. Help

Please visit our forums at https://www.marginallyclever.com/forum/viewforum.php?f=22