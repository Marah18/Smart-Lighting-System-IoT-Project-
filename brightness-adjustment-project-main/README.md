# Smart Lighting System (IoT Project)

## Overview
This project is an IoT-based smart lighting system designed to improve energy efficiency and safety in outdoor areas such as roads and pedestrian/cycle paths. The system automatically adjusts lighting intensity based on environmental conditions using sensors.

## Features
- Automatic brightness control based on sensor data  
- Motion and distance detection  
- Light level monitoring (LDR sensor)  
- Real-time processing using ESP32  
- Wireless communication via ESP-NOW and LoRa (TTN)

## Technologies Used
- ESP-IDF  
- C Programming Language  
- FreeRTOS  
- Visual Studio Code  
- ESP32 LoRa Heltec V2  
- The Things Network (TTN)

## Hardware Components
- ESP32 LoRa Heltec V2 microcontroller  
- Ultrasonic sensor  
- LDR sensor  
- LEDs  
- Breadboard and wires  

## Working Principle
The system reads data from light and distance sensors. Based on the environmental conditions, the ESP32 automatically adjusts LED brightness. Data can also be sent wirelessly to other devices or TTN using LoRa and ESP-NOW.

## Development Approach
The project was developed using an iterative sprint-based method, allowing continuous testing and improvement. C language was used for low-level hardware control and efficient performance in embedded systems.