# What is here?
A no nonsense quick reference for operating the Evora camera through the Evora graphical user interface (GUI).  The contents of this guide are presented in order for first timers getting startedm or a more experienced user needing help can quickly skip to their instructions of interest. **I assume you have at least opened the GUI.**

# Contents

## File Menu
A simple drop down menu to click through.
### Set Binning
There are two option to choose from.
* **1x1** - Readout a full image.
* **2x2 (Default)** - Readout an image combining 4 pixels to one; effectively 4 times smaller.
### Set Readout Speed
The larger the frequency the smaller the readout time.  Also, the time it takes for a readout depends on the binning type.
* **0.05 MHz (Default)** - This is the ideal read time that will maximize SNR (2x2: ~6 s, 1x1: ~23 s)
* **1.0 MHz** - Faster read time; will lose SNR (2x2: ~0.4 s, 1x1: ~1.5 s)
* **3.0 MHz** - Even faster read time; will lose the most SNR (2x2: ~0.2 s, 1x1: ~0.6 s)
* **5.0 MHz** - Super fast read out; **don't even use for science**.  As in the camera's user specification this readout time is not for science. (2x2: ~0.1 s, 1x1: ~0.3 s)

## Camera Menu
A simple drop down menu to click through.  Controls the connections to the camera.
* **Connect** - Connects and initializes the camera if need be (initialization take a moment).  Once connected to the camera the GUI will open up the *Exposure Controls* and *Temperature Controls*.
* **Disconnect** - Disconnects from the camera, and can be easily reconnected using the *Connect* feature.  **This does not shutdown the server** (ie the camera will continue to be on and ready). Use this if you don't want to completely shutdown the camera but comeback at a later time (e.g. warm the camera and come back the next day).
* **Shutdown** - This runs the full shutdown of the camera.  **Be sure to have warmed to above 0 C before shutdown**.  Any reconnects will need to initialize the camera again.

## Filter Menu
A simple drop down menu to click through. Controls the connection to the filter wheel.
* **Connect** - Connects to the filter wheel and opens up the *Filter Controls*.  **Always *Home* after connecting unless you are sure it is in the filter you want.**
* **Disconnect** - When done with the filter wheel disconnect using this.
* **Browse** - **Only use on permission from Chris Laws!!**.  This is used to search for a list when switching filter wheel, and subsequently a different filter set.  The list should include wheel position and the filter name formatted as a *.csv* file.  An example follows:
```
position,filter
0,Ha
1,B
2,V
3,g
4,r
5,i
```

## View Menu
A simple drop down menu to click through.
* **View** - Opens up the image viewing window.  This will be automatically opened as images come in.  See ??? for more about the image viewing window.

## Help Menu
A simple drop down menu to click through.
* **Help** - Opens a web browser to the MRO Google Site to the Evora page.

# Imaging Tab
## Temperature Controls
This handles cooling and warming of the camera's sensor.  Should be connected to the camera before you can use these.
### Set Temperature
When the temperature has been set it is safe to disconnect from it but **not to shutdown**.  Make sure you understand the difference.
* **Type in temperature** - Use the text box to specify a temperature between -10 and -100; for normal camera usage set this to *-82*.  Note: -82 is the minimum to reduce the dark current, **and** you won't get to -100 without LN2.
* **Cool** - With the desired temperature entered, use this to "finalize" set the camera temperature.

### Warm Camera
* **Warm** - Turn off the camera's cooler thus warming the camera. Wait until above 0 C before using the *Shutdown* option in the *Camera* menu.

### Filter Controls

# Scripting Tab
This is still under work.

# Log Tab
