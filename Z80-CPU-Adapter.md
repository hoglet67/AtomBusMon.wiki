## Introduction

Some photos of the Z80 CPU Adapter can be found [here](https://stardot.org.uk/forums/viewtopic.php?p=250095#p250095).

## Schematics

- [github](https://github.com/hoglet67/AtomBusMon/blob/dev/kicad/z80/v1/z80_adapter.pdf)
- [raw.githack.com](https://raw.githack.com/hoglet67/AtomBusMon/dev/kicad/z80/v1/z80_adapter.pdf)

## Gerbers

https://github.com/hoglet67/AtomBusMon/blob/dev/kicad/z80/v1/manufacturing/manufacturing.zip

## Bill of Materials

## Resistors

All resistors are standard metal film (0.3W or 0.6W) 1%

E.g. Multicomp MCMF series from Farnell

Here's a link to a [Farnell Search](https://uk.farnell.com/w/c/passive-components/resistors-fixed-value/through-hole-resistors/prl/results?resistance=0ohm|330ohm|22kohm&product-range=mcmf-series&range=exc-delivery-surcharge&sort=P_ATT_BASE_VALUE_1000194_EN_GB) for all the values below:

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 0R |  | 2 | R11,R14 |  |
| 330R |  | 3 | R7-R9 |  |
| 22K |  | 6 | R1-R6 |  |

## Capacitors

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 100nF 0805 multilayer ceramic | [Farnell 1907331](https://uk.farnell.com/tdk/c2012x7r2a104k125aa/cap-0-1-f-100v-10-x7r-0805/dp/1907331) | 12 | C1-12 | min order 5 |
| 10uF >16V 0805 electrolytic |  [Farnell 2917914](https://uk.farnell.com/panasonic/eca2am100i/cap-10uf-100v-alu-elec-radial/dp/2917914)| 2 | C13-14 | min order 5 |

## Semiconductors

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 3mm Red LED | [Farnell 1581113](https://uk.farnell.com/multicomp/mcl034md/led-3mm-he-red-9-8mcd-625nm/dp/1581113) | 1 | D1 | |
| 3mm Green LED | [Farnell 1581123](https://uk.farnell.com/multicomp/mcl034gt/led-3mm-32-green/dp/1581123) | 2 | D2-D3 | |
| 
| 74LVC4245AD | (Farnell 2444916)[https://uk.farnell.com/nexperia/74lvc4245ad-118/transceiver-non-inverting-soic/dp/2444916] | 5 | U2-U6 |  |

## Misc

| 40-pin DIP SMT Header |  | 1 | U1 |  |
| 2x20 pin straight female 0.1" header | [Farnell 2827916](https://uk.farnell.com/wurth-elektronik/61304021821/connector-rcpt-40pos-2row-2-54mm/dp/2827916) | 2 | P1,P2 | |
| 1x2 pin, 1x3 pin right angled male 0.1" header  | [Farnell 2356177](https://uk.farnell.com/wurth-elektronik/61300311021/header-2-54mm-pin-tht-r-a-3way/dp/2356177) | 2 | P3, LK1 | break as required |
| 6mm tactile switch | [Spiratronics](http://spiratronics.com/miniature-square-tactile-switch-9.5mm.html) | 2 | SW1-3 | 9.5mm button length* |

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
