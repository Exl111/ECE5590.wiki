# Objectives

Adafruit Visualization of the IoT sensors for professional looks

## Team Members
* Jarar Bangash
* Emmanuel Lagamon
* Sushant Acharya
* Anshit Saxena

## Tasks

Making a Weather station
Communicating the sensor data to Adafruit and MIT app inventor app on a mobile device

##  Sensors

**DHT-22 and DHT-11 Temperature-Humidity Sensor**: This sensor allows us to read the temperature readings of our surroundings dynamically, with readings updating every 2 seconds, outputting either in Celsius, Fahrenheit or Kelvin depending on the formula we apply in our code. It also outputs the humidity of the air, with a value out of 100 to measure the % of water in the air. Using this allows us to monitor both short and long-term changes in humidity temperature.

**MQ-7 Sensor**: This allows us to measure and record changes in carbon monoxide (CO) at concentrations from 10 to 10,000 ppm. Due to this, we can be alerted of high levels of CO in the atmosphere. It consumes less than 150mA at 5 V.

## Modules
**HC-05 Module**: This allows our Arduino to communicate with a smartphone using Bluetooth. Its range is about 100 meters. It consumes 30mA at 5V.

## MIT App Inventor
This is used to make the companion app for the project. With the app inventor, we can make utilization of various data provided by the sensor and display it on our app in the smartphone.

## Adafruit Dashboard
The Adafruit Dashboard allows you to visualize data that we received from various Arduino sensors through the Raspberry Pi.


## Process
For the project we first started on the circuit. The circuit portion was easy as it consisted of the things we did in the previous ICPs. We started with interfacing the Raspberry Pi and Arduino. Then we connected the various sensors(temperature, humidity) and Bluetooth module with the Arduino. With everything set up, we simultaneously started working on the code for Arduino, MIT app inventor and Adafruit. With everything set up, we uploaded the code to Arduino. We were able to see the outputs in the serial monitor. We pulled the data from the serial monitor to the Raspberry Pi and then visualized it in the Adafruit. Simultaneously, we were able to connect with the Bluetooth module using our MIT companion app and see the data from the sensors in the smartphone.    

## Screenshots
### Adafruit Visualization
![](https://github.com/saxena-anshit/IOT_RobotProgramming_Summer2020/blob/master/Project%20Based%20Exam/Screenshots/Adafruit%20SS.PNG)
### MIT App
![](https://github.com/saxena-anshit/IOT_RobotProgramming_Summer2020/blob/master/Project%20Based%20Exam/Screenshots/MIT%20app%20frontend.JPG)
![](https://github.com/saxena-anshit/IOT_RobotProgramming_Summer2020/blob/master/Project%20Based%20Exam/Screenshots/MIT%20app%20backend.JPG)
### Sensor Connections
![](https://github.com/saxena-anshit/IOT_RobotProgramming_Summer2020/blob/master/Project%20Based%20Exam/Screenshots/Arduino%20Sensor%20connections.jpg)
### ThingSpeak Visualizations
![](https://github.com/saxena-anshit/IOT_RobotProgramming_Summer2020/blob/master/Project%20Based%20Exam/Screenshots/Screenshot_20200705-212607.jpg)



## Challenges Faced
The project had its fair share of problems and issues that we had to deal with. The main problem we faced was we were not able to work together physically due to the social distancing situation, as working together closely would have sped up the process, as well as using the same equipment at the same time.

In addition to that we all lacked all the hardware requirements and the complete set of equipment were divided among the various members. The Bluetooth and WiFi module were giving us issues all along. While the WiFi module caused us the same problems as it had in ICP’s 2, 3 and 6, which we collectively solved again quicker, we had different bluetooth modules between us which made collective work more difficult. In addition, some of our bluetooth modules were faulty or did not connect to the Arduino at all.

The coding portion was relatively easier with just minor issues setting us back. We made use of various online resources to solve it.

## Video Links

Video for MIT app - https://drive.google.com/file/d/10gXDbgDqeh1HtwKM735snf0mC1iFIgVC/view?usp=sharing

Video for adafruit visualization - 

##Video 1
https://drive.google.com/file/d/198v6cB1NW0H4_vGpzfDihfNQ2co5koV4/view?usp=sharing

##Video 2 
https://drive.google.com/file/d/19GrTJ3CWY4vOrqutjOMujBxUjivtzeU6/view?usp=sharing

##Video 3
https://drive.google.com/file/d/19LhYwRS3Z1UX-Lw67kxXk5oVwjF7Ow-S/view?usp=sharing


Video for thingspeak visualization - 
https://drive.google.com/file/d/1EyuWs8hx16WfYh5m8WuiYh2SUqKtCgc5/view?usp=sharing





