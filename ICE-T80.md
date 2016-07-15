ICE T80 is the version of the ICE that supports the Z80 processors.

### GODIL Jumper Configuration

For the Z80, the GODIL jumpers should be configured as follows:

<a href="url"><img src="/hoglet67/AtomBusMon/wiki/images/godil/jumpers_z80.png" width="640" ></a>

The black jumper connects the GODIL's GND input to DIL pin 29.

The red jumper connects the GODIL's VCC input to DIL pin 11.

The pins in the top left corner connect to the serial-USB cable.
* A1 is GND
* C1 is Serial Tx (GODIL -> PC)
* A2 is Serial Rx (PC -> GODIL)

These signals are 5V TTL Levels.

### ICE-T80 Xilinx Design

The top level Xilinx project for this design is here:
https://github.com/hoglet67/AtomBusMon/blob/master/Z80CpuMon.xise

The top level VHDL module for this design is here:
https://github.com/hoglet67/AtomBusMon/blob/master/src/Z80CpuMon.vhd

### Testing

ICE-T80 has been tested in the following systems:
- Spectrum +2

### Spectrum +2

Some photos of ICE-T80 in use on Spectrum +2.

[[images/z80/spectrum_plus2_1.jpg]]
[[images/z80/spectrum_plus2_2.jpg]]
[[images/z80/spectrum_plus2_3.jpg]]
