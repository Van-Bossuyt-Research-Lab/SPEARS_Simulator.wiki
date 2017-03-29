
# Building Experiments in SPEARS

SPEARS should now be building and run on your computer.  The next step is to get it to run what you want.  SPEARS is designed with 4 implementable objects you can use to customize your simulations.  Each implementation of one of these is linked to a particular Platform.  For more information on Platforms see the [Overview](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Overview-of-Platforms-in-SPEARS).  SPEARS comes with examples of each of these objects and you can check them out by [Running a Demo Simulation](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/Running-a-Simulation).

## Modifying Platforms
Platforms are controlled using a Physics Model and an Autonomous Code Model.  Physics Models should control how the Platform interacts with its Environment while the Autonomous Code Model should obtain information from the Environment and use it to make decisions and issue commands.

### Physics Models
Physics models are control how your simulated platform interacts with its environment.  While there are default physics models included in our release, we highly recommend you define your own to suite your needs.  You can define your physics model any way you like, there is also an RK4 function to help you.  The most important thing is that you define DriveCommandHandlers for your physics models.  These handlers should take a text (String) command and use it to control elements of the physics model.  You can view the existing models for examples on how to implement these handlers.

### Autonomous Code Models
Code Models are the primary focus of SPEARS.  As with with physics models you can define them however you like so long as they return a text (String) command.  If no action is to be taken, they should return an empty String: "".  You can look at the abstract class RoverAutonomousCode for examples of how your Code Models can generate unique logs.

## Modifying Environments
Environments in SPEARS are two fold.  There are Modifiers which control how the environment Map is generated and Populators which exist within the map and are query-able after initialization.

### Modifiers
Modifiers take in an `EnvironmentMap` to their `modify()` method and should return a new distinct Map.  To implement your own Modifiers you must overwrite the `doModify()` method.  The constructor for your modifier must call the super constructor with the type.  The super constructor can also take an optional boolean parameter if the Modifer is a Generator.  A Generator should be able to take a `null` map argument and produce a new base map.  Generators are the first modifier called to create a new Map.  In order to use them in SPEARS, you must tag your Modifier with a `@Modifier` annotation which should specify the type and name of your parameter, all parameters it requires, and whether it is a generator.

### Populators
Populator should be used to encode information such as mission targets or obstacles in your Environment.  To create your own Populator overwrite the `doBuild()` method.  `doBuild()` should populate and return a `RecursiveGridList` that matches the size of the argument Map.  Additionally you must implement a `PopulatorDisplayFunction` that converts a value to a Color which can be drawn on the map.  Populators are queried from the Environment using their name so it should be unique.  To use your Populator in SPEARS you must label it with a `@Populator` annotation that specifies the type, name, build parameters, and coordinates.