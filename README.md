# VEHICLE-ACCIDENT-DETECTION
ESP32 based Vehicle Accident Detection and Alert System
# Vehicle Accident Detection and Alert System

## Project Overview
This project uses ESP32, MPU6050, SW-420, GPS and GSM
to detect a possible vehicle accident and send an alert.

## Hardware Components
- ESP32 DevKit V1
- MPU6050
- NEO-6M GPS
- SIM800L GSM
- SW-420 vibration sensor
- Buzzer
- OLED
- LM2596 Buck Converter

## Software
- Arduino IDE
- ESP32 Board Package

## Working
1. Sensors monitor vehicle motion.
2. ESP32 processes the sensor readings.
3. When the programmed accident condition is detected,
   the buzzer is activated.
4. GPS obtains the location.
5. GSM sends an alert message.

