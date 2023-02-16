# **For End Users:**
The YSUTag should be relatively simple to program. You will require a few items before you get started.

* TI Launchpad with JTAG debugger _(with the TI debugging Micro-USB cable)_
* YSU SensorTag PCB
* 10 pin JTAG Cable
* GitHub Desktop _(or through the terminal if you prefer)_
* TI Flash Programmer

## Step 1
Install all of the appropriate software onto your PC. Open GitHub Desktop and navigate to "ADD" 

![image](https://user-images.githubusercontent.com/103772579/218122608-e8d93dc6-2b3e-4d7d-a073-9e2d21a9a2b7.png)

Select **Clone Repository** and then select **URL** in the GUI.

![image](https://user-images.githubusercontent.com/103772579/218122878-6a2981b3-5038-400d-8d06-744c97b6797c.png)

Paste the URL of the Main Branch of the repository into the prompt. You should see the repository appear in the side bar. Fetch the main branch and you files should download accordingly. 

_Note: Files default to the GitHub folder in the user's Document directory, you can change this if you wish_

**At this point, you should have successfully cloned the repository and be able to view the files in the \Documents\GitHub\YSU_SensorTag2_public directory.**

## Step 2

At this point you need to configure the hardware to flash the firmware to the board. Remove all of the jumpers connecting the debugger to the Launchpad's SOC and connect the JTAG cable as shown below.

## Step 3

# For developers

The YSUTag should be relatively simple to start working with. You will require a few items before you get started.

* TI Launchpad with JTAG debugger _(with the TI debugging Micro-USB cable)_
* YSU SensorTag PCB
* 10 pin JTAG Cable
* GitHub Desktop _(or through the terminal if you prefer)
* Code Composer Studio
* TI SDK 6.30.1 (this will not be the latest version)

## Step 1

Follow the instructions as given above to clone the repository on your PC.

## Step 2

Install TI's Code Composer Studio and the appropriate SDK. This will take some time for it to install.

## Step 3 

To import the project

