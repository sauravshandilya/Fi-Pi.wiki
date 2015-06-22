Welcome to the Fi-Pi wiki!

#### 1. Introduction

This project aims at controlling Firebird-V robot with Raspberry Pi.

#### 2. Hardware Requirement 

1. Firebird-V ATmega2560 robot
2. Raspberry Pi 1 (Tested)
3. USB cable
4. WiFi dongle/Lan cable for connectivity
5. PC/Laptop

#### 3. Software Requirement

1. Firebird-V code written in C. Using ATMEL STUDIO 6.2
2. Raspberry Pi code is written in python 2.7.3
3. MobaxTerm for making SSH and FTP connections
4. Notepad++ for writing python code

#### 4. System Description

#### 5. Usage Instructions 
Assuming: Raspberry Pi is connected to a Network along with PC/Laptop. 

1. Download python and firebird code on PC/Laptop.
2. Load firebird code on the robot
3. From PC ping to raspberry pi - make sure ip address is correct
4. Open MobaxTerm and establish an SSH connection
5. On Raspberry Pi browse to folder where project is created
6. Drag and drop file from PC/Laptop into Raspberry Pi project folder
7. Your folder must have FiPi library.
8. In terminal window browse to project folder and type `sudo python sample_experiment.py`
9. Prompt will ask for user input. Enter numbers from 0-5 to test different hardwares
