# Objectives
An End to End system for visualizing sensor data on node red platform

## Team Members
* Jarar Bangash - https://github.com/Jarar14/IoT-Robotics-CS490
* Emmanuel Lagamon - https://github.com/Exl111/ECE5590
* Sushant Acharya - https://github.com/ayrahca007/cs-490-IoT
* Anshit Saxena - https://github.com/saxena-anshit/IOT_RobotProgramming_Summer2020

## Roles and Responsibilities
| Team members | Responsibilities |
| ------------ | -------------- |
| Jarar Bangash | Sending data to Node Red, Twitter and Gmail |
| Emmanuel Lagamon | Interfacing arduino and Raspberry Pi, Scripting and Report | 
| Sushant Acharya | Sending data to Node Red, Twitter and Gmail |
| Anshit Saxena | Interfacing arduino and Raspberry Pi, Scripting and Report |

## Tasks
Send sensor data from arduino to node red dashboard through raspberry pi
Post sensor data to twitter
Get Gmail notifications of the data from node red


## Tools and Technologies
**DHT-22 or DHT-11 Temperature-Humidity Sensor**

**MQ-7 Sensor**

**Arduino**

**Raspberry Pi**

**Node Red**

**Twitter API**

## Process

A code is uploaded to Arduino MEGA2560 that allows it to use sensors (DHT11 and MQ Sensor) to detect the temperature, humidity and air quality of the room. The values are then stored in a text file using a python code in Raspberry Pi. The text file is then read by Node-red which distributes the sensor values to three separate gauges in the dashboard (Temp, Humidity, Air Quality). Simultaneously, an email and a tweet is sent out with the sensor values as notifications.

## Screenshots
![](https://github.com/Exl111/ECE5590/blob/master/Exam%202/20200726_212630.jpg)
 Arduino MEGA connections

![](https://github.com/Exl111/ECE5590/blob/master/Exam%202/20200726_213947.jpg)
Arduino to Pi Connection

![](https://github.com/Exl111/ECE5590/blob/master/Exam%202/NodeRed%20Flow%20pic.PNG)
Node-Red

![](https://github.com/Exl111/ECE5590/blob/master/Exam%202/Node%20Red%20Dashboard.PNG)
Node Red Dashboard

![](https://github.com/Exl111/ECE5590/blob/master/Exam%202/TwitterPicture.PNG)
Twitter Feed

![](https://github.com/Exl111/ECE5590/blob/master/Exam%202/Email%20Picture.PNG)
Email Notification 



## Challenges Faced

The main challenge faced in this test was that Node-Red was not able to connect to the serial port. After hours of scouring the net for solutions, we decided to bypass the serial port by using a python code to create an output file which Node-Red was able read in without any problems.

## Video Link

https://drive.google.com/file/d/1Chbn_Qe-WVotA2m9vPeSwpk6ty1bL-T5/view?usp=sharing

