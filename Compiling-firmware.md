## Introduction

There are five emulators implemented:
* ice6502 - ICE for the 65C02.
* ice6809 - ICE for the 6809E.
* icez80 - ICE for the Z80.
* ice6502fast - a version of ICE-T65 that uses PLL clock synchronization; this will only work if the target system has a continuous clock. It will not work in the BBC Micro where the CPU clock varies between 1 and 2 MHz. This design will reliably run a 4MHz in the Acorn Atom.
* ice6502mon - a simpler bus monitor that works against a soldered-in 6502.

These are supported on three hardware platforms:
* GODIL 250
* GODIL 500
* LX9 Core Board with Jason Flynn's level shifters shim

### Prerequisites

Install the dependencies described in [[Toolchain]]

Clone the project:
```
git clone https://github.com/hoglet67/AtomBusMon.git
```

### Building a single emulator
```
cd AtomBusMon/target/godil_250/ice6502
make clobber build
```
This generates a .bit and.mcs file in the current directory:

See [[Programming the GODIL]] for instructions on using iMPACT to program the GODIL.

The following targets exist:
* clobber: delete any pre-existing hardware and software build artefacts
* clean: delete any pre-existing software build artefacts
* build: produce the final .bit and .mcs file

Clobber should be used when it is necessary to force the FPGA design to be recompiled. This takes a few minutes.

### Building all emulator for a given board

```
cd AtomBusMon/target/godil_250
make clobber build
```

### Building all targets for all boards

```
cd AtomBusMon/target
make clobber build
```

### Emulator specific customizations

The firmware for each of emulators is built from the same source file:
https://github.com/hoglet67/AtomBusMon/blob/master/firmware/AtomBusMon.c

There is some use of conditional compilation to build a specific target:

**#ifdef CPUEMBEDDED**

By undefining CPUEMBEDDED it is possible to build a passive bus monitor that would work with a processor that was not socketed. This has only been done so far for the 6502 (ice6502mon).

The functionality that is dropped in this mode is:
* Access to the processor registers (regs)
* Access to host memory (dis, fill, crc, mem, rdm, wrm, test)

**#ifdef LCD**

This includes extra code to display the current value of the address bus on an LCD. That functionality is not currently enabled in the Xilinx VHDL designs.

**#if (CPU == 6502 | Z80 | 6809)**

This makes customization specific to a target, for example:
* Setting the emulator name
* Enabling the IO specific commands for the Z80