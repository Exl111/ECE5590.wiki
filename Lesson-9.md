# Introduction
For the ICP 9, we had to integrate Node-red on Raspberry pi and perform some of the task we previously performed using Arduino.

# Team Members
* [Jarar Bangash](https://github.com/Jarar14/IoT-Robotics-CS490)
* [Emmanuel Lagamon](https://github.com/Exl111/ECE5590)
* [Sushant Acharya](https://github.com/ayrahca007/cs-490-IoT)
* [Anshit Saxena](https://github.com/saxena-anshit/IOT_RobotProgramming_Summer2020)

# Objectives
* Connect raspberry pi to a LED and turn it on and off through node-red.
* Adjust the above so that a tactile button turns on and off the LED.
* Connect a temperature sensor to the raspberry pi and display result.
* Tweet the result through raspberry pi

# Process
Since we already had raspberry pi set up, we just had to install node-red on it. We also installed the raspberry pi gpio nodes from the node red palette. We set up the circuit board as shown in the lecture and designed the flow similarly as well. When deployed, we injected on to turn on the LED and off to turn it off.

## Node-Red Setup for LED
![](https://i.ibb.co/LdGsTmN/Untitled.png)

Firstly we connected an LED and button to the Raspberry pi through a breadboard, enabling us to turn on and off the LED through Node Red, and if it was turned on through Node red, then we could hold the button down to turn the LED off. This allows for easy control of the LED, and any part we can attach to the breadboard in the same way. 

For the second part we interfaced a DHT temperature and humidity sensor with Raspberry Pi. First, we displayed the result directly into the node-red dashboard and then directly to twitter through the node-red as well.

## LED Button Setup
![](https://i.ibb.co/xsL8hpG/setup.jpg)

## Circuit Setup
![](https://github.com/ayrahca007/cs-490-IoT/blob/master/ICP%209/Screenshot/20200712_195402.jpg)


## Node-Red setup for DHT
![](https://github.com/ayrahca007/cs-490-IoT/blob/master/ICP%209/Screenshot/20200712_194942.jpg)

## Dashboard
![](https://github.com/ayrahca007/cs-490-IoT/blob/master/ICP%209/Screenshot/20200712_194920.jpg)

## Node-Red setup for Twitter
![](https://github.com/ayrahca007/cs-490-IoT/blob/master/ICP%209/Screenshot/20200712_194953.jpg)

## Twitter Screenshot
![](https://github.com/ayrahca007/cs-490-IoT/blob/master/ICP%209/Screenshot/twitter%20screenshot.png)


 

# Video Link
https://youtu.be/DuZ3IZcXk54
https://www.youtube.com/watch?v=qfwcMDb5Qug


