Ground Control uses [Kivy](https://kivy.org/#home) to create cross platform executable's using Python. This page explains how to create those artifacts for the Ground Control code base.

## Windows 10

TODO

## Windows 10 Tablet

TODO

## OS X 10.10, 10.12

TODO

## Raspberry Pi

TODO

## Android

### Instructions to create an Android APK

Download [Buildozer VM](https://kivy.org/#download), run in [VirtualBox](https://www.virtualbox.org/wiki/Downloads), VM password is "kivy".

Upgrade Buildozer:

    $ sudo pip install --upgrade buildozer

Download [Ground Control ZIP](https://github.com/MaslowCNC/GroundControl), extract, and change to directory

    $ cd ~/Downloads/GroundControl-master 

Add version to main.py (right above if name=='main' appears to work): 

     version = "0.83"

Initialize Buildozer: 

    $ buildozer init

Modify buildozer.spec: 

    title = Ground Control 
    package.name = groundcontrol 
    package.domain = com.github.maslowcnc 
    requirements = pyserial,kivy 
    android.p4a_whitelist = lib-dynload/termios.so

Build APK: 

    $ buildozer -v android debug

APK will be in 'bin' directory, load onto Android device

References: 
 * [Buildozer Quick Start](https://buildozer.readthedocs.io/en/latest/quickstart.html)