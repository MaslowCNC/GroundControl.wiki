**[MaslowCNC](https://github.com/MaslowCNC) Wiki:** [Electronics](https://github.com/MaslowCNC/Electronics/wiki) | [Firmware](https://github.com/MaslowCNC/Firmware/wiki) | [Mechanics](https://github.com/MaslowCNC/Mechanics/wiki) | **[Software](https://github.com/MaslowCNC/GroundControl/wiki)** | [Community Garden](https://github.com/MaslowCNC/CommunityGarden/wiki)


## [Unofficial Fusion360 MaslowCNC Parts File](https://github.com/MaslowCNC/Mechanics/blob/master/Fusion360%20Parts%20Layout.md)

### Includes:
* Parts Sketch, suitable for cutting all parts from a single piece of plywood.
* Seperate 'extrusions' for each part
* Simple component paths: The bare minimum to make the shapes and cuts necessary for the MaslowCNC parts.
* Advanced component paths: All part paths, pockets for the sled mounting bolts, the Rigid router's own plastic sled, engraved angle braces.

### To be added:
* Optimal machine settings (feeds and speeds) for all paths.
* Roundover cuts for the 'Advanced Sled', using a V-bit
* Full 3D model of an assembled MaslowCNC

---
## Fusion360 Customizations/Scripts/Add-Ons:

### To be Added:
   * MaslowCNC's custom router bit Tool Definitions for Fusion360
   * Tested router bits Tool Definitions For Fusion360
   * Custom Post Processor
   * Optimized 2D Contour machining template
   * Optimized 2D Pocket machining template

### Alternative GRBL Post Processor

[Github: GRBL-Post-Processor](https://github.com/Strooom/GRBL-Post-Processor)
This purports to be a more accurate Post Processor for GRBL than the one included with Fusion360 

### Dogbone
  
[Github: Dogbone](https://github.com/caseycrogers/Dogbone)
  
This scripting Add-In will automate the creation of Dogbone fillets on interior corners, allowing easier parts assembly and preventing cracks common on these angles due to natural expansion and contraction. Dogbone fillets are widely recommended on all CNC machined plywood interior angles < 90 deg. 

### Part Nester
  
[Github: NESTER](https://github.com/tapnair/NESTER)
  
This Scripting Add-In helps optimize the layout of parts from any model on a single plane (the work surface) for machining, allowing you to more easily use the 3D modeling in Fusion360 to display both your completed design, and your machining layout as separate views. 