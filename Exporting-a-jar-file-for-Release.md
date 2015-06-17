# Running the Maven "package" phase from the command line

```shell
mvn clean package
```

# Creating a  run configuration in Eclipse for the Maven "package" phase

A Maven run configuration for the "package" goal is necessary for taking the compiled code and packaging it in a runnable JAR. See screenshots below which detail how to create one.

Step 1. Right click on your Maven Project

![exporting-a-jar-file-for-release-0](https://cloud.githubusercontent.com/assets/4303638/8214140/281438cc-14f5-11e5-8469-2cc229fd78f9.png)

Step 2. Select "Maven Build" and create a new one. 

![exporting-a-jar-file-for-release-1](https://cloud.githubusercontent.com/assets/4303638/8214153/442e8fe4-14f5-11e5-85c0-58dc219c250d.png)

Step 3. Use the screenshot to create a run configuration for the package phase.

![exporting-a-jar-file-for-release-2](https://cloud.githubusercontent.com/assets/4303638/8214168/5683364a-14f5-11e5-96f0-61db8f7f99bf.png)

The console view in Eclipse will display the output from running your Maven run configuration. This will detail where to find jars. The runnable jar is Makelangelo-{version.name}-jar-with-dependencies.jar NOT Makelangelo-{version.name}.jar 

Where {version.name} is something like v7.1.0

# Further readings
It is recommend to read over [this tutorial](http://www.mkyong.com/maven/how-to-create-a-jar-file-with-maven/).