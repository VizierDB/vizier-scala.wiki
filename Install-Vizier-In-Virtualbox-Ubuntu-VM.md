# Vizier Installation Guide for Windows 10
_by Kevin Lin &amp; Calvin Kyi_
# Table of Contents

- [Introduction](#introduction)
- [Downloads](#downloads)
- [Setting up the Virtual Machine](#setting-up-the-virtual-machine)
    * [Virtual Machine Performance and Shared Folder Settings](#virtual-machine-performance-and-shared-folder-settings)
        + [Performance Settings](#performance-settings)
        + [Setting the Ubuntu TSL Virtual Optical Disk File](#setting-the-ubuntu-tsl-virtual-optical-disk-file)
        + [Shared Folder Settings](#shared-folder-settings)
- [Running the Virtual Machine](#running-the-virtual-machine)
    * [Installing Ubuntu Linux](#installing-ubuntu-linux)
    * [Navigating Linux&#39;s Filesystem with Terminal and Setting Up Working Directory](#navigating-linuxs-filesystem-with-terminal-and-setting-up-working-directory)
        + [Terminal](#terminal)
        + [Choosing a Working Directory](#choosing-a-working-directory)
- [Linux Terminal Installations](#linux-terminal-installations)
    * [Updating Ubuntu Packages and Removing Packages](#updating-ubuntu-packages-and-removing-packages)
    * [Installing Guest Additions](#installing-guest-additions)
    * [Installing pip3](#installing-pip3)
    * [Installing python3](#installing-python3)
- [Installing Vizier](#running-vizier)
- [Other Tips](#other-tips)
- [Credits](#credits)
- [References](#references)
    * [Module References](#module-references)

# Introduction

Getting [Vizier](https://vizierdb.info/) up and running is no trivial matter that can eat up weeks of development time especially for anyone with not much technical experience. The purpose of this document is to provide at least one detailed and organized guide to installing Vizier with the least amount of frustration as possible. The only disadvantage to following this guide is that you may be performing extra steps compared to doing things on your own.

For the most simpliest method I know at the moment for getting Vizier ready, you must not skip any step detailed here. Please read the instructions carefully and if your errors/issues are extremely off from the potential errors pointed out the step in question, contact the TA(s) and/or instructor as soon as possible.

In the next section, we will begin the pre-requisite downloads that are vital for this method to run smoothly.

# Downloads
_Note: You may have problems with this method if you have Linux on Windows already because it may make Oracle VM VirtualBox unable to find your virtual machine._

You should download or update to the most updated version of:
- [Oracle VM VirtualBox](https://www.virtualbox.org/)
- [Ubuntu LTS (Long Term Support)](https://ubuntu.com/download/desktop)

_Please make sure you have at least 10 GB of disk space and 8 GB of RAM for the virtual machine to run smoothly._

**For this guide we will be using Oracle VM VirtualBox Version 6.0.18r136238 and Ubuntu 18.04.4 LTS.**

# Setting up the Virtual Machine

Once you have downloaded Oracle VM VirtualBox and Ubuntu LTS, install Oracle VM VirtualBox (I will shorten this to VirtualBox from now on) by running the `.exe` file you downloaded. After completing the installation, open VirtualBox and navigate to the Machine tab at the top.

![](https://github.com/atrirudra/cse410Spr20Project/raw/master/docs/vizierInstallImages/newMachine.png)

Click on New and fillout the form fields accordingly:

![](https://github.com/atrirudra/cse410Spr20Project/raw/master/docs/vizierInstallImages/nameMachine.png)

_This step&#39;s purpose is to create a new virtual machine. It does not matter what you name the virtual machine. We will be proceeding with Linux and Ubuntu (if your system is 32-bit then please make sure your version of Ubuntu is set to 32-bit). Set your memory size to at least 2048 MB – in this picture I set it to 4096 MB in the event my virtual machine needs it to run smoothly during development._

After filling out the fields, click Create at the bottom and then click Create once more on the next dialog box.

Next, we will go through our new virtual machine&#39;s settings to make sure it can run smoothly and so we have the ability to move files between Windows and the Linux operating systems (this is to allow coders to move their saved work to their actual filesystem if they need to).

## Virtual Machine Performance and Shared Folder Settings

Right click on your virtual machine and click Settings

![](https://github.com/atrirudra/cse410Spr20Project/raw/master/docs/vizierInstallImages/settings.png)

### Performance Settings

_It is possible to not have to increase the performance settings to have the virtual machine run smoothly._

Next, make sure your settings are set to the fields in these following screenshots:

![](https://github.com/atrirudra/cse410Spr20Project/raw/master/docs/vizierInstallImages/advancedSettings.png)

These settings are for shared clipboard and drag and drop features that are helpful when using virtual machines.

![](https://github.com/atrirudra/cse410Spr20Project/raw/master/docs/vizierInstallImages/processorSettings.png)

Here, you want to have at least 2 CPUs for the processor.

![](https://github.com/atrirudra/cse410Spr20Project/raw/master/docs/vizierInstallImages/displaySettings.png)

And you also want to have enough video memory allocated for a smooth visual experience.

### Setting the Ubuntu TSL Virtual Optical Disk File

_At the bottom there is a blue diamond with a green plus symbol you can click to add a new IDE Controller if your default storage device settings are not the same as the image below._

Click the blue disk icon on the right and Set the Controller: IDE to the Ubuntu TSL `.iso` file we downloaded via Choose Virtual Optical Disk File (This step is just navigating to the file we downloaded)

![](https://github.com/atrirudra/cse410Spr20Project/raw/master/docs/vizierInstallImages/storageSettings1.png)

The result after setting the controller:

![](https://github.com/atrirudra/cse410Spr20Project/raw/master/docs/vizierInstallImages/storageSettings2.png)

### Shared Folder Settings

Click the blue folder with the green plus icon on this screen to add a shared folder

![](https://github.com/atrirudra/cse410Spr20Project/raw/master/docs/vizierInstallImages/sfSettings1.png)

Click the drop down menu arrow on the right side of the Folder Path field and select Other in order to choose the folder in your Windows&#39;s filesystem to be the folder that is shared between your Windows and Linux operating system. Make sure to check only Auto-mount.

![](https://github.com/atrirudra/cse410Spr20Project/raw/master/docs/vizierInstallImages/sfSettings2.png)

After completing the above step, click OK and OK to close out the settings window.

Next, we will begin the process of running the virtual machine and go over concerns and errors you may face in the rest of this process.

# Running the Virtual Machine

When I was going through this process I had really bad, slow, and unstable internet, so I cannot say for certain that you will experience the same thing as I did. As a precaution, if any part of running the virtual machine or installing process within the Linux environment inside the virtual machine does not seem to be progressing along or is very slow, **do not panic and close anything or abort commands unless told otherwise. Doing so may completely force you to redo everything from scratch if you are unable to recover.**

## Installing Ubuntu Linux

Now, double left click the virtual machine in VirtualBox to start it. This will boot up Linux/Ubuntu for the first time and will take some time to setup. Once everything loads, you will be asked to go through the operating system installation setup. Please choose a hostname and a password that is simple because you will have to enter your password later on multiple times. Most of the other default settings should be correct. If you are given a warning about deleting the contents on the disk if you choose to proceed with the installation, click Yes.

## Navigating Linux&#39;s Filesystem with Terminal and Setting Up Working Directory

This section discusses the introduction of navigating Linux&#39;s filesystem with Terminal **and setting up your working directory for Vizier.**

### Terminal

In order to navigate Linux&#39;s filesystem, you will need to use an application called Terminal which can be opened by right clicking the desktop and selecting Open Terminal

![](https://github.com/atrirudra/cse410Spr20Project/raw/master/docs/vizierInstallImages/terminal.png)

Please read through the navigation commands in [a guide on Linux](https://www.linux.com/training-tutorials/complete-beginners-guide-linux/) or ask TA(s) for help.

After completing the Installing Guest Additions section under Linux Terminal Installations, you will gain access to your shared folder, which will be located in `/media/sf_<folder name>`. Use this shared folder to take things out or put things in if need be. **Be sure to complete the Installing Guest Additions section if you want to make your life easier with the Shared Clipboard and Drag n&#39; Drop features. If you also plan on exporting files from Vizier, you will need a way to retrieve the files.**

### Choosing a Working Directory

A working directory is a term for a folder where the files you are working with are in. Personally, I recommend choosing a convenient place for your working directory as well as installing all the Terminal Installations later on in this folder. If you were to search how to install many of the things needed for Vizier, you may have things installed all over the place. That is why the main purpose of this guide is to keep you organized.

By default when you open your terminal, if you execute `ls` you will see a bunch of directories starting with Desktop and so on. 

![](https://github.com/atrirudra/cse410Spr20Project/raw/master/docs/vizierInstallImages/terminalFiles.png)

As you can see there is a vizier folder in this default directory (which we can navigate to from anywhere in Linux via the command `cd ~/` . I recommend doing something similar and having your working directory here in this convenient place.

Create the directory here by executing the command `mkdir vizier`

Congratulations! You have now reached the most complicated and longest part of the installation process. The next section will be broken up to many sections to account for the many things that need to be installed in order for Vizier to be able to be hosted properly.

# Linux Terminal Installations

In this section, we will install many things for Vizier to work so **please follow along carefully and do not skip a single section**. As a reminder, if you come across an error that is completely erroneous, please contact TA(s) and get help immediately. **Do not panic and close anything or abort commands unless told otherwise. Doing so may completely force you to redo everything from scratch if you are unable to recover.**

_If some of the `sudo apt install` commands do not work it may be because the `-y` flag is causing errors. If removing `-y` does not solve your issue, please get help immediately._

## Updating Ubuntu Packages and Removing Packages

In the event that something goes wrong with installing something in the future sections, you will have to perform the following commands to update what packages you can install:

```python
sudo apt update
sudo apt upgrade
```
If you need to remove a package:

`sudo apt remove thePackageName`

_For instance, `sudo apt remove curl`_

## Installing Guest Additions

Taken from [Tecmint's Guide to Installing VirtualBox Guest Additions in Ubuntu](https://www.tecmint.com/install-virtualbox-guest-additions-in-ubuntu/)

Perform the following commands in sequence:
```python
sudo apt update
sudo apt upgrade
sudo apt install build-essential dkms linux-headers-$(uname -r)
```
![](https://github.com/atrirudra/cse410Spr20Project/raw/master/docs/vizierInstallImages/guestadditions1.png)

![](https://github.com/atrirudra/cse410Spr20Project/raw/master/docs/vizierInstallImages/guestadditions2.png)

![](https://github.com/atrirudra/cse410Spr20Project/raw/master/docs/vizierInstallImages/guestadditions3.png)

## Installing pip3

Taken from [Linuxize's Guide to Installing pip on Ubuntu 18.04](https://linuxize.com/post/how-to-install-pip-on-ubuntu-18.04/)

Perform the following command (for repetition&#39;s sake I will no longer say this line):

`sudo apt install python-pip -y`

To verify if you install it succesfully:

`pip –version`

## Installing python3

Taken from [Python Documentation for Installing on Linux](https://docs.python-guide.org/starting/install3/linux/)

`python3 -V`

If the above command outputs Python 3.X.X, you most likely do not need to install or update python3 and you can move onto the next section. If not, perform the command below:

`sudo apt install python3 -y`

## Installing Vizier

Continue with the main guide to [installing Vizier](https://github.com/VizierDB/web-ui/wiki/Setting-up-a-Development-Environment).

# Other Tips

I recommend going into the settings of the Linux OS and turning the sleep mode for the display settings to Never so you do not have to re-login if you are idle for 5 minutes.

# Credits

Special thanks to Sanchit for providing the original set of instructions that allowed me to structure this guide. The hardest part about this installation were the errors that popped up during the final command in the Running Vizier section which lead to all of the Linux Terminal Installations section. Besides that, I had also tried doing this within Windows OS but I was not able to get pass an error before getting to the module installation phase.

# References

[https://www.virtualbox.org/](https://www.virtualbox.org/)

[https://ubuntu.com/download/desktop](https://ubuntu.com/download/desktop)

[https://www.tecmint.com/install-virtualbox-guest-additions-in-ubuntu/](https://www.tecmint.com/install-virtualbox-guest-additions-in-ubuntu/)

[https://linuxize.com/post/how-to-install-pip-on-ubuntu-18.04/](https://linuxize.com/post/how-to-install-pip-on-ubuntu-18.04/)

[https://docs.python-guide.org/starting/install3/linux/](https://docs.python-guide.org/starting/install3/linux/)

[https://www.techrepublic.com/article/how-to-install-sbt-on-ubuntu-for-scala-and-java-projects/](https://www.techrepublic.com/article/how-to-install-sbt-on-ubuntu-for-scala-and-java-projects/)

[https://linuxize.com/post/how-to-install-flask-on-ubuntu-18-04/](https://linuxize.com/post/how-to-install-flask-on-ubuntu-18-04/)

## Module References

[https://stackoverflow.com/questions/30535384/importerror-no-module-named-requests-after-installing-with-pip/44753569](https://stackoverflow.com/questions/30535384/importerror-no-module-named-requests-after-installing-with-pip/44753569)

[https://stackoverflow.com/questions/48714769/python-flask-cors-importerror-no-module-named-flask-cors-raspberry-pi](https://stackoverflow.com/questions/48714769/python-flask-cors-importerror-no-module-named-flask-cors-raspberry-pi)

[https://stackoverflow.com/questions/50868322/importerror-no-module-named-yaml/50868994](https://stackoverflow.com/questions/50868322/importerror-no-module-named-yaml/50868994)

[https://github.com/timgrossmann/InstaPy/issues/1174](https://github.com/timgrossmann/InstaPy/issues/1174)

[https://stackoverflow.com/questions/39962530/import-unicodecsv-fails-in-jupyter](https://stackoverflow.com/questions/39962530/import-unicodecsv-fails-in-jupyter)

[https://stackoverflow.com/questions/19479484/first-steps-with-celery-using-a-virtualenv](https://stackoverflow.com/questions/19479484/first-steps-with-celery-using-a-virtualenv)

[https://stackoverflow.com/questions/53941356/failed-to-import-docker-or-docker-py-no-module-named-docker](https://stackoverflow.com/questions/53941356/failed-to-import-docker-or-docker-py-no-module-named-docker)

[https://stackoverflow.com/questions/35856827/no-module-named-objects-bokeh](https://stackoverflow.com/questions/35856827/no-module-named-objects-bokeh)

[https://pypi.org/project/astor/](https://pypi.org/project/astor/)
