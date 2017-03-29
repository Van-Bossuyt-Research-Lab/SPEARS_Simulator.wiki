If you are new to Git and/or Java development you should first go through the steps for [Setting Up Your Dev Environment](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Setting-Up-Your-Development-Envrionemt).  If you're an old hand at this continue below.

# Installing Java
SPEARS is written Java for platform independence and requires JRE 8 or later to be run.  You can download the latest version of Java [here](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html).

# Importing the Project
SPEARS is configured using MAVEN as a build architecture and resources manager.  Most IDE's include support for MAVEN.

## In IntelliJ
1. Use to File -> New -> Project from Existing Sources
1. Navigate to the folder you synced to Git and select pom.xml
1. IntelliJ should recognize this as a MAVEN project
1. Click through the rest of the options as default
1. Project should now be open
1. In the top menu bar select run configurations: "Edit Configurations"
1. Use the green plus to create a new Application run
1. In the Before Launch box, use the green box to create a new MAVEN goal
1. Enter `clean install`
1. Save the configuration and rule

## Opening the Project in Eclipse
1. Use File -> Import
1. Under Maven, select Existing Maven Projects
1. Navigate to the project directory and select pom.xml
1. Click through all as default
1. On the top menu bar, open the drop down with the green play button and select Run Configurations
1. Create a new Java Application called Run
1. Create a new Maven task "clean install" and name it build

# Next Steps
SPEARS should now be building and run on your computer.  To make sure you have everything setup try [Running a Demo Simulation](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Running-a-Simulation).

If you are interested in using SPEARS for research you're still going to need to edit some code.  See the page [Using SPEARS](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Using-SPEARS) for instructions on where to start modifying simulation object.

If you are interested in doing more extensive development in SPEARS, see [Developing for SPEARS](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Developing-for-SPEARS) for more information.