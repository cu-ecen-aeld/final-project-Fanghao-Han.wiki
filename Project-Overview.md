# Overview

**Goal**: The purpose of this project is to develop an **air cooling system prototype**. The system includes a client (Raspberry Pi) and a server (Linux PC). Client will control a fan's status based on real-time temperature reading, and display the temperature at the same time. 

The project will use the socket program for the communication between pi and virtual machine.

## Diagrams
Drawings are powered by draw.io, circuito.io.

### System Block Diagram
![System Block Diagram](https://github.com/cu-ecen-5013/final-project-Fanghao-Han/blob/main/block%20diagram.JPG)

### Hardware Setup
![Hardware Setup](https://github.com/cu-ecen-5013/final-project-Fanghao-Han/blob/main/hardware%20setup.JPG)

# Target Build System
Buildroot release 2020.02.x 

# Hardware Platform

This project will be designed on **Raspberry Pi 3B+** as a client, with other peripherals listed below.
* dht11 - Temperature sensor, this is where the data comes from.
* 5V fan, PNP transistor - fan system, will be controlled via GPIO
* LCD 1602 - Display temp, humidity, and fan status.

# Open Source Projects Used
N/A

# Previously Discussed Content

* socket programming

# New Content

* Buildroot on raspberry pi
* One-wire, Serial M2M communication protocols


# Shared Material
N/A

# Source Code Organization

Buildroot Repository at [Buildroot repo](https://github.com/cu-ecen-5013/assignment-4-Fanghao-Han)
Application code will be hosted at [App. repo](https://github.com/cu-ecen-5013/final-project-Fanghao-Han/tree/main)

# Group Overview
N/A

# Schedule Page
* [Project-Schedule](https://github.com/cu-ecen-5013/final-project-Fanghao-Han/wiki/Project-Schedule)