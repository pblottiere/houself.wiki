**Dominus** is a testing project that is aimed to build a full home automation
system. But watch out, Dominus will become the master of your own house!

Philosophy
==========

TODO

Compilation
===========

Dependancies
------------

```
apt-get install libzmq-dev libcurlpp-dev arduino-core screen
```

Compilation
-----------

Default compilation:

```
mkdir build
cd build
cmake ..
make
```

To indicate your wifi access point name, password and server IP/port, run:

```
mkdir build
cd build
cmake -DESSID=your_essid -DPASSWORD=your_password -DSERVER_IP=XXX.XXX.XXX.XXX \
      -DSERVER_PORT=XXXX ..
make
```

If you just want to compile OS libs and bins (without arduino stuff), run:

```
mkdir build
cd build
cmake -DOS_ONLY=ON ..
make
```

First test
==========

During the make step, some *.hex* file are compiled. These files can be
uploaded on an arduino UNO thanks to an easy peasy script :
*dominus_arduino_upload*.

For example, you can upload a *blink.hex* file which blinks the on board led
13 of your arduino UNO board :

```
./src/tools/arduino/upload/dominus_arduino_upload /dev/ttyACM0 \
    build/src/tools/arduino/blink/blink.hex
```

DIY : low cost arduino uno
==========================

In this part, we'll see how to build it's own Arduino UNO!

What you need
-------------

Diagram
-------

Program your home made Arduino
------------------------------

To upload a program on your home made Arduino, you'll need a AVR-ISP (In-System
Programer). Here, we use another Arduino to do it.

Firstly, build your home made arduino with the ATMEGA-328p then link it with
your AVR-ISP (the *real* Arduino) as below :

![http://www.arduino.cc/en/Tutorial/ArduinoISP](/images/BreadboardAVR.png)

Resources
---------

http://www.makeuseof.com/tag/dont-spend-money-on-an-arduino-build-your-own-for-much-less/
http://www.open-electronics.org/arduino-isp-in-system-programming-and-stand-alone-circuits/
http://www.arduino.cc/en/Tutorial/ArduinoISP
