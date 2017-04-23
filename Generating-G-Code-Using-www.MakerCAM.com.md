##  How To Generate Gcode from a .svg File Using www.MakerCAM.com (in progress)

The G-Code files that Ground Control opens are an industry standard which has been around since the beginning of CNC technology. This means that there are thousands of different programs which can save g-code files. The one we're going to talk about here is a [website](www.MakerCAM.com). MakerCAM is a good place to get started generating gcode because it's online meaning you don't have to install anything to use it, and it's relatively simple. You may find that you quickly want a CAM program with more features, you can find a list of such programs [here](https://github.com/MaslowCNC/GroundControl/wiki/CAM-(G-code-generation)-programs).

### Step 1: Open MakerCAM

Navigate to [www.MakerCAM.com](www.MakerCAM.com) in your browser.

{navigate to makerCAM picture}

### Step 2: Open a file

Open a .svg file file by clicking **File -> Open SVG File** in MakerCAM. For this demonstration we're going to be using the .svg files of Maslow itself which you can download [here](https://github.com/MaslowCNC/Mechanics/blob/master/SVG%20Files/AllPartsSVG.zip). Be sure to extract the files from the zipped folder before opening one. 

Note: MakerCAM can only work with .svg files which are a common graphic design file type. To use other file types either convert them to .svg, or use a different CAM program which can open the file type you would like to use.

{picture of opening file}

### Step 3: Make sure the part looks right

Take a look at the part that is opened and make sure it looks right. What is shown on the screen is the part exactly as Maslow will cut it. For this demonstration we're going to be using the file AngleBrace4.svg

{Picture of angle brace 3 open}

### Step 4: Position the file