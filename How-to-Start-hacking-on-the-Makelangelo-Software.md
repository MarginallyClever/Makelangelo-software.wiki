### Get the (free) tools we use

* [Java Development Kit [version 8+]](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [Eclipse IDE for Java Developers [Indigo and up, 3.7+]](https://www.eclipse.org/downloads/)
* [Apache Maven [version 2.2.1+, 3.3.3 recommended]](http://maven.apache.org/download.cgi)
* [Git](https://git-scm.com/downloads)
* [Kabeja](http://kabeja.sourceforge.net/docs/user/install.html)

Some people have also used [IntelliJ IDEA](https://www.jetbrains.com/idea/download/) instead of Eclipse.

### Quick start

@git clone https://github.com/MarginallyClever/Makelangelo.git --branch dev ~/Makelangelo@
the above snippet is all one command, GitHub/textile formatting is splitting it onto two lines.
@cd ~/Makelangelo@
@script/bootstrap@

The previous command line snippets will clone the latest code to your home directory and then run the bootstrap script that sets up the rest of the project (downloads an Apache Maven wrapper, downloads project dependencies and installs the project into your local Maven repository).

### IDE Specific Steps

#### Eclipse 

* Start Eclipse, then choose File > Import > Maven > Existing Maven Projects > Select root directory > Browse > _find where you cloned github/Makelangelo_ > Ok > _uncheck "Copy projects into workspace_ > Finish
* Choose Package Explorer > Right click on Makelangelo > Maven > Update project.  Wait while it downloads and configures dependencies
* Select Right click on Makelangelo > Run As > Java Application.

Makelangelo should run!  Make changes to the code and run again to see the effect.

#### IntelliJ

Instructions for IntelliJ have not yet been written.

## Now we're ready to run!

### Run

Click the green bug or Run > Debug from the menus at the top.

You will be asked what type to run.  Choose "Java application".

The app should begin.

When you are not running the app you can make changes to the code and then press debug to see the effect of your new work.  Sometimes you can make changes while the program is running!

### Exporting a jar file

You shouldn't need to do this, but here:  [See Instructions for exporting a jar file for release.](https://github.com/MarginallyClever/Makelangelo/wiki/Exporting-a-jar-file-for-Release)

#### Further reading for exporting a jar in Maven
[http://www.mkyong.com/maven/how-to-create-a-jar-file-with-maven/](http://www.mkyong.com/maven/how-to-create-a-jar-file-with-maven/)

## Contributing

When you are ready to share you changes, send us a [pull request.](https://help.github.com/articles/creating-a-pull-request/)

Don't forget to check our "issues list":https://github.com/MarginallyClever/Makelangelo/issues to see the roadmap and our list of current challenges.
