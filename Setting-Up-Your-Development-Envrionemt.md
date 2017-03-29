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
There are two different ways to get source code from GitHub depending on how you intend to use SPEARS.

## Using SPEARS for Research
If you are going to use SPEARS for research you should `fork` the repository so you have full control over your own edits.
1. Clink on the Code tab at the top of this page to return to source code view of SPEARS
1. Once there you should see the option to Fork the project (you must be signed in) ![GitHub_Fork](http://van-bossuyt-research-lab.github.io/SPEARS_Simulator/wiki_pics/github_fork.png)
1. Once you've forked the project, there should be a SPEARS repository connected to your account (not ours)
1. Open your SPEARS repo and follow the instructions below for cloning the project

## Developing for SPEARS
If you intend on developing for SPEARS you should `clone` the repository locally.  Also make sure to check out our
1. Clink on the Code tab at the top of this page to return to source code view of SPEARS
1. Once there you should the option to `Clone or Download` ![GitHub_Clone](http://van-bossuyt-research-lab.github.io/SPEARS_Simulator/wiki_pics/github_clone.png)
1. Clinking on that button will open several options.  We recommend using `Open in Desktop` but you can also manually clone from the command line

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

### [Continue](https://github.com/Van-Bossuyt-Research-Lab/SPEARS_Simulator/wiki/How-to-Set-Up-the-Project)