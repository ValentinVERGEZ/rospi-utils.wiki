Wiring
=======================
### Overview - Breadboard schematic
![Wiring on Breadboard](http://img11.hostingpics.net/pics/627355RPISketchbb003.png)

### RGB LED
 * Red anode, RPI pin 8, 110Ohm resistor
 * Common cathode, ground
 * Green anode, RPI pin 10, 22Ohm resistor
 * Blue anode, RPI pin 12, 220Ohm resistor

### Push Button
 * Between ground and RPI pin 7

### DipSwitch
 * Bits3:0 to RPI pin 19,15,13,11

### Left and Right standard LEDs
 * Cathode, ground
 * Anodes, RPI pins 3 and 5 respectively, 220Ohms resistors

### Audio microphone
 * VCC through RC low pass, C = 100µF  and R = 220Ohms
 * GND through 5,5kOhms resistor
 * AUDio directly connected to mono of stereo wire(s)