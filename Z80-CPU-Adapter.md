## Introduction

Some photos of the Z80 CPU Adapter can be found [here](https://stardot.org.uk/forums/viewtopic.php?p=250095#p250095).

## Schematics

- [github](https://github.com/hoglet67/AtomBusMon/blob/dev/kicad/z80/v1/z80_adapter.pdf)
- [raw.githack.com](https://raw.githack.com/hoglet67/AtomBusMon/dev/kicad/z80/v1/z80_adapter.pdf)

## Gerbers

https://github.com/hoglet67/AtomBusMon/blob/dev/kicad/z80/v1/manufacturing/manufacturing.zip

## Bill of Materials

## Resistors

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 0R | [Farnell 2008388](https://uk.farnell.com/bourns/cr0805-j-000elf/res-0r0-5-0-125w-0805-thick-film/dp/2008388) | 2 | R11,R14 | min order 10 |
| 330R | [Farnell 2908405](https://uk.farnell.com/bourns/cr0805-fx-3300elf/res-330r-1-0805-thick-film/dp/2908405) | 3 | R7-R9 | min order 10 |
| 22K | [Farnell 2008386](https://uk.farnell.com/bourns/cr0805-fx-2202elf/res-22k-1-0-125w-0805-thick-film/dp/2008386) | 6 | R1-R6 | min order 10 |

Important Note: R10,R12,R13 should not be fitted

## Capacitors

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 100nF 0805 multilayer ceramic | [Farnell 1907331](https://uk.farnell.com/tdk/c2012x7r2a104k125aa/cap-0-1-f-100v-10-x7r-0805/dp/1907331) | 12 | C1-12 | min order 5 |
| 10uF >16V 0805 electrolytic |  [Farnell 2917914](https://uk.farnell.com/panasonic/eca2am100i/cap-10uf-100v-alu-elec-radial/dp/2917914)| 2 | C13-14 | min order 5 |

Important Note: C15 should not be fitted

## Semiconductors

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 3mm Red LED | [Farnell 1581113](https://uk.farnell.com/multicomp/mcl034md/led-3mm-he-red-9-8mcd-625nm/dp/1581113) | 1 | D1 | |
| 3mm Green LED | [Farnell 1581123](https://uk.farnell.com/multicomp/mcl034gt/led-3mm-32-green/dp/1581123) | 2 | D2-D3 | |
| PMEG3010BEA 30V 1A SOT323 Schottky Diode | [Farnell 8737991](https://uk.farnell.com/nexperia/pmeg3010bea-115/diode-schottky-sod-323/dp/8737991) | 2 | D4-D5 | min order 5 |
| 74LVC4245AD | [Farnell 2444916](https://uk.farnell.com/nexperia/74lvc4245ad-118/transceiver-non-inverting-soic/dp/2444916) | 5 | U2-U6 |  |

## 40-pin DIP SMT Header

Option 1:
- A Precidip 40-pin SMT DIP Header (150-10-640-00-106161) [Digikey](https://www.digikey.co.uk/product-detail/en/preci-dip/150-10-640-00-106161/1212-1074-ND/3757324)

Option 2:
- A Precidip 40-pin SMT DIP Socket (110-87-640-41-105101) [RS 702-0622](https://uk.rs-online.com/web/p/dil-sockets/7020622)
- 2x20 Precidip male-male turned pin header pins [Spiratronics](http://spiratronics.com/turned-pin-single-row-header-plug-20-way.html)

## Misc

| 2x20 pin straight female 0.1" header | [Farnell 2827916](https://uk.farnell.com/wurth-elektronik/61304021821/connector-rcpt-40pos-2row-2-54mm/dp/2827916) | 2 | P1,P2 | |
| 1x2 pin, 1x3 pin right angled male 0.1" header  | [Farnell 2356177](https://uk.farnell.com/wurth-elektronik/61300311021/header-2-54mm-pin-tht-r-a-3way/dp/2356177) | 2 | P3, LK1 | break as required |
| right angle tactile switch | [Spiratronics](http://spiratronics.com/right-angle-tactile-switch-long-button.html) | 2 | SW1-2 | 5.85mm button length |


## Assembly Instructions

Components should be fitted in the following order:
# SMT ICs
# SMT Discretes
# Through-hold components
# 40 Pin SMT DIP Header

Important Note: the following components should be not be fitted:
- R10,R12,R13
- C15

## FPGA Firmware

https://github.com/hoglet67/AtomBusMon/releases/tag/icemulti_1


| 1K Preset | [Farnell 9355022](https://uk.farnell.com/bourns/3386p-1-102lf/trimmer-1k/dp/9355022) | 2 | RV1-2 | check footprint matches Bourns 3386P if substituting |
