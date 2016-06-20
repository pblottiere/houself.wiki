 > [Wiki](Home) ▸ **Dominus bricks**

# Dominus bricks

## Logger

````
#include <dologger.h>

int rx = 2;
int tx = 3;

DoLogger logger( rx, tx );
logger.log( "Debug msg" );
````

## Wifi

Supported devices:
- ESP8266 (software version??)

ESP8266 Breadboard/PCB:

API:

````
#include <doconf.h>
#include <dopipe.h>

String DoMsgBuilder::msg( float data )
{
  String msg = "json.htm?type=command&param=udevice&idx=7&nvalue=0&svalue=";
  return msg += data;
}

int pin rx = 8;
int pin tx = 9;

DoMsgBuilderCustom builder;
DoPipeDev dev = DoPipeDev::ESP8266;
DoPipeWifi wifi( dev, rx, tx, ESSID, PASSWORD, SERVERIP );

String msg = builder.msg( 1.3 );
wifi.send( msg );
````

## Temperature / Humidity

Supported devices:
- DHT11
- DS18B20

DHT11 Breadboard/PCB:

TODO

DS18 Breadboard/PCB:

API:

````
#include <dosensortemphum.h>

int pin = 3;
DoSensorTempHumDev dev = DoSensorTempHumDev::DS18B20;
DoSensorTempHum th( dev, pin );

float temp, hum;
DoError errTemp = th.temperature( temp );
DoError errHum = th.humidity( hum );

if ( errTemp == DoError::NoError && errHum == DoError::NoError )
{
}
````
