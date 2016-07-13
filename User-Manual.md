### Introduction

The command interface to the emulator is largely the same across the different processors.

For this user manual, we use actual examples for ICE-T65 on an Acorn Atom.

Later sections will show additional commands that are only available on the Z80 and 6809 versions.

## Features

The emulator provides the following feature set:
- instruction breakpoints (which pause the target processor)
- memory read/write breakpoints (which pause the target processor)
- instruction watches (which are non-intrusive)
- memory read/write watches (which are non-intrusive)
- breakpoints and watches optionally support an address mask, so can cover a block of addresses
- single stepping/tracing every N instructions
- live disassembly when single stepping
- read/write individual target memory locations
- display the processor registers
- hex/ascii dump of a block of host memory
- disassembly of a block of host memory
- calculate a CRC of  a block of host memory
- destructive memory test of a block of host memory
- two external trigger inputs, which can be used independently or can be used to make a breakpoint/watch conditional
- a 24-bit processor cycle counter (that is accurate even when single stepping/paused with breakpoints)

### Getting Started

The only client side software that's needed is a simple terminal emulator, connected to the serial port at 57,600 baud.

On Linux, I use gtkterm:
```
gtkterm -p /dev/ttyUSB0 -s 57600
```

After powering up the target system, you should see:
```
ICE-T65 In-Circuit Emulator version 0.72
Compiled at 13:40:03 on Nov 15 2015
8 watches/breakpoints implemented
Tracing every 1 instructions while single stepping
CPU free running...
```
The emulator has two modes:
* running mode, where it is executing target processor instructions
* command mode, where it is the target processor is stopped, and the emulator is waiting for command input

The emulator powers up in the running mode, and the target system should run normally.

To change to command mode, just hit return, and you should see the command prompt:
```
Interrupted
09.678286: FE87 : LDA B000    
>>
```
The first field (09.678286) is the number of cycles of processor execution (in million cycles). If the target clock speed were 1MHz (which it is the Acorn Atom, this is also the number of seconds).

The second field (FE87) is the address of the current instruction.

The  third field (LDA B000) is a disassembly of the current instruction.

At this point, you can list all the command available using the help (h) command.
```
>> help
ICE-T65 In-Circuit Emulator version 0.72
Compiled at 13:40:03 on Nov 15 2015
8 watches/breakpoints implemented
Commands:
    help
    continue
    regs
    dis
    fill
    crc
    mem
    rdm
    wrm
    test
    reset
    step
    trace
    blist
    breakx
    watchx
    breakrm
    watchrm
    breakwm
    watchwm
    clear
    trigger
>> 
```
Command can be abbreviated to their first few characters.

Each of the commands is described in the command reference section below.

To see the current value of the target processor registers, use the regs (r) command:
```
>> r
6502 Registers:
  A=01 X=00 Y=09 SP=00F4 PC=FE87
  Status: -V-B----
```
To single step a few instruction, use the step (s) command:
```
s 3
Stepping 3 instructions
13.840846: FE8A : AND #F0     
13.840848: FE8C : STA B000    
13.840852: FE8F : PLA         
>> 
```
To change back to running mode, use the continue (c) command.
```
>> c  
CPU free running...
```
### Command Reference