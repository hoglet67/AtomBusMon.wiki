### Overview

This project is a In-Circuit Emulator for the 6502, 65C02, Z80, 6809 and 6809E processors.

It uses an off-the-shelf hardware platform, a GODIL, which can be purchased here:
https://shop.trenz-electronic.de/en/TE0261-00-GODIL40_XC3S250E-DIL-FPGA-module-40-pin-DIL

[[images/GODIL/godil_1.jpg]]

The GODIL includes a Xilinx XC3S250E FPGA, SPI FLASH ROM, power supply regulators and  3.3V-to-5V level shifters, all in a 40-pin DIL Package.

What makes the GODIL attractive for a multi-platform emulator is the GND and VCC power supply pins can be configured with links to be any combination of the 40 pins on the DIL. This allows it to exactly match the original pinout of any of the supported target processors. It is the only off-the-shelf solution that has this characteristic.
 
There are three versions of the In-Circuit Emulator, for the three processor families supported:
- ICE-T65 targets the 6502 and 65C02
- ICE-T80 targets the Z80
- ICE-T09 targets the 6809 and 6809E

Here's a picture of the ICE-T65 installed in a BBC Micro:
[[images/6502/daves_beeb_1.jpg]]
[[images/6502/daves_beeb_2.jpg]]
[[images/6502/daves_beeb_8.jpg]]

Within the ICE, there are the following components:
- reclocking logic
- target processor core: 6502, Z80 or 6809
- custom bus monitor logic
- 512 word deep event FIFO
- support processor core: an arduino-compatible AVR8 soft core
- ICE Firmware, written in C, and compiled into FPGA Block RAM

Regardless of the target processor, the capabilities and command set of the ICE firmware is roughly the same:

- instruction breakpoints (which pause the target processor)
- memory read/write breakpoints (which pause the target processor)
- instruction watches (which are non-intrusive)
- memory read/write watches (which are non-intrusive)
- breakpoints and watches optionally support an address mask, so can cover a block of addresses
- single stepping/tracing every N instructions
- access to the target-processor registers when single stepping
- live disassembly when single stepping
- host memory read/write when the target-processor is paused
- dumping a block of memory
- disassembling a block of memory
- two external trigger inputs, which can be used independently or can be used to make a breakpoint/watch conditional
- a 24-bit cycle counter (that is accurate even when single stepping/paused with breakpoints)
- a memory test command
- a memory CRC command to test memory reads are consistent

Some links:
- Stardot thread: http://stardot.org.uk/forums/viewtopic.php?f=44&t=9655
- 6502.org thread: http://forum.6502.org/viewtopic.php?f=4&t=3323