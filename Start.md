 > [Wiki](Home) ▸ **Getting Started**

# Getting started

## Upload on Arduino and blink

During the make step, some *.hex* file are compiled. These files can be
uploaded on an arduino UNO thanks to an easy peasy script :
*dominus_arduino_upload*.

For example, you can upload a *blink.hex* file which blinks the on board led
13 of your arduino UNO board :

    dominus_arduino_upload /dev/ttyACM0 build/src/tools/arduino/blink/blink.hex
