 > [Wiki](Home) ▸ **Dominus board**

# Dominus board

The aim is to be able to build:

- voltage regulator : necessary for ISP programmer and Arduino-like board
- ISP programmer as an Arduino shield: allows to upload hex file on ATmega
- Arduino-like board

The Fritzing software is used to build the PCB views. Thus, some *.fzz* files
are availbale in the **doc/hardware** directory.

## Voltage regulator

Components:
- prototypage board (10 pins x 10 pins)
- 1 red led
- 1 resistor 200 Ohm
- 2 470 uf electrolytic capacitor
- 1 47 uf electrolytic capacitor
- 1 5v voltage regulator (L7805)
- 1 3.3v voltage regulator (AMS1117)
- DC Female Power

PCB:

[![VoltageRegulatorCopperAbove](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/alim/svg/alim_etch_copper_bottom_mirror.png)](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/alim/svg/alim_etch_copper_bottom_mirror.png)
[![VoltageRegulatorCopperBelow](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/alim/svg/alim_etch_copper_bottom.png)](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/alim/svg/alim_etch_copper_bottom.png)
[![VoltageRegulatorCompoAbove](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/alim/svg/alim_etch_silk_top_mirror.png)](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/alim/svg/alim_etch_silk_top_mirror.png)

## ISP programmer

Components:
- prototypage board
- 1 Arduino Uno (the only one we need)
- 1 DIP socket 28 pin
- 1 resistor 10k Ohm
- 1 Crystal 16 MHz
- 2 Capacitor ceramic 22pf
- pin header

PCB:

[![ISPCopperAbove](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/isp/svg/isp_etch_copper_bottom_mirror.png)](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/isp/svg/isp_etch_copper_bottom_mirror.png)
[![ISPCopperBelow](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/isp/svg/isp_etch_copper_bottom.png)](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/isp/svg/isp_etch_copper_bottom.png)
[![ISPCompoAbove](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/isp/svg/isp_etch_silk_bottom_mirror.png)](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/isp/svg/isp_etch_silk_bottom_mirror.png)

To be able to upload an *hex* file on an ATmega with the Arduino as an ISP
programmer, you firstly have to upload the script
*/usr/share/arduino/examples/ArduinoISP/ArduinoISP.ino*.

TODO : script dominus_prepare_arduino_isp

Then, to upload an *hex* file thanks to the ISP programmer on an ATmega linked
on the shield:

    dominus_arduino_upload_as_isp /dev/ttyACM0 build/src/tools/arduino/blink/blink.hex

## uC

Components:
- prototypage board
- 1 DIP socket 28 pin
- 1 resistor 10k Ohm
- 1 resistor 330 Ohm
- 1 LED
- 1 Crystal 16 MHz
- 2 Capacitor ceramic 22pf
- pin header

You can use the alimentation board previously described to supply.

Breadboard:

![DoBoardBB](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/atmega/imgs/atmega_bb.png)

PCB:

[![DoBoardPCBFull](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/atmega/imgs/atmega_pcb.png)](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/atmega/imgs/atmega_pcb.png)
[![DoBoardPCBAbove](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/atmega/imgs/atmega_etch_copper_bottom_mirror.png)](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/atmega/imgs/atmega_etch_copper_bottom_mirror.png)
[![DoBoardPCBBelow](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/atmega/imgs/atmega_etch_copper_bottom.png)](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/atmega/imgs/atmega_etch_copper_bottom.png)
