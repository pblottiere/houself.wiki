**Dominus** is a testing project that is aimed to build a full home automation
system. But watch out, Dominus will become the master of your own house!

# Philosophy

DIY!!!

# Compilation

#### Requirements

Debian:

    apt-get install libzmq-dev libcurlpp-dev arduino-core screen

Ubuntu:

    apt-get install libzmq-dev libcurl4-openssl-dev arduino-core screen

#### Compilation

To compile, Dominus needs your access point, password and domoticz server
IP/port:

    mkdir build
    cd build
    cmake -DESSID=your_essid -DPASSWORD=your_password -DSERVER_IP=XXX.XXX.XXX.XXX -DSERVER_PORT=XXXX ..
    make
    make install

Indeed, Dominus will send the collected data to a Domoticz server (TODO: link to
Domoticz)!

#### First test

During the make step, some *.hex* file are compiled. These files can be
uploaded on an arduino UNO thanks to an easy peasy script :
*dominus_arduino_upload*.

For example, you can upload a *blink.hex* file which blinks the on board led
13 of your arduino UNO board :

    dominus_arduino_upload /dev/ttyACM0 build/src/tools/arduino/blink/blink.hex

# Electronic devices

The aim is to be able to build:

- voltage regulator : necessary for ISP programmer and Arduino-like board
- ISP programmer as an Arduino shield: allows to upload hex file on ATmega
- Arduino-like board

The Fritzing software is used to build the PCB views. Thus, some *.fzz* files
are availbale in the **doc/hardware** directory.

#### Voltage regulator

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

#### ISP programmer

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

#### Arduino-like board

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

![ATmegaBoard](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/atmega/svg/atmega_bb.png)

PCB:

[![DoBoardPCBFull](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/atmega/imgs/atmega_pcb.png)](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/atmega/imgs/atmega_pcb.png)
[![DoBoardPCBAbove](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/atmega/imgs/atmega_etch_copper_bottom_mirror.png)](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/atmega/imgs/atmega_etch_copper_bottom_mirror.png)
[![DoBoardPCBBelow](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/atmega/imgs/atmega_etch_copper_bottom.png)](https://github.com/pblottiere/dominus/blob/master/doc/hardware/schematics/atmega/imgs/atmega_etch_copper_bottom.png)

## Mock Arduino

TODO

## Resources

http://www.makeuseof.com/tag/dont-spend-money-on-an-arduino-build-your-own-for-much-less/

http://www.open-electronics.org/arduino-isp-in-system-programming-and-stand-alone-circuits/

http://www.arduino.cc/en/Tutorial/ArduinoISP
