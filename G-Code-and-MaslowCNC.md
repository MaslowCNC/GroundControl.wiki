**[MaslowCNC](https://github.com/MaslowCNC) Wiki:** [Electronics](https://github.com/MaslowCNC/Electronics/wiki) | [Firmware](https://github.com/MaslowCNC/Firmware/wiki)
| [Mechanics](https://github.com/MaslowCNC/Mechanics/wiki) | **[Software](https://github.com/MaslowCNC/GroundControl/wiki)** | [Community Garden](https://github.com/MaslowCNC/CommunityGarden/wiki)

  G Code is the 'language of CNC' machines, providing the instructions for machine movement. MaslowCNC is considered a '3 Axis' CNC machine, being able to mill in 3 dimensions, but G Code can be used to control much more complicated machines, and has an instruction set much wider than that which MaslowCNC requires or understands. This page attempts to set out some guidelines and instruction for understanding G Code in relation to MaslowCNC, and G Code in general for the better operation of MaslowCNC.
  
---
### MaslowCNC recognized G Code instructions.
* [MaslowCNC Instruction Set]

---
### grbl

  From the grbl wiki:
>   "Grbl is a free, open source, high performance software for controlling the motion of machines that move, that make things, or that make things move, and will run on a straight Arduino. If the maker movement was an industry, Grbl would be the industry standard.
>   
>   Most open source 3D printers have Grbl in their hearts. It has been adapted for use in hundreds of projects including laser cutters, automatic hand writers, hole drillers, graffiti painters and oddball drawing machines. Due to its performance, simplicity and frugal hardware requirements Grbl has grown into a little open source phenomenon."
  
  MaslowCNC is API compatible with grbl, a commonly used cnc firmware and can receive G Code sent via many applications, not exclusively via MaslowCNC's Ground Control application.
 
* [GRBL Wiki](https://github.com/gnea/grbl/wiki)

---
### G Code Links
  
* [G Code Wikipedia](https://en.wikipedia.org/wiki/G-code)
* [G Code Quick Reference](http://linuxcnc.org/docs/html/gcode.html)
* [G Code Visualizer](https://nraynaud.github.io/webgcode/)

---