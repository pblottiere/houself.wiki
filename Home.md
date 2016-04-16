**Dominus** is a testing project that is aimed to build a full home automation
system. But watch out, Dominus will become the master of your own house!

Compilation
===========

Dependancies:

```
apt-get install libzmq-dev libcurlpp-dev arduino-core screen
```

To compile:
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

During the make step, some *.hex* file has been compiled. These files can be
uploaded on an arduino UNO.

For example, you can upload a *blink.hex* file which blinks the on board led
13 of your arduino UNO board :

```
./src/tools/arduino/upload/dominus_arduino_upload /dev/ttyACM0 \
    build/src/tools/arduino/blink/blink.hex
```
