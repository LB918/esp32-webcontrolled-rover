# esp32-webcontrolled-rover
Replacing the old microcontroller on a toy RC car with an ESP32, motor driver, and 5V buck-boost regulator so regular double A batteries still work. Allowing the RC car to be controlled via a webpage, potentially introducing alternative input methods such as gyro turning.


## Why I'm building this
The original controller this RC car came with was extremely brittle, the controls felt stiff, and eventually the car would no longer go straight, without any way to slightly turn it, it went from being pretty fun to just annoying. After finding it again a few years later, I thought I could probably improve on it, and after attending a robotics showcase at NMITE, which used educational puzzlebots, I got the idea to use some cheaper, well documented hardware and change out the control method myself, with potential future plans to add more input methods, and autonomous controls.

## Hardware and Costs
* **Microcontroller:** ESP32-S3-DevKitC-1 (N16R8)
* **Motor Driver:** DRV8833 Dual H-Bridge
* **Power Regulator:** 3-15V to 5V DC-DC Buck-Boost Converter
* **Power Source:** Basic 4xAA batteries
* **Mounting Hardware + Wiring:** 5 x 7 cm ELEGOO perfboard, Female-to-Female jumper wires

## Features
* **Controlled via browser:** Almost all devices that have access to WiFi should be able to connect to the RC car and control it via a website using WebSockets. (Currently only planned to support mobile phone browsers)
* **Gyro controls + Digital Steering trim:** Ability to use a phones gyroscope to steer the RC car by tilting the phone, as well as a digital option for straightening the cars steering.

## Progress

#### **Webpage and Code**

- [ ] ESP32 WiFi access point and basic webpage 

- [ ] WebSockets 

- [ ] Arduino code for handling inputs from website 

#### **Hardware**

- [X] Old RC car taken apart 

- [ ] 3D printed parts 

- [ ] ESP32 + Motor driver wiring 

- [ ] Buck-Boost Converter soldering 

- [ ] Battery pack wiring 

#### Comments
3D Printing some of the parts lets me more easily secure things such as the perfboard, as well as any future additions like small cameras, a lidar sensor, or a bigger area to place a more powerful mainboard such as a Raspberry Pi
