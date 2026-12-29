# Smart-Automotive-Assistance-System
Smart automotive assistance system for improved driver awareness and vehicle safety
# Smart Automotive Assistance System 🚗

## Project Overview

The **Smart Automotive Assistance System for Improved Driver Awareness and Vehicle Safety** is an IoT-based project developed using the ESP32 microcontroller.

The system integrates multiple sensors to improve driver awareness and vehicle safety through automatic headlights, automatic windshield wipers, motion detection, and obstacle detection with buzzer alerts.

## Objectives

- Improve driver awareness and vehicle safety.
- Automatically control headlights based on surrounding light intensity.
- Control windshield wipers according to rainfall intensity.
- Detect motion using a PIR sensor.
- Detect nearby obstacles using an ultrasonic sensor.
- Provide real-time alerts through a buzzer.
- Display sensor readings and system status on an LCD.

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32 | Main controller |
| LDR Sensor | Light intensity detection |
| LEDs (3) | Automatic headlights |
| Rain Sensor | Rainfall detection |
| Servo Motor | Windshield wiper movement |
| PIR Sensor | Motion detection |
| Ultrasonic Sensor (HC-SR04) | Obstacle detection |
| Buzzer | Warning alerts |
| 16×2 I2C LCD | Status display |
| Jumper Wires | Circuit connections |
| Breadboard | Circuit assembly |

## Software Requirements

- Arduino IDE
- ESP32 Board Package
- ESP32Servo Library
- Wire Library
- LiquidCrystal_I2C Library
- Embedded C / Arduino Programming

## System Modules

### 1. Automatic Headlight Control
The LDR sensor measures surrounding light intensity. When the sensor reading crosses the configured threshold, the three LEDs turn ON. Otherwise, they remain OFF.

### 2. Automatic Windshield Wiper
The rain sensor detects rainfall intensity and controls the servo motor.

- No Rain: Wiper OFF
- Light Rain: Slow Wiper Movement
- Heavy Rain: Fast Wiper Movement

### 3. PIR Motion Detection
The PIR sensor detects movement in its sensing area. When motion is detected, the buzzer provides an alert.

### 4. Ultrasonic Obstacle Detection
The HC-SR04 ultrasonic sensor measures the distance between the vehicle and nearby obstacles.

- Above 50 cm: SAFE
- 21–50 cm: NEAR
- 20 cm or below: DANGER

### 5. Buzzer Alert System
The buzzer provides audible warnings based on PIR motion detection and obstacle distance.

### 6. LCD Display
The 16×2 I2C LCD displays four rotating screens:

- Headlight System Status
- Wiper Control Status
- PIR Motion and Buzzer Status
- Obstacle Distance and Warning Status

## Pin Configuration (ESP32)

| Component | ESP32 Pin |
|---|---|
| LDR | GPIO 34 |
| LED 1 | GPIO 16 |
| LED 2 | GPIO 17 |
| LED 3 | GPIO 4 |
| Rain Sensor | GPIO 35 |
| Servo Motor | GPIO 13 |
| PIR Sensor | GPIO 27 |
| Buzzer | GPIO 25 |
| Ultrasonic TRIG | GPIO 18 |
| Ultrasonic ECHO | GPIO 19 |
| LCD SDA | GPIO 21 |
| LCD SCL | GPIO 22 |

## Working Principle

The ESP32 continuously reads data from the connected sensors and processes the readings according to predefined threshold values.

Based on the sensor inputs, it controls the headlights, windshield wiper, and buzzer. The LCD displays the current operating conditions, while the Serial Monitor provides sensor readings for testing and debugging.

## How to Run the Project

1. Install Arduino IDE on your computer.
2. Install the ESP32 board package.
3. Install the required libraries.
4. Connect the sensors and other components according to the pin configuration.
5. Open the project source code (`Smart_Automotive_Assistance_System.ino`).
6. Select your ESP32 board and the correct COM port.
7. Compile and upload the code.
8. Monitor the system using the LCD and Serial Monitor.

## Applications

- Smart automotive safety systems
- Driver assistance systems
- Obstacle warning systems
- Automatic vehicle lighting
- Rain-sensing windshield wipers

## Future Enhancements

- IoT-based vehicle monitoring using Blynk.
- Mobile notifications for safety alerts.
- GPS-based vehicle tracking.
- Advanced obstacle detection.
- Integration of additional driver assistance features.

## Project Information

**Project Title:** Development of a Smart Automotive Assistance System for Improved Driver Awareness and Vehicle Safety

**Platform:** ESP32

**Programming Language:** Embedded C (Arduino Framework)

**Domain:** Internet of Things (IoT) and Automotive Safety

---

**Developed as a Final Year Major Project.**
