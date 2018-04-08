**[MaslowCNC](https://github.com/MaslowCNC) Wiki:** [Electronics](https://github.com/MaslowCNC/Electronics/wiki) | [Firmware](https://github.com/MaslowCNC/Firmware/wiki) | [Mechanics](https://github.com/MaslowCNC/Mechanics/wiki) | **[Software](https://github.com/MaslowCNC/GroundControl/wiki)** | [Community Garden](https://github.com/MaslowCNC/CommunityGarden/wiki)


# Mac

## How to download and run the packaged version of Ground Control

### Step 1: Download Ground Control
Download the latest version of Ground Control for Mac from the [releases page](https://github.com/MaslowCNC/GroundControl/releases). Use the .dmg file.
![Download Package](https://github.com/MaslowCNC/GroundControl/blob/master/Documentation/Download%20Mac.png)

### Step 2: Install Ground Control
Install Ground Control by moving it into your applications folder. 
![Move into applications folder](https://github.com/MaslowCNC/GroundControl/blob/master/Documentation/Move%20Into%20Applications.png)

### Step 3: Launch Ground Control
Launch Ground Control by right clicking the icon in your applications folder and selecting "Open". You can also launch Ground Control by double clicking the icon, but you may see a security warning which won't let you run the program.
![launch mac](https://github.com/MaslowCNC/GroundControl/blob/master/Documentation/Launch%20Ground%20Control.png)

### Step 4: Connect to Maslow

The first time you open Ground Control you will need to tell it how to connect to your machine. Click **Actions** in the top left corner of the screen, click the **Ports** drop down to select the same port you chose when uploading the firmware, then press **Connect**. Your choice will be remembered so you do not need to do this step again.

![choose a port](https://raw.githubusercontent.com/MaslowCNC/GroundControl/master/Documentation/Choose%20Port.png)

You do not need to do any more steps to use Ground Control to control your machine. If you want to work on actively developing and improving Ground Control you can follow the steps below to run it from the source code.





---





## Install and run Ground Control from the source (for Development) 

### Step 1: Install Homebrew 
Install Homebrew by the command `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"` in the command prompt.

### Step 2: Install Kivy Dependancies
Install Kivy dependencies by running the command `brew install sdl2 sdl2_image sdl2_ttf sdl2_mixer gstreamer` from the command prompt

### Step 3: Install Cython
Install Cython with the command `pip install -I Cython==0.23`

### Step 4: Install Kivy 
Install Kivy with the command `USE_OSX_FRAMEWORKS=0 pip install kivy`

### Step 5: Install PySerial
Install PySerial with the command `pip install pyserial`

### Step 6: Download Ground Control
Download the latest version of the Ground Control source code from [https://github.com/MaslowCNC/GroundControl](https://github.com/MaslowCNC/GroundControl) using the **"Clone or download"** button on in the upper right of the screen.
![Download Source](https://github.com/MaslowCNC/GroundControl/blob/master/Documentation/Download%20Source.jpg)

### Step 7: Launch Ground Control
Launch Ground Control using the command `python main.py` from within the Ground Control folder which contains the file main.py

### Note: Possible Window Resize Error
If the window doesn't repaint after being resized then it's possible you have pygame installed and being used as the Kivy Window Provider instead of SDL2 - you will see _"...[Window] Provider: pygame"_ in the startup messages. Fix is to run:  
`pip uninstall kivy`  
`pip uninstall pygame`  
`USE_OSX_FRAMEWORKS=0 pip install --no-cache-dir kivy`  

 