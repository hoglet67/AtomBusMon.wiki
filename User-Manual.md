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

**blist (bl)**

List all break points and watch points.

There are no arguments to this command.

Example:
```
>> bl
0: 0080 mask FFF0: Mem Wr Watch (trigger: Always)
1: 8000 mask FFFF: Mem Wr Brkpt (trigger: ~T0 and ~T1)
2: B000 mask FFFC: Mem Rd Brkpt (trigger: Always)
3: FF3F mask FFFF: Ex Brkpt (trigger: Always)
```
Information includes:
- a breakpoint number which can be used in the clear command to delete the breakpoint
- the address of the breakpoint (in hex)
- the address mask of the breakpoint (in hex)
- the type(s) of the breakpoint (more below)
- the trigger condition for the breakpoint (more below)

The following types of breakpoint / watchpoint exist:
- Instruction Execute breakpoint
- Memory Read breakpoint
- Memory Write breakpoint
- Instruction Execute watchpoint
- Memory Read watchpoint
- Memory Write watchpoint

Breakpoints cause the emulator to immediately switch back to command mode, and the target processor is paused.

Watchpoints are less intrusive; the emulator remains in running mode, and the processor continues execution without any interruption. An event will be written to the hardware event FIFO, which is then asynchronously. logged. The hardware event FIFO is only 512 words deep, and so injudicious use of watchpoints will result in overrun and lost events, as the serial console is much slower.

Multiple types of break point and watch points can be combined on the same address. For example, a memory read watchpoint might be combined with a memory write breakpoint. If there is any ambiguity, then a breakpoint will take precedence over a watch point of the same type.

Breakpoints and Watchpoints can optionally be qualified by a trigger code, which is a function of the two external trigger inputs:
```
Trigger Codes:
    0 = Never
    1 = ~T0 and ~T1
    2 = T0 and ~T1
    3 = ~T1
    4 = ~T0 and T1
    5 = ~T0
    6 = T0 xor T1
    7 = ~T0 or ~T1
    8 = T0 and T1
    9 = T0 xnor T1
    A = T0
    B = T0 or ~T1
    C = T1
    D = ~T0 or T1
    E = T0 or T1
    F = Always
```
This can be manipulated with the trig command.

**breakrm (breakr)**

Sets a memory read breakpoint on an address, or range of addresses.

_Usage: breakr \<address\> \[ \<address mask\> \[ \<trigger condition\> \]\]_

This is triggered when the host memory read address ANDed with \<address mask\> matches \<address\>, and \<trigger condition\> is valid.

If \<address mask\> is omitted, it defaults to FFFF.

If \<trigger condition\> is omitted if defaults to F (trigger always).
 
**breakwm (breakw)**

Sets a memory write breakpoint on an address, or range of addresses

_Usage: breakw \<address\> \[ \<address mask\> \[ \<trigger condition\> \]\]_

This is triggered when the host memory write address ANDed with \<address mask\> matches \<address\>, and \<trigger condition\> is valid.

If \<address mask\> is omitted, it defaults to FFFF.

If \<trigger condition\> is omitted if defaults to F (trigger always).

**breakx (break)**

Sets an instruction execute breakpoint on an address, or range of addresses

_Usage: break \<address\> \[ \<address mask\> \[ \<trigger condition\> \]\]_

This is triggered when the the address of an opcode fetch ANDed with \<address mask\> matches \<address\>, and \<trigger condition\> is valid.

If \<address mask\> is omitted, it defaults to FFFF.

If \<trigger condition\> is omitted if defaults to F (trigger always).

**clear (cl)**

Removes a breakpoint or watchpoint.

_Usage: cl \[ \<number\> | \<address\> \]_

The clear command can be used in three ways:
* with no arguments, it will clear the first breakpoint as listed by bl
* with a number (e.g. 0-7) it will clear the breakpoint with this number as listed by bl
* with an address (e.g. FF3F) it will clear the breakpoint with this number as listed by bl

When a breakpoint is removed from the middle of the list, the remaining breakpoints are shuffled up so there is no gap.

**continue**

Resumes execution of the target code by switching the emulator back to running mode.

_Usage: c \[ \<reset\> \]_

If <reset> is non-zero, then the reset line on the processor will be asserted for approx 100us before execution is resumed.

**crc**

**dis**

**fill**

**help**

**mem**

**rdm**

**regs**

**reset**

**step**

**test**

**trace**

**trigger**

**watchrm**

**watchwm**

**watchx**

**wrm**

### Additional Z80 commands

io
rdi
**breakri (breakri)**

**breakwi (breakwi)**
watchri
watchwi
wri