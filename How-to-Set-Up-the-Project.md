If you are new to Git and/or Java development you should first go through the steps for [Setting Up Your Dev Environment](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Setting-Up-Your-Development-Envrionemt).  If you're an old hand at this continue below.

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

# Developing in SPEARS
SPEARS should now be building and run on your computer.  The next step is to get it to run what you want.  SPEARS is designed with 4 implementable objects you can use to customize your simulations.  Each implementation of one of these is linked to a particular Platform.  For more information on Platforms see the [Overview](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Overview-of-Platforms-in-SPEARS).  SPEARS comes with examples of each of these objects and you can check them out by [Running a Demo Simulation](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Running-a-Simulation).

## Modifying Platforms
Platforms are controlled using a Physics Model and an Autonomous Code Model.  Physics Models should control how the Platform interacts with its Environment while the Autonomous Code Model should obtain information from the Environment and use it to make decisions and issue commands.

### Physics Models


### Autonomous Code Models

## Modifying Environments
Environments in SPEARS are two fold.  There are Modifiers which control how the environment Map is generated and Populators which exist within the map and are query-able after initialization.

### Modifiers
Modifiers take in an `EnvironmentMap` to their `modify()` method and should return a new distinct Map.  To implement your own Modifiers you must overwrite the `doModify()` method.  The constructor for your modifier must call the super constructor with the type.  The super constructor can also take an optional boolean parameter if the Modifer is a Generator.  A Generator should be able to take a `null` map argument and produce a new base map.  Generators are the first modifier called to create a new Map.  In order to use them in SPEARS, you must tag your Modifier with a `@Modifier` annotation which should specify the type and name of your parameter, all parameters it requires, and whether it is a generator.

### Populators
Populator should be used to encode information such as mission targets or obstacles in your Environment.  To create your own Populator overwrite the `doBuild()` method.  `doBuild()` should populate and return a `RecursiveGridList` that matches the size of the argument Map.  Additionally you must implement a `PopulatorDisplayFunction` that converts a value to a Color which can be drawn on the map.  Populators are queried from the Environment using their name so it should be unique.  To use your Populator in SPEARS you must label it with a `@Populator` annotation that specifies the type, name, build parameters, and coordinates.
