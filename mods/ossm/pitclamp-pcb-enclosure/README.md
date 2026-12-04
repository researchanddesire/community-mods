# Upper PitClamp with PCB Enclosure

<img src="img/pitclamp-enclosure.png" width="360" alt="CAD views of the upper PitClamp's integrated PCB enclosure with heart-and-gear ring artwork, beside its removable controls cover.">

This prototype combines the motor clamp and motherboard enclosure on the moving arm of an OSSM stand. The removable cover has printed reset/AUX buttons and I/O symbols oriented for the folded stand view. The opposite face carries a pink heart, cyan open-hardware gear and segmented rings on black.

[Bambu 3MF](https://raw.githubusercontent.com/researchanddesire/OSSM/d544efafa747c13ea45b08b646c4e6047c1dd07f/hardware/cad/stand/pitclamp-enclosure/print/pitclamp-enclosure-bambu-p2s-0p6.3mf) · [FreeCAD](https://raw.githubusercontent.com/researchanddesire/OSSM/d544efafa747c13ea45b08b646c4e6047c1dd07f/hardware/cad/stand/pitclamp-enclosure/pitclamp-enclosure.FCStd) · [Source and assembly notes](https://github.com/researchanddesire/OSSM/tree/d544efafa747c13ea45b08b646c4e6047c1dd07f/hardware/cad/stand/pitclamp-enclosure)

- P2S project: 0.6 mm High Flow nozzle, 0.2 mm layers; map the four colors to your AMS.
- Print the decorated faces down. Review body supports; preserve the cover's 0.2 mm bridge layers.
- Uses an M6 × 25 hinge screw and M6 nut. Check PCB, cables and button travel before use; physical fit and loaded strength remain untested.

R+D enclosure development based on armpitMFG's PitClamp Mini, with [Lucy Chapar's motherboard-cover controls](../ossm-rs485-pcb-cover/) and OSHWA artwork. [CERN-OHL-S-2.0](https://github.com/researchanddesire/OSSM/blob/d544efafa747c13ea45b08b646c4e6047c1dd07f/LICENSES/CERN-OHL-S-2.0.txt).
