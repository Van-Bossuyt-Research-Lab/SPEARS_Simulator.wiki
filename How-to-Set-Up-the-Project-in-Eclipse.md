# Download Eclipse
1. Go to [Eclipse/Downloads](https://eclipse.org/downloads/) and download the most recent Eclipse IDE (currently Luna) for your operating system
1. Follow through the installation
1. Run the Eclipse and you should see something like this
![Eclipse Splash and Workbench Selection](https://lh3.googleusercontent.com/Qc9B9dthZlc68964TuPqs8glXT4XDG2grQj1qgvyOCXp9ed-jV89tZYZlz9eC4RYmhFISGU4xAtzL0g=w1413-h698)
1. Use browse to create a new folder where you want your project to live
1. If you're going to be using only this folder you can check "Use this as the default"
1. Hit "OK" and Eclipse should open
1. Minimize this, we'll come back to it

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
![GitHub Profile Select](https://lh3.googleusercontent.com/QMXkwaXyZXISgTSdv8aQVAjFMb_lm2GldbN6UllkjFAV3jltUpY0RPRXN3mlewIraDP45PTo8ly1ZUY=w1413-h698)  
1. On the right hand side of the page, select this repository  
![Repository Selection](https://lh5.googleusercontent.com/fd0cNxJESrAF0IHci_XQDWZ5tnvQ8rSxxsN6_CIwi9qv5XBhPB7IRpKjNbwRI6t-xgL1KYSPz5-GVnM=w1413-h698)  
1. Now in the bottom right corner you should see something like this:  
![Repository Clone Options](https://lh3.googleusercontent.com/W3NIsG6-ATw3lbI47dS4s1W9zNlIyUxcl7cnuopS2cYX6MySukKzj6FdoAib6AS8ynLGPKwR-XBp7UU=w1413-h698)  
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

# Opening the Project in Eclipse
1. Go Back to Eclipse
1. In the top left corner select "New Java Project" from the new menu  
![New Project in Eclipse](https://lh3.googleusercontent.com/ZJLIqH1aDWLLlgczmnsxD17zYqzxGi9alkvl1LXczU6FO-01rMsBces0WaG4493hGDpIm5hc0Pwnk34=w1413-h698)  
1. In the "Project name:" field type the name of the project  
![Naming a New Eclipse Project](https://lh4.googleusercontent.com/85ijnpfrcZ43HLuPIMlHE7c8e9KNH3t0_wkijN8E89mG1JEsWv1O5nOTzZwf88g2-lncBo8eAZF4SCw=w1413-h698)
1. You should get an info at the bottom about the wizard automatically configuring things.  If you didn't check the name of the folder the project is actually residing in
1. Press finish to load the project

# Resolving Errors
The project is probably already showing an error.  That's OK
1. Right-click on the project and hover over "Build Path" and choose "Add Libraries"  
![Adding Libraries](https://lh4.googleusercontent.com/31nb8CBqSlvvXvAKaj2csVrjN_LxTiYhshaubl70z_rzWuOduNbgE5lTs_GG1UHyVILSCu_PZ4iOBM4=w1413-h698)  
1. In the pop-up menu select "JUnit", press next, select "JUnit4", and press finish
1. That will add the JUnit testing library to the project
1. Next in the Package Explorer open the "(default Package)" and right-click on "Autonomus_Rover_Code_Template.java"
1. Go back to "Build Path" but this time click "Exclude"
1. Do the same thing for both the "docs" and "lib" packages
1. "lib" should now appear as a folder instead of a package.  Open it.
1. Go through and add all the ".jar" files to the build path using the same right-click menu you have been using.  Except RXTXcomm.jar, you don't need that one.

# Running the Project
1. Click the big green play button ![Run](https://lh3.googleusercontent.com/5DpjHoM5mctNzZKFQ7psvjhUlBRmeX6irHWgJGtLx_zV-hLlk_fWomunJb57diX4TIeer_ADRFC6BGg=w1413-h698) on the top of the page to run 
1. The little bug next to the play button ![Debug](https://lh6.googleusercontent.com/BqRktSxDasu4ZwWUIFhzgFHWWz2QWR4wIf-OcGexQ93nWXSPb2dNgUCSiltML1jO4u9pWUa7dD5ED1g=w1413-h698) can be used to step through the program between breakpoints
1. Breakpoints can be added by right-clicking to the left of the line numbers ![Brakpoint](https://lh5.googleusercontent.com/5_bhhNnbAILhoNnQCYYN8bPxlc3UjCrmvTGWlKKhMZL1bd0C0JCKRhFWwaty5zs1ftVk6hg5OrDqewc=w1413-h698)