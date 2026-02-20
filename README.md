# Low-Cost Robotic Arm with Machine Learning

## Overview
This project presents a 6-DOF robotic arm designed using CATIA V5 and fabricated using 3D printing (PLA material).  
The system integrates an Arduino Uno for motion control and an ESP32-CAM module for real-time object detection using Edge Impulse.

## Key Features
- 6 Degrees of Freedom (4 Servo + 1 Stepper Base Rotation)
- Designed in CATIA V5
- Fabricated using 3D printing (30% infill, 0.28mm layer height)
- Real-time object detection using ESP32-CAM
- Edge Impulse Machine Learning model (FOMO - MobileNet V2)
- Integrated power management using buck converters

## Hardware Components
- Arduino Uno (ATmega328P)
- ESP32-CAM
- PCA9685 Servo Driver (I2C)
- A4988 Stepper Driver
- 4x Servo Motors (30kg, 25kg, SG90)
- Stepper Motor (Base Rotation)
- 12V Power Supply with Buck Converters (5V & 6V output)

## Machine Learning Performance
- F1 Score: 98.1%
- Inference Time: 982 ms
- Peak RAM Usage: 235.5 KB
- Flash Usage: 64.3 KB
- Model trained using Edge Impulse (Grayscale optimization)

## System Architecture
1. ESP32-CAM captures image
2. Edge Impulse model performs object detection
3. Detected object triggers control signals
4. Arduino controls servos and stepper motors

## Repository Contents
- Arduino control code
- ESP32-CAM inference code
- Edge Impulse integration files

⚠️ CAD and STL files are not publicly available.

## Author
Varun Maddu  
M.Tech Robotics & Automation
