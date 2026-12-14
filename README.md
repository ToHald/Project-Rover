# Project Rover
The Project Rover is a project which is part of our subject *Embedded Systems* at the university *Hochschule Heilbronn*.

## Introduction
The Project Rover is a motor-driven vehicle that uses chains instead of wheels, which is valled Rover. Those chains are powered by two 12V DC motors which can be controlled by a H-Bridge. 
It uses an Raspberry Pi 2 Model B as its main processing unit with the operating system Raspbian.

The rover is equipped with various sensors, which are used on the one hand to determine its position and secondly to explore the surroundings of the rover.
The used sensors are 6 ultrasonic sensors (three front and rear respectively), which are used for localization and distance detection, in addition to a GPS sensor, which can be used to locate the rover on a map and one temperature sensor that monitos the temperature outside the Rovers. Furthermore we have added an 360° Laser Scanner ([RPLIDAR]), which will be used for autonomous driving in addition to the 6 ultrasonic sensors. Additionally the Rover uses the NoIR camera for the Raspberry Pi to send a video stream of its surroudings.

The Rover will be controlled using an Android application, which communicates with the API of the Rover.


## Hardware
The Rover used several different hardware components:
- Raspberry Pi 2 Model B
- WLAN Dongle
- Modelcraft 12V/DC 5:1 IG320005-3AC21R
- DEOK DC Dual-Motortreiber 3-36V Dual-Way-PWM-Modul mit Bremsfunktion
- NoIR-Camera
- HC-SR04
- Ublox GY-NEO6MV2
- C-Control Temperatursensor DS18S20
- 12V Akkumulator with 5,7 Ah
- Traco TEN 8-1211 DC/DC Spannungswandler

For using this project you will need to use similar hardware components.

## Usage
The Project Rover uses some subcomponents like the wiringPi library and the SDK for the RPLIDAR. These subcomponents have to be either installed or downloaded (dependant of the type of sub component). For more specific instructions on how to prepare the sub components, check the chapter Subcomponents.
First of all you need to clone this repository onto your Rapsberry Pi 2. If you are using a similar pin configuration than we use, you can perform a make to create the needed files.
To install this project from scratch you can run Install.sh and it will install and download all necessary things.


## Subcomponents
The project uses the following subcompoennts.
- wiringPi: Library to use the GPIO Pins in a arduino like way. For more information and installation instructions use the [Installation Instructions][InstallWiringPi]. This library is included in the repository as submodule.
- RPLIDAR SDK
- mjpg_streamer
- ZeroMQ



## Documentation
This project uses doxygen for creating the documentation files.
- Documentation for every method (both in header and c++ file)
