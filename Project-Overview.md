# Overview

**Goal and Motivation**: The purpose of this project is to develop an **air cooling system**.The system includes a client (Raspberry Pi) and a server (Linux PC). Client can control a fan's status based on real-time temperature reading, and display the temperature at the same time. Server could read temperature data, and other useful information from client, via a socket communication.

This project is a prototype that the server can collect multiple clients' data. It was designed in only one channel due to the fact that limitation in time and hardware condition. After the final project, I expect to have a deeper understanding of buildroot implementation and socket programming, and it might be valuable to further develop this prototype.


## Diagrams
Drawings are powered by draw.io, circuito.io.

### System Block Diagram
![System Block Diagram](https://github.com/cu-ecen-5013/final-project-Fanghao-Han/blob/main/wiki/block%20diagram.JPG)

### Hardware Setup
![Hardware Setup](https://github.com/cu-ecen-5013/final-project-Fanghao-Han/blob/main/wiki/hardware%20setup.JPG)

# Target Build System
Buildroot release 2020.02.10 

# Hardware Platform

This project will be designed on **Raspberry Pi 3B+** as a client, with other peripherals listed below.
* dht11 - Temperature sensor, this is where the data comes from.
* 5V fan, PNP transistor - fan system, will be controlled via GPIO
* LCD 1602 - Display temp, humidity, and fan status.

# Open Source Projects Used
* [wiring Pi](http://wiringpi.com/)

# Previously Discussed Content

* socket programming

# New Content

* Buildroot on raspberry pi
* One-wire, Serial M2M communication protocols


# Shared Material
N/A

# Source Code Organization

Buildroot Repository at [Buildroot repo](https://github.com/cu-ecen-5013/final-project-Fanghao-Han/tree/main)

Application code will be hosted at [App repo](https://github.com/Fanghao-Han/ecen-5013-final-project-application)

# Group Overview
N/A

# Schedule Page
* [Project-Schedule](https://github.com/cu-ecen-5013/final-project-Fanghao-Han/wiki/Project-Schedule)

# Demo Page
* [Project-Demo](https://github.com/cu-ecen-5013/final-project-Fanghao-Han/wiki/Fanghao's-Final-Project-Video)