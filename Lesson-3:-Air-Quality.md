# **Description**
In this project we will be creating an air quality meter that uploads data to the internet through ThingSpeak while displaying it on a LCD.


# **Set-Up Picture**
https://drive.google.com/file/d/1-3XvhDTrIM8aa1383Fnl5K0ISnWbEGxU/view?usp=sharing


# **Video**
https://www.youtube.com/watch?v=dIfeyKl0b7U


***

# **Code**
```

#include "ThingSpeak.h"
#include <LiquidCrystal.h>
#include <SoftwareSerial.h>
#define RX 2
#define TX 3

String AP = "the penthousepenthouse";       // AP NAME
String PASS = "XXXXXXXXXX"; // AP PASSWORD
String API = "OT56T32HV9Z1X3UJ";   // Write API KEY
String HOST = "api.thingspeak.com";
String PORT = "80";
String field = "field1";
int countTrueCommand;
int countTimeCommand;
boolean found = false;
int valSensor = 1;
SoftwareSerial esp8266(RX,TX);

int sensorValue;
const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;
LiquidCrystal lcd(rs, en, d4, d5, d6, d7);

void setup(){  
lcd.begin(16, 2);

Serial.begin(9600);      // sets the serial port to 9600
 }
void loop(){sensorValue = analogRead(0);       // read analog input pin 0
Serial.print("AirQua=");
Serial.print(sensorValue, DEC);  // prints the value read
Serial.println(" PPM");
lcd.setCursor(0,0);
lcd.print("ArQ=");
delay(1000);
lcd.print(sensorValue,DEC);
lcd.print(" PPM");
lcd.println("       ");
lcd.print("  ");
ThingSpeak.setField(1,sensorValue);

delay(1000);                        // wait 1000ms for next reading
}

```

***

# **Lessons Learned**
Learned LCD interfacing using Liquid Crystal
Expanded my Thingspeak Knowledge

