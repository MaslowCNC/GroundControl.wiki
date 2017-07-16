**[MaslowCNC](https://github.com/MaslowCNC) Wiki:** [Electronics](https://github.com/MaslowCNC/Electronics/wiki) | [Firmware](https://github.com/MaslowCNC/Firmware/wiki) | [Mechanics](https://github.com/MaslowCNC/Mechanics/wiki) | **[Software](https://github.com/MaslowCNC/GroundControl/wiki)** | [Community Garden](https://github.com/MaslowCNC/CommunityGarden/wiki)

Note: This page was created in the mistaken belief that there wasn't one.  The original installation pages (one for each operating system) are better.  [GroundControl wiki home](https://github.com/MaslowCNC/GroundControl/wiki)

A computer with internet access is recommended for these next steps.

Step 1: Install Python 2.7 <https://www.python.org/download/releases/2.7/>

Step 2: Confirm your python version.  Open the command prompt and type: 

`python --version`

You should then see something similar to this:

`Python 2.7.11`

Note: For Windows users press your Windows key, type cmd and hit enter. Then type 

`cd c:\python27`

and hit enter (this should be the default python27 install location). Then use the command shown above. Else, you can python to PATH. You can find out more information about that here: http://superuser.com/questions/143119/how-to-add-python-to-the-windows-path

Step 3: Next, you need to install Kivy and Pyserial. Fortunately, python comes with a built in
package manager which will install both of them for you. The python package manager is 
called pip.

The details below will work well for Windows users.  Here are instructions for [Linux](./README_LINUX.md)

Step 3a: ###Installing pyserial

To install pyserial, type:

`>python -m pip install pyserial`

and let pip do it's magic.

Step 3b: ###Installing Kivy

Installing Kivy is a little more complicated. First, check to make sure your version of
pip is up to date by running:

`>python -m pip install --upgrade pip wheel setuptools`

Then install dependencies by running:
`python -m pip install docutils pygments pypiwin32 kivy.deps.sdl2 kivy.deps.glew`

and finally install Kivy by running:

`python -m pip install kivy`

Step 4: Download Ground Control from [https://github.com/MaslowCNC/GroundControl](https://github.com/MaslowCNC/GroundControl).  Look for the "Clone or Download" button, and select "Download ZIP" from the bottom of the dialog.

Step 5: Extract the files from the downloaded zip file.

Step 6: To Run Ground Control

Ground Control can be run from the command line using the command 

`>python main.py`

run from within the folder where main.py is located.

If you are looking for a binary version of the software, check the releases on this page
or visit our website at www.maslowcnc.com. As of this writing, no binaries or installers
for the newest version of Ground Control are available because the software is still 
evolving so rapidly.

If you have any questions or issues with this process please get in touch through
the forums at http://www.maslowcnc.com/forums/#!/dev . If you had any issues which you
were able to resolve, please consider editing this wiki to correct the parts which
were unclear.
