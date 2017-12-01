**[MaslowCNC](https://github.com/MaslowCNC) Wiki:** [Electronics](https://github.com/MaslowCNC/Electronics/wiki) | [Firmware](https://github.com/MaslowCNC/Firmware/wiki) | [Mechanics](https://github.com/MaslowCNC/Mechanics/wiki) | **[Software](https://github.com/MaslowCNC/GroundControl/wiki)** | [Community Garden](https://github.com/MaslowCNC/CommunityGarden/wiki)


# Linux

## How to install Ground Control from the source
Note, this method does not work well for Raspberry Pi. See the Raspberry Pi instructions [here](https://github.com/MaslowCNC/GroundControl/wiki/Raspberry-Pi).

### Step 1: Install Kivy
Install Kivy using by folowing the instructions found at [https://kivy.org/docs/installation/installation-linux.html](https://kivy.org/docs/installation/installation-linux.html)

_NOTE: at this time Ground Control does **not** support Python3, so use Python2 instead_

### Step 2: Install PySerial
Install the PySerial package by running the command `pip install pyserial`

On Debian/Ubuntu distros you may be able to install pySerial using `sudo apt-get install python-serial`

### Step 3: Download the Source Code
Download a copy of the Ground Control source code from [https://github.com/MaslowCNC/GroundControl](https://github.com/MaslowCNC/GroundControl) using the **"clone or download"** button on the right side.
![Download Source](https://github.com/MaslowCNC/GroundControl/blob/master/Documentation/Download%20Source.JPG)
### Step 4: Launch Ground Control
Launch Ground Control by using the command `python main.py` from within the folder 

