
# **Description**
 
For this exam we are tasked with linking our Weather Station set up to send notifications to our mobile phones.



# **Set-Up Picture**


# **Code**

```
#include <DHT.h>
#define DHTPIN 2     // what pin we're connected to
#define DHTTYPE DHT11   // DHT 22  (AM2302)
DHT dht(DHTPIN, DHTTYPE); //// Initialize DHT sensor for normal 16mhz Arduino
#include <Wire.h>
#include <SPI.h>
#include "Adafruit_VEML6070.h"
Adafruit_VEML6070 uv = Adafruit_VEML6070();
#define VEML6070_ADDR_L     (0x38) ///< Low address


int Rpin = 8; //Temp
int Gpin = 7; //Temp


int Bpin = 6; //Humidity
int Gpin2 = 5; //Humidity
int Rpin2 = 4; //Humidity

int pin;
long duration, cm, inches;
float hum; //Humidity
float temp; //Temperature 





void setup() {
  //Serial Port begin
  Serial.begin (9600);
  dht.begin();
  uv.begin(VEML6070_1_T); 

  //Define inputs and outputs

  
}
 
void loop() {

digitalWrite(Bpin, LOW);
digitalWrite(Gpin2, LOW);
digitalWrite(Rpin2, LOW);
digitalWrite(Rpin, LOW);
digitalWrite(Gpin, LOW);
 
//////////////////////////////////////////////////
///////////////////UV SENSOR//////////////////////
//////////////////////////////////////////////////

  Serial.print("UV Index: ");
  Serial.print("\n");
  Serial.print(uv.readUV()/230); //250

  Serial.print("\n");

  if(uv.readUV()/230>=0 && uv.readUV()/230<689 )
  {
  Serial.print("LOW");
  } else 

   if(uv.readUV()/230>=690 && uv.readUV()/230<1379)
  {
  Serial.print("Moderate");
  } else 

   if(uv.readUV()/230>=1380 && uv.readUV()/230<1839)
  {
  Serial.print("High");
  } else


  if(uv.readUV()/230>=1839 && uv.readUV()/230<2529)
  {
  Serial.print("Very High");
  }

  if(uv.readUV()/230>=2530 && uv.readUV()/230<2760)
  {
  Serial.print("Extreme high");
  }
  
 Serial.print("\n");
  delay(5000);
  
  
  

//////////////////////////////////////////////////
///////////////////DHT11//////////////////////////
//////////////////////////////////////////////////

    delay(2000);
    //Read data and store it to variables hum and temp
    hum = dht.readHumidity();
    temp= dht.readTemperature();

// put your main code here, to run repeatedly:
Serial.print("Humidity: ");
Serial.println(hum);//data that is being Sent

  if (hum >= 60)
{
 Serial.print("Wet - Take Precaution");
  digitalWrite(Bpin, HIGH);
  delay(500);
  digitalWrite(Bpin, LOW);
  delay(500);
  digitalWrite(Bpin, HIGH);
  delay(500);
  digitalWrite(Bpin, LOW);
  delay(500);
  digitalWrite(Gpin2, HIGH);
  digitalWrite(Gpin2, LOW);
  digitalWrite(Rpin2, LOW);
}
  else if (hum >= 20)
{
 Serial.print("Comfortable - Enjoy the Day!");
  digitalWrite(Bpin, LOW);
  digitalWrite(Gpin2, HIGH);
  delay(500);
  digitalWrite(Gpin2, LOW);
  delay(500);
  digitalWrite(Gpin2, HIGH);
  delay(500);
  digitalWrite(Gpin2, LOW);
  delay(500);
  digitalWrite(Gpin2, HIGH);
  delay(500);
  digitalWrite(Rpin2, LOW);
}
  else
{
  Serial.print("Dry - Buy a humidifier!");
  digitalWrite(Bpin, LOW);
  digitalWrite(Gpin2, LOW);
  digitalWrite(Rpin2, HIGH);
  delay(500);
  digitalWrite(Rpin2, LOW);
  delay(500);
  digitalWrite(Rpin2, HIGH);
  delay(500);
  digitalWrite(Rpin2, LOW);
  delay(500);
  digitalWrite(Rpin2, HIGH);
}

Serial.print("\n");

Serial.print("Temperature: ");
Serial.println(temp);
delay(200);

  if (temp >= 32)
{
 Serial.print("Hot - Stay Hydrated! ");
  digitalWrite(Rpin, HIGH);
  delay(500);
  digitalWrite(Rpin, LOW);
  delay(500);
  digitalWrite(Rpin, HIGH);
  delay(500);
  digitalWrite(Rpin, LOW);
  delay(500);
  digitalWrite(Rpin, HIGH);
  delay(500);
  digitalWrite(Gpin, LOW);
}
  else if (temp >=22)
{
 Serial.print("Comfortable - Wear Sunscreen!");
  digitalWrite(Rpin, LOW);
  digitalWrite(Gpin, HIGH);
  digitalWrite(Gpin, LOW);
  delay(500);
  digitalWrite(Gpin, HIGH);
  delay(500);
  digitalWrite(Gpin, LOW);
  delay(500);
  digitalWrite(Gpin, HIGH);
  delay(500);
}
  else 
{
 Serial.print("Cool");
  digitalWrite(Rpin, LOW);
  digitalWrite(Gpin, HIGH);
  digitalWrite(Gpin, LOW);
  delay(500);
  digitalWrite(Gpin, HIGH);
  delay(500);
  digitalWrite(Gpin, LOW);
  delay(500);
  digitalWrite(Gpin, HIGH);
  delay(500);
}



Serial.print("\n");  
Serial.print("\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\");  
Serial.print("\n");  
Serial.print("\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\");  
Serial.print("\n");  
Serial.print("\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\");  
Serial.print("\n"); 





  
}

```

# **Lessons Learned**