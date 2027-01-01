# Heavy Machinery Macropad (v1.0)
I am building a heavy-machinery style macropad for my daily coding and PC workflow. I want it to look like from heavy machinery. It will have mechanical toggle switch, an analog needle gauge, LEDs for indicating status, buttons, and a big red emergency stop button, all in a yellow enclosure.

> Work in progress, right now I am working on the code for the Raspberry Pi Pico
## PCB Preview

![PCB 3D ISO View](docs/pcb-3d-iso.png)
> Note: No pin headers shown on the PCB render are used. Wires are soldered directly to the PCB.

## Wiring Diagram

![Wiring Diagram](docs/wiring-diagram.png)

## Case Preview

![Case 3D ISO View](docs/case-3d-iso.png)

![Case 3D Render View](docs/case-3d-render.png)

## Hardware Overview
- Controller: Raspberry Pi Pico
- Controls & Indicators: MTS-202, Gateron KS9 Blue, Lorlin CK 4-pole 3-way, status LEDs, and analog needle gauge
- PCB (v1.0): 2-layer board (`F.Cu` / `B.Cu`) with a `GND` ground plane on `B.Cu`, designed in KiCad

## Repository Structure

- KiCad Source Files: (`pcb/`)
- Documentation & Renders: (`docs/`)
- Gerber and drill files for PCB fabrication: (`gerbers/`)
- CAD & 3D Printing files: source files (`cad/`) and printable parts (`stl/`)

## Author
Designed by **Franciszek Glab**
