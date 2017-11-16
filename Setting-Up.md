# Installing Android Studio
Follow the instructions in section 3 of https://drive.google.com/file/d/0B4fu4HmFQygoc2tSRjRZY1VPMzg/view making sure that you:
* Install the Latest Windows x64 JDK (section 3.1)
* Install Android 6.0 SDK (section 3.10)
* Install the 23.0.3 SDK Tools (section 3.11)

Don't Follow the instructions in section 4, those instructions do not use Git

# Installing Git
* Install TortoiseGit https://tortoisegit.org/download/
* Install Git for windows https://git-for-windows.github.io/ 
* Open a CMD.EXE window and type the following
    `git config --global http.sslVerify false` *you will need this to get through the school wifi*


# Cloning the BaCoNeers FGC git repository with TortoiseGit
Choose the directory where you want to build the project from. Don't use a GoogleDrive or One Drive for this, use a local disk. 
* Navigate to the directory in Windows Explorer (Win+E) 
* right-click and select "Git-Clone..."
* Enter https://github.com/BaCoNeers/fgc_ftc_app.git and click OK
After it has finished you should see a directory called fgc_ftc_app with a green tick overlay. The green tick indicates that the git project has no uncommitted changes.

# Importing the project into AndroidStudio
* From Android Studio choose File|New|Import Project...
* Select the folder you created above with TortoiseGit

*If Android Studio ever asks you to upgrade to Gradle 3.3 - Do it, but then disable Instant Run in File|Settings|Build, Execution, Deployment|Instant Run.*


# Wireless connection to the robot controller
These instruction have been summarised from [here](https://blog.jcole.us/2017/04/13/wireless-programming-for-ftc-robots)

## First time setup
* File|Settings|Tools|External Tools