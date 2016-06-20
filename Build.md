 > [Wiki](Home) ▸ **Compilation**

# Compilation

## Requirements

Debian:

    apt-get install libzmq-dev libcurlpp-dev arduino-core screen

Ubuntu:

    apt-get install libzmq-dev libcurl4-openssl-dev arduino-core screen

## Compilation

To compile, Dominus needs your access point, password and domoticz server
IP/port:

    mkdir build
    cd build
    cmake -DESSID=your_essid -DPASSWORD=your_password -DSERVER_IP=XXX.XXX.XXX.XXX -DSERVER_PORT=XXXX ..
    make
    make install

Indeed, Dominus will send the collected data to a Domoticz server (TODO: link to
Domoticz).

## Mock tests

TODO

## Unit tests

TODO
