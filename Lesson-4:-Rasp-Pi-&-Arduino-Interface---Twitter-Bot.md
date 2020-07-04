# Arduino Twitterbot
# Description

This project delved into a Arduino-integrated Raspberry Pi project, with a light sensor connected to the Arduino with it's readings then transmitted to the Raspberry Pi. The Pi then uses the Twitter API on Python to upload the sensor data to Twitter. An additional program allows us to upload images to Twitter as well.

The related code is available on this Github repository (Arduino Twitterbot), with comments to illustrate the function of each section
## Team: Jarar, Sushant, Anshit, Emmanuel
## Equipment:
* Arduino Uno R3
* Raspberry Pi
* Monitor, HDMI cable, and R.Pi connecting cable
* Breadboard and wires
* Light sensor (3-pin)
## Screenshots
![](https://i.ibb.co/mSRz4SK/twit.png)
### Resources Used
https://twython.readthedocs.io/en/latest/usage/advanced_usage.html https://www.instructables.com/id/Raspberry-Pi-Twitterbot/
### Learnings From This Lesson
This was highly informative as it allowed us to delve into social media API's in order to transmit information in a way I had not used before. While Arduino and light sensors were familiar to me, integrating the Arduino (with serial monitor data) with the Raspberry Pi was tricky, but easily dealt with once the workings of each were better understood.
### Issues With This Lab
While the plan of execution seemed straightforward, working with the Twitter API and manipulating it to read information from an app separate to Python took a moment to work through. However, reading the Serial Monitor on the Arduino using serial data from the designated port proved to be a viable solution, one that worked as long as the serial monitor was unopened throughout the program execution. Finding the most efficient libraries to install on the R.Pi was a good experience in weighing the pros and cons of different libraries available to me.
# Video - https://www.youtube.com/watch?v=9swJZKpY9xo

