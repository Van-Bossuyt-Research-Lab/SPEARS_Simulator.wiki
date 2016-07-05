# Download Git or GitHub
Whether you are on Mac or Windows I would recommend using GitHub for Windows (Mac).  If you want to be traditional or are familiar with command line you can use git, but it's a little less intuitive.
## Downloading GitHub
### For Windows
1. Go to [GitHub for Windows](https://windows.github.com) and download
1. Walk through the installation until you can run the until you can launch the application (which may take a few seconds)
1. If you are prompted to sign do so (if you don't sign in you won't be able to submit changes)
1. If not click the gear in the top right corner and select "Options..."
![GitHub Options Selection](https://lh4.googleusercontent.com/CJQ_6G5WOVUyyemKErhOIG-7_xHu-C-cf0jUD9BgVbJfKCGlj6aKwnBVc_JpZrxzXackiHH87e9vovg=w1413-h698)
1. Then click "Add account" and enter your sign in information  
![GitHub Add Account](https://lh5.googleusercontent.com/13JnWr7RvsmOnqXV6PjrmU7K39pQ6LuVTyqE-83lW7qU_v1h5MdtJ79B4ow5ccND3aJFHxHubDOxb0E=w1413-h698)

### For Mac
1. Got to [GitHub for Mac](https://mac.github.com) to download the installer
1. Should be close enough to the Windows process to follow those instructions
1. Please update this Wiki page as you go through it

## Downloading Git
1. Go to [Git Downloads](http://git-scm.com/downloads) and download the installer for your operating system
1. Once the program is installed open Git Bash
1. Use the commands below to set your username and email in Git.  These should be the same as they are for GitHub.  
`git config --global user.name "John Doe"`
`git config --global user.email johndoe@example.com`  
1. you don't need to enter a password anywhere as Git will ask you to sign in to GitHub every time you try to commit code.

# Getting the Project
## Navigate to the repository on GitHub.com
1. In the top left of the GitHub home page change the user from yourself to CSM-PHM-Project  
![GitHub Profile Select](https://lh4.googleusercontent.com/rW3_zl0uRi2OBerjN3tUQUVfN8CIOOCXAdbEWQbSV8xh-abgyHVWDThbw6iWXSSQGoHrkXDO1DXhxJE=w1413-h698)  
1. On the right hand side of the page, select this repository  
![Repository Selection](https://lh3.googleusercontent.com/t7oTCrZxmcKCg4kBQP8yX6YLEwXCXz4-Ksier0TIP3QWXOw4Tm95A5c8r5Ey_awyZ5G21q2KKnIJSuE=w1413-h698)  
1. Now in the bottom right corner you should see something like this:  
![Repository Clone Options](https://lh3.googleusercontent.com/1NMHC6AYvH1e8dbXkP0LUI6aBkoo0HBcFCW3lxAOxCbvA4qHD4WC6DskTsMjS3Bfhu53FF7KdTdi3qI=w1413-h698)  
1. If you are using GitHub click "Clone in Desktop", if you are using Git copy the URL

## On GitHub
1. Go back the gitHub application we minimized a while back ti should be showing a prompt to select a folder
1. Choose the folder you just made in the Eclipse loader.  DO NOT create a new folder for the project.
1. And you got it

## On Git
1. Go back to the Git command line and use `cd folder_name` to navigate to the folder you made in the Eclipse loader.
1. Use the `mkdir project_name` command to create a new folder for the project
1. `cd` into your new folder
1. Use the `git init` command to create a new repository
1. Then type `git remote add origin` add a space and paste in the URL you just copied with `Shift`+`insert` or by right-clicking.
1. Press enter to submit the command
1. You may be asked to sign into GitHub depending on what we've set the visibility as
1. And you got it

# Set Up Your IDE
Use either Eclipse or IntelLiJ (recommended) to work on and run the project.
## Download IntelliJ
1. Go to [Download IDEA](https://www.jetbrains.com/idea/download/#section=windows) and select the community edition
1. Run through the installer, defaults are fine
1. At the add ins page, make sure JUnit and MAVEN are selected
1. Run

## Download Eclipse
1. Go to [Eclipse/Downloads](https://eclipse.org/downloads/) and download the most recent Eclipse IDE (currently Luna) for your operating system
1. Follow through the installation
1. Run the Eclipse and you should see something like this  
![Eclipse Launcher](https://lh5.googleusercontent.com/DPHBTdkH7xoTzKijjWmPA5gdHrM6LBz7saL7hWQe42Z6Jvgu-cS1oBSHyYG4HVV7zsoPfsBMILg2f_s=w1413-h698)
1. Use browse to create a new folder where you want your project to live
1. If you're going to be using only this folder you can check "Use this as the default"
1. Hit "OK"

# Importing the Project
## In IntelliJ
1. Use to File -> New -> Project from Existing Sources
1. Navigate to the folder you synced to Git and select pom.xml
1. IntelliJ should recognize this as a MAVEN project
1. Click through the rest of the options as default
1. Project should now be open
1. In the top menu bar select run configurations: "Edit Configurations"
1. Use the green plus to create a new Applicatino run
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
