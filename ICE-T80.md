ICE T80 is the version of the ICE that supports the Z80 processors.

### Power supply jumpers

This photo clearly shows the locations of the power supply jumpers for the Z80:

**TODO: Add image**

The black jumper connects the GODIL's GND input to DIL pin 29.

The red jumper connects the GODIL's VCC input to DIL pin 11.

The jumpers in the top left corner connect to the serial-USB cable:
* White is GND
* Green is TxD (GODIL -> PC)
* Blue is RxD (PC -> GODIL)

### ICE-T80 Xilinx Design

The top level Xilinx project for this design is here:
https://github.com/hoglet67/AtomBusMon/blob/master/Z80CpuMon.xise

The top level VHDL module for this ICE is here:
https://github.com/hoglet67/AtomBusMon/blob/master/src/Z80CpuMon.vhd

### Testing

ICE-T80 has been tested in the following systems:
- Spectrum +2

### Spectrum +2

Some photos of ICE-T80 in use on Spectrum +2.

[[images/z80/spectrum_plus2_1.jpg]]
[[images/z80/spectrum_plus2_2.jpg]]
[[images/z80/spectrum_plus2_3.jpg]]
