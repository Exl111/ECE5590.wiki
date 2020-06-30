**# Description**
In this project we will be creating a weather station that uploads data to the internet through ThingSpeak.

**# Set-Up Picture**

https://drive.google.com/file/d/159zMsMkB6LJNXpjSOXXbApH0TLXnSzWn/view?usp=sharing

# **Code**
```

#include "DHT.h"
#define DHTPIN 7
#define DHTTYPE DHT11
#include <HP20x_dev.h>
#include <KalmanFilter.h>
#include "Arduino.h"
#include "Wire.h"

int chk; 
float hum; //Stores humidity 
float temp; //Stores temperature value

unsigned char ret = 0;

/* Instance */
KalmanFilter t_filter;    //temperature filter
KalmanFilter p_filter;    //pressure filter
KalmanFilter a_filter;    //altitude filter


DHT dht(DHTPIN, DHTTYPE);


void setup() {

  Serial.begin(9600);
  Serial.println("The Weather Station");


  {
    HP20x.begin();
    delay(100);

    /* Determine HP20x_dev is available or not*/
    ret = HP20x.isAvailable();
    if (OK_HP20X_DEV == ret)
    {
      Serial.println("HP20x_dev is available.\n");
    }
    else
    {
      Serial.println("HP20x_dev isn't available.\n");
    }
  }


}






  void loop()
  {


    { ///// UV////////////////////////////////
      int sensorValue;
      long  sum = 0;
      for (int i = 0; i < 1024; i++) // accumulate readings for 1024 times
      {
        sensorValue = analogRead(A0);
        sum = sensorValue + sum;
        delay(2);
      }
      long meanVal = sum / 1024; // get mean value
      Serial.print("The current UV index is:");
      Serial.print((meanVal * 1000 / 4.3 - 83) / 21); // get a detailed calculating expression for UV index in schematic files.
      Serial.print("\n");
      delay(20);
    }



/////////////////////////////////////////////////////
    { 

delay(2000);
//Read data and store it to variables hum and temp
hum = dht.readHumidity();
temp= dht.readTemperature();

// put your main code here, to run repeatedly: 
Serial.print("Humidity: "); 
Serial.print(hum);//data that is being Sent 
Serial.print("Temperature: "); 
Serial.print(temp); 
delay(200); }
  
///////////////////////////////////////////////////
      



    
    {
    Serial.println("------------------\n");
    long Temper = HP20x.ReadTemperature();
    Serial.println("Temper:");
    float t = Temper / 100.0;
    Serial.print(t);
    Serial.println("C.\n");
    Serial.println("Filter:");
    Serial.print(t_filter.Filter(t));
    Serial.println("C.\n");

    long Pressure = HP20x.ReadPressure();
    Serial.println("Pressure:");
    t = Pressure / 100.0;
    Serial.print(t);
    Serial.println("hPa.\n");
    Serial.println("Filter:");
    Serial.print(p_filter.Filter(t));
    Serial.println("hPa\n");

    long Altitude = HP20x.ReadAltitude();
    Serial.println("Altitude:");
    t = Altitude / 100.0;
    Serial.print(t);
    Serial.println("m.\n");
    Serial.println("Filter:");
    Serial.print(a_filter.Filter(t));
    Serial.println("m.\n");
    Serial.println("------------------\n");

    delay(1000);
    }
    ////////////////////////////////////////////////////////////////////////////




  }

```

# **Lessons Learned**
* Importance of Arduino Library
* Thingspeak Interface
* Limited Uno Memory