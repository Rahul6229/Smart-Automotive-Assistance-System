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
#include <ESP32Servo.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// =====================================
// 1. LCD SETUP
// =====================================

// Common I2C address: 0x27
// If LCD does not display, try 0x3F
LiquidCrystal_I2C lcd(0x27, 16, 2);

// =====================================
// 2. PIN DEFINITIONS
// =====================================

// LDR and Headlights
const int LDR = 34;
const int LED1 = 16;
const int LED2 = 17;
const int LED3 = 4;

// Rain Sensor and Wiper
const int rainSensor = 35;
const int servoPin = 13;

Servo wiperServo;

int rainValue = 0;
int wiperAngle = 0;
int direction = 1;
int rainDelay = 0;

unsigned long previousTime = 0;

// PIR and Buzzer
const int PIR = 27;
const int Buzzer = 25;

// Ultrasonic
const int Trig = 18;
const int Echo = 19;

long duration;
int distance;

// =====================================
// 3. SENSOR THRESHOLDS
// =====================================

const int lightThreshold = 2000;
const int rainLow = 1200;
const int rainHigh = 2800;
const int warningDistance = 50;

// =====================================
// 4. LCD SCREEN CONTROL
// =====================================

int screenNumber = 0;

unsigned long previousLCDTime = 0;

const unsigned long lcdInterval = 2000;

// =====================================
// 5. SETUP
// =====================================

void setup() {

  Serial.begin(115200);

  // LCD initialization
  Wire.begin(21, 22);

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("SMART AUTOMOTIVE");

  lcd.setCursor(0, 1);
  lcd.print("SYSTEM STARTING");

  delay(2000);

  // LDR and LEDs
  pinMode(LDR, INPUT);

  pinMode(LED1, OUTPUT);
  pinMode(LED2, OUTPUT);
  pinMode(LED3, OUTPUT);

  // Rain Sensor and Servo
  pinMode(rainSensor, INPUT);

  wiperServo.setPeriodHertz(50);
  wiperServo.attach(servoPin, 500, 2400);
  wiperServo.write(0);

  // PIR and Buzzer
  pinMode(PIR, INPUT);
  pinMode(Buzzer, OUTPUT);

  // Ultrasonic
  pinMode(Trig, OUTPUT);
  pinMode(Echo, INPUT);

  digitalWrite(Trig, LOW);

  lcd.clear();

  Serial.println("Smart Automotive Assistance System");
  Serial.println("ESP32 Started Successfully");

}

// =====================================
// 6. MAIN LOOP
// =====================================

void loop() {

  // MODULE 1: AUTOMATIC HEADLIGHTS

  int lightValue = analogRead(LDR);

  bool headlightsON = (lightValue > lightThreshold);

  digitalWrite(LED1, headlightsON ? HIGH : LOW);
  digitalWrite(LED2, headlightsON ? HIGH : LOW);
  digitalWrite(LED3, headlightsON ? HIGH : LOW);


  // MODULE 2: AUTOMATIC WIPER

  rainValue = analogRead(rainSensor);

  if (rainValue < rainLow) {

    rainDelay = 0;

    wiperAngle = 0;
    direction = 1;

    wiperServo.write(0);

  }
  else if (rainValue < rainHigh) {

    rainDelay = 80;

  }
  else {

    rainDelay = 20;

  }

  if (rainDelay > 0) {

    if (millis() - previousTime >=
        (unsigned long)rainDelay) {

      previousTime = millis();

      wiperAngle += direction * 5;

      if (wiperAngle >= 90) {
        wiperAngle = 90;
        direction = -1;
      }

      if (wiperAngle <= 0) {
        wiperAngle = 0;
        direction = 1;
      }

      wiperServo.write(wiperAngle);
    }
  }


  // MODULE 3: PIR MOTION DETECTION

  int motionData = digitalRead(PIR);


  // MODULE 4: ULTRASONIC DETECTION

  digitalWrite(Trig, LOW);
  delayMicroseconds(2);

  digitalWrite(Trig, HIGH);
  delayMicroseconds(10);

  digitalWrite(Trig, LOW);

  duration = pulseIn(Echo, HIGH, 25000);

  if (duration == 0) {
    distance = -1;
  }
  else {
    distance = duration * 0.0343 / 2;
  }


  // MODULE 5: BUZZER ALERT

  bool buzzerON = false;

  if (motionData == HIGH) {

    tone(Buzzer, 1500);
    buzzerON = true;

  }
  else if (distance > 0 && distance <= 20) {

    tone(Buzzer, 2000);
    buzzerON = true;

  }
  else if (distance > 20 &&
           distance <= warningDistance) {

    tone(Buzzer, 1500);
    buzzerON = true;

  }
  else {

    noTone(Buzzer);

  }


  // MODULE 6: LCD DISPLAY

  if (millis() - previousLCDTime >= lcdInterval) {

    previousLCDTime = millis();

    screenNumber++;

    if (screenNumber > 3) {
      screenNumber = 0;
    }

    lcd.clear();

    // SCREEN 1: HEADLIGHT

    if (screenNumber == 0) {

      lcd.setCursor(0, 0);
      lcd.print("HEADLIGHT SYSTEM");

      lcd.setCursor(0, 1);
      lcd.print("LDR:");
      lcd.print(lightValue);

      lcd.print(" ");

      lcd.print(headlightsON ? "ON" : "OFF");

    }

    // SCREEN 2: WIPER

    else if (screenNumber == 1) {

      lcd.setCursor(0, 0);
      lcd.print("WIPER CONTROL");

      lcd.setCursor(0, 1);

      lcd.print("Rain:");

      lcd.print(rainValue);

      lcd.print(" ");

      if (rainDelay == 0) {
        lcd.print("OFF");
      }
      else if (rainDelay == 80) {
        lcd.print("SLOW");
      }
      else {
        lcd.print("FAST");
      }

    }

    // SCREEN 3: PIR AND BUZZER

    else if (screenNumber == 2) {

      lcd.setCursor(0, 0);
      lcd.print("PIR:");

      lcd.print(motionData == HIGH ?
                "MOTION DETECTED" : "NO MOTION");

      lcd.setCursor(0, 1);

      lcd.print("BUZZER:");

      lcd.print(buzzerON ? "ON" : "OFF");

    }

    // SCREEN 4: ULTRASONIC

    else if (screenNumber == 3) {

      lcd.setCursor(0, 0);
      lcd.print("OBSTACLE DIST");

      lcd.setCursor(0, 1);

      if (distance == -1) {

        lcd.print("Out of range");

      }
      else {

        lcd.print(distance);
        lcd.print(" cm ");

        if (distance <= 20) {
          lcd.print("DANGER");
        }
        else if (distance <= warningDistance) {
          lcd.print("NEAR");
        }
        else {
          lcd.print("SAFE");
        }

      }

    }

  }


  // MODULE 7: SERIAL MONITOR

  Serial.print("LDR: ");
  Serial.print(lightValue);

  Serial.print(" | Rain: ");
  Serial.print(rainValue);

  Serial.print(" | PIR: ");
  Serial.print(motionData);

  Serial.print(" | Distance: ");
  Serial.print(distance);

  Serial.print(" | Buzzer: ");
  Serial.println(buzzerON ? "ON" : "OFF");

  delay(50);

}
