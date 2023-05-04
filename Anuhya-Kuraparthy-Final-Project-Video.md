# Automotive Monitoring System 

# Overview
This page provides an overview of Anuhya's contribution to the AESD Final Project: **Automotive Monitoring System**

## Project Goals
The link to the video can be found [here](https://www.youtube.com/watch?v=UX73ZyAjnTo&ab_channel=anuhyareddy).
The video demonstrates:

* Project Overview
* Buildroot setup on Raspberry Pi
* Tasks accomplished by me in each sprint
* Socket communication on server side
* Pressure sensor integration in server
* Working Demo

## Challenges

The challenges faced while implementing this project were:
* Adding Wifi support to Raspberry Pi on Buildroot
* My initial plan to interface the sensor with the I2C-smbus functions did not work out even though I had the appropriate i2c-tools package. To work around this, I used the read, write functions.
* Compensation of the values from BME280 was crucial and I was able to write them from the information in my sources and datasheets.

## Lessons Learned
The most important topics I learned from this project were:
* Building a custom embedded Linux image using Buildroot for target hardware
* Server socket application development for parsing packets
* Adding I2C support to the image
* Developing code to interface sensors via I2C
* Learnt about working in an Agile environment and using Scrum methodology
