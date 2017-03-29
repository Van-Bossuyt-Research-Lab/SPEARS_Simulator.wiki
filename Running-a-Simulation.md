## Starting a Simulation from the GUI
SPEARS should launch as a full-screen embedded desktop application though it can also be launched as purely a command line interface.  To create and run a new simulation follow the instructions below:
1. On launch you should see a start up dialog that looks like  
![start up](http://van-bossuyt-research-lab.github.io/SPEARS_Simulator/wiki_pics/new_sim_start.png)
1. The first thing to do is set up an Environment, you can only setup one environment for each type of Platform
1. Clicking on `Set Up...` should open a window like  
![new env](http://van-bossuyt-research-lab.github.io/SPEARS_Simulator/wiki_pics/new_env.png)
1. The gray combobox will allow you to select an environment generator.  You can modify that environment my applying modifiers using the `Add` button.  Modifiers are applied in order.
1. The check boxes on the right indicate available Populators, you can add them by checking the boxes and completing the parameter pop-ups.
1. Once everything is ready, press `Generate` to build your environment.
1. This may take awhile especially with large maps but eventually you should see a preview appear  
![env with preview](http://van-bossuyt-research-lab.github.io/SPEARS_Simulator/wiki_pics/sim_with_preview.png)
1. At this point you can go back and change any settings you don't like
1. You can also save the Environment by right-clicking on the preview window.
1. When you're ready to continue click `Use Environment`
1. You can now add Platforms to your Environment using the `Add` button on the first window.
1. Clicking `Add` should open a window like this  
![new platform](http://van-bossuyt-research-lab.github.io/SPEARS_Simulator/wiki_pics/new_platform.png)
1. This dialog will require you to select a Physics Model and a Code Model for your new Platform and provided them the appropriate parameters.
1. Once you have Platforms added your startup dialog should look like this  
![complete start up](http://van-bossuyt-research-lab.github.io/SPEARS_Simulator/wiki_pics/new_sim_end.png)
1. Now you can select at the top to `Accelerate the Simulation`.  Running with this option will close the GUI and run the simulation faster than real-time, most likely between 6~10 times real-time.
1. You can also save this startup configuration for future use, or to run from command line.
1. However saving a configuration with a Temp environment is risky, you can right-click on your environment to reset it to the file you saved above.
1. You can also choose to setup a second platform if you so desire.
1. Once you're happy with the configuration hit `START`
1. You won't see any windows now but the simulation is running.  To open monitoring windows go to the menu bar at the top of the program and look for `View`  
![View Windows](http://van-bossuyt-research-lab.github.io/SPEARS_Simulator/wiki_pics/open_windows.png)
1. The most meaningful information about your simulation should be published into log files.
1. Log files are published to date labeled folders in whatever directory you launched SPEARS from  
![log structure](http://van-bossuyt-research-lab.github.io/SPEARS_Simulator/wiki_pics/log_folders.png)


## Starting a Simulation from the Command Line

Simulations can also be run via the command line passing a filepath to SPEARS.  The file should be a valid run configuration file.  See the section above on how to make run configuration files.

`java -jar SPEARS.jar "path/to/run.cfg"`