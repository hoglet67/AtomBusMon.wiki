ICE T65 is the version of the ICE that supports the 6502 and 65C02 cores.

### Power supply jumpers

This photo clearly shows the locations of the power supply jumpers for the 6502:
[[images/6502/dave_newatom_2.jpg]]

The two black jumpers are connecting the GODIL's GND input to DIL pins 1 and 21.

The red jumper is connecting the GODILs VCC input to DIL pin 8.

The jumpers in the top left corner connect to the serial-USB cable:
* White is GND
* Green is TxD (GODIL -> PC)
* Blue is RxD (PC -> GODIL)

### ICE-T65 Xilinx Design

The top level Xilinx project for this design is here:
https://github.com/hoglet67/AtomBusMon/blob/master/AtomCpuMon.xise

The top level VHDL module for this ICE is here:
https://github.com/hoglet67/AtomBusMon/blob/master/src/AtomCpuMon.vhd

Currently choice of 6502 (T65) or 65C02 (AlanD) core is a compile time option:
```
    generic (
       UseT65Core    : boolean := true;
       UseAlanDCore  : boolean := false
       );
```
https://github.com/hoglet67/AtomBusMon/blob/master/src/AtomCpuMon.vhd#L26

### Testing

ICE-T65 has been tested in the following systems:
- Acorn Atom (original version)
- Acorn Atom (2015 version)
- Acorn BBC Model B
- Acorn Electron
- OHIO Superboard II
- Apple II

### Acorn Atom (2015)

Some photos of ICE-T65 in use on an Acorn Atom (2015 version).

The ICE-T65 is on the left; the 2015 Atom also uses a GODIL for the video system (on the right):
[[images/6502/dave_newatom_1.jpg]]
Here's a closer look at the ICE-T65 GODIL.
[[images/6502/dave_newatom_2.jpg]]
Here's another stardot member (Roland) using ICE-T65 for debugging
[[images/6502/roland_atom_1.jpg]]

### Acorn BBC Model B

Some photos of ICE-T65 in use on an Acorn BBC Model B:
[[images/6502/dave_beeb_1.jpg]]
[[images/6502/dave_beeb_2.jpg]]
[[images/6502/dave_beeb_3.jpg]]
[[images/6502/dave_beeb_4.jpg]]
[[images/6502/dave_beeb_5.jpg]]
[[images/6502/dave_beeb_6.jpg]]
[[images/6502/dave_beeb_7.jpg]]
[[images/6502/dave_beeb_8.jpg]]
