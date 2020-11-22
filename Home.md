# Welcome to the GalvoStep wiki!

For now, this will be the place, where the supported GCode commands and their syntax is documented. 
As soon as this project is out of the prototype phase, this may contain build instructions and part lists.

## Supported G-Code Commands
The supported commands are usually interchangable with the commands used by the [Marlin firmware](https://marlinfw.org/docs/gcode/G000-G001.html) (without the 3D-Printer-specific bits). The commands are case-sensitive! If the firmware comes across an unknown line, it will just skip it. All the units are in mm.

### G0 / G1 - Linear move
Syntax: "G[0/1] X[position] Y[position] F[feedrate in step/s]"

Linear move from the current position to the specified position.
It is valid to ignore F and/or one of the coordinates. 
If, for example, Y is not specified, the laser dot will only travel in the X-direction.
If F is ignored, the standard speed specified in the firmware will be used.

### G2 / G3 - Arc move
Syntax: "G[2/3] X[position] Y[position] I[X-offset of arc center] J[Y-offset of arc center]"

An arc consisting of small linear segments (for adjustment see firmware header) will be drawn in clockwise (G2) or counter-clockwise (G3) direction from the current point to the specified point. The center position is defined by I and J.
One of XY and IJ respectively can be omitted.
Note: R form is currently unsupported.

### G28 - Home
Syntax: "G28"

Homes the mirrors and moves a specified amount of steps for the mirrors to reach 45° as neutral position. The amount of steps can/should be tweaked in the firmware.

### G60 - Save position
Syntax: "G60"

Saves the current X and Y coordinates. 

### G61 - Return to saved position
Syntax: "G61"

Moves to the saved position with G0-Speed.

### M3/4 - Enable Laser
Syntax: "M[3/4]"

Switches the laser on. M3 and M4 are equivalent

### M5 - Disable Laser
Syntax: "M5"

Switches the laser off

### M6 - Pulse Laser
Syntax : "M6"

Pulses laser for amount of milliseconds speficied in firmware

### M201 - Set max acceleration
Syntax: "M201 X[accel in step/s²] Y[accel in step/s²]"

Both X and Y must be given.

### M201 - Set max feedrate
Syntax: "M203 X[speed in step/s] Y[speed in step/s]"

Both X and Y must be given.



