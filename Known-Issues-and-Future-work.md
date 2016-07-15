### Known Issues

* The GODIL contains 1K5 pull-ups to +5V on all pins. This can raise the logic zero threshold of inputs driving the ICE module, and which can result in reduced noise margin. See the [[ICE-T80]] for more information on the type of problem this can cause on real systems. 

* On ICE-T65 the timing of the outputs (Address, RnW, etc) wrt Phi2 is somewhat faster than a typical real 6502 (80ns rather than the 130ns which is typical). This does not seem to cause any issues.

* On ICE-T65 the external RDY input is currently ignored.

### Future Work

* Need to update the T65 core to the latest version from Wolfgang/MikeJ at fpgaarcade

* Make cycle counter a 32 bit counter, and have some way to set a non-default clock speed, and maybe toggle between cycles and seconds.

* FIFO overrun detection.

