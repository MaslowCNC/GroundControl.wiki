**[MaslowCNC](https://github.com/MaslowCNC) Wiki:** [Electronics](https://github.com/MaslowCNC/Electronics/wiki) | [Firmware](https://github.com/MaslowCNC/Firmware/wiki) | [Mechanics](https://github.com/MaslowCNC/Mechanics/wiki) | **[Software](https://github.com/MaslowCNC/GroundControl/wiki)** | [Community Garden](http://maslowcommunitygarden.org/howdoesthegardenwork.html)

**Important note: the Maslow community is slowly migrating the wiki to the [Maslow Forums](https://forums.maslowcnc.com/c/wiki).  For the time being there may be information on this wiki which has not been ported and there may be newer information on that wiki that will never make it here.  Sorry for the inconvenience.  You can help by identifying missing information and copying it to the forums.**


# Welcome to the Software wiki!
 
This is a place meant to serve as a repository for information about the PC side software of the Maslow CNC. The forums provide a good place to chat and swap ideas, but as the conversation moves on information can be lost. The role of the wiki is to provide a place to preserve information which can be of use to future CNC builders.

---
## Ground Control (GC): 
  Ground Control is written in the Python programing language. Python is a programing language which runs on most computing platforms which means it's possible to run Ground Control on almost any hardware. For the most common operating systems like Mac and Windows compiled binaries are provided to make setting up your machine easier. You can always find the latest version of Ground Control on the [releases page](https://github.com/MaslowCNC/GroundControl/releases).
  
* [Ground Control Users Guide](https://github.com/MaslowCNC/GroundControl/wiki/Ground-Control-Users-Guide)
### GC Installation Guides:
* [Android (currently not working)](https://github.com/MaslowCNC/GroundControl/wiki/Android)
* [Raspberry Pi](https://github.com/MaslowCNC/GroundControl/wiki/Raspberry-Pi)
* [All other Linux](https://github.com/MaslowCNC/GroundControl/wiki/Linux)
* [MacOS](https://github.com/MaslowCNC/GroundControl/wiki/Mac)
* [iOS]
* [Windows](https://github.com/MaslowCNC/GroundControl/wiki/Windows)

### GC on slow machines:
If you have a slow machine and you notice that some of the dialog boxes in ground control don't dismiss when you click close, then you might try decreasing the animation frame rate in Kivy by editing

~/.kivy/config.ini
```
[graphics]
maxfps=10
```

The default setting is 60.  I don't notice much difference other than things work

---
## Computer Aided Design (CAD)
* [List of CAD programs](https://github.com/MaslowCNC/GroundControl/wiki/CAD-(Computer-Aided-Design)-software-packages)
* [Autodesk Fusion360](https://github.com/MaslowCNC/GroundControl/wiki/Fusion360-with-MaslowCNC)
* [Easel]
* [SketchUp]
* [Q-CAD]

Interesting 3rd Party Example [Project Websites](https://github.com/MaslowCNC/CommunityGarden/wiki/3rd-Party-CNC-Project-Sites)
 
## Computer Aided Machining (CAM)
* [G Code and MaslowCNC](https://github.com/MaslowCNC/GroundControl/wiki/G-Code-and-MaslowCNC)
* [List of CAM programs](https://github.com/MaslowCNC/GroundControl/wiki/CAM-(G-code-generation)-programs)
* [Autodesk Fusion360](https://github.com/MaslowCNC/GroundControl/wiki/Fusion360-with-MaslowCNC)
* [Easel](http://easel.inventables.com/users/sign_in)
* [JSCut](http://jscut.org/)
* [Heeks CAD](https://sites.google.com/site/heekscad/)
* [MakerCam](https://github.com/MaslowCNC/GroundControl/wiki/MakerCAM)
* [PyCAM](http://pycam.sourceforge.net/)
* [VCarve/Aspire](https://www.vectric.com/index.html)