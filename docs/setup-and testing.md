
# Setup and Testing Guide

## 1. Introduction

This document explains the development environment, hardware setup, and testing procedures for the Smart Attendance System.

## 2. Development Requirements

### Hardware
- AI Thinker ESP32-CAM
- ESP32 DevKit
- RC522 RFID Reader
- Compatible RFID cards
- USB-to-Serial programmer (FTDI)
- Suitable power supply

### Software
- Arduino IDE
- Python
- OpenCV
- InsightFace
- ONNX Runtime
- Git

## 3. ESP32-CAM Setup

1. Install Arduino IDE.
2. Install the ESP32 board package.
3. Select the AI Thinker ESP32-CAM board.
4. Connect the camera module using a suitable USB-to-Serial programmer.
5. Upload the camera test firmware.
6. Verify successful camera initialization and image capture.

## 4. RFID Module Setup

1. Connect the RC522 module to the ESP32 DevKit using SPI.
2. Ensure the module receives the correct 3.3V supply.
3. Upload the RFID test firmware.
4. Scan a compatible RFID card.
5. Verify that the card UID is displayed.

## 5. Face Recognition Setup

The current face recognition implementation runs on a Windows laptop.

Required technologies:
- Python
- OpenCV
- InsightFace
- ONNX Runtime

The InsightFace buffalo_l model has been loaded successfully during development.

Student registration and live recognition have been tested locally.

## 6. Testing Procedures

### Camera Testing
- Verify camera initialization.
- Capture an image.
- Check image output.

### RFID Testing
- Verify SPI communication.
- Scan RFID cards.
- Confirm UID detection.

### Face Recognition Testing
- Register a test student.
- Run live face recognition.
- Verify recognition results.

### Integrated System Testing
- Test RFID identification.
- Trigger camera capture.
- Process the captured image.
- Verify identity.
- Confirm attendance recording.

## 7. Current Limitations

- Complete hardware integration is pending.
- The current face recognition implementation requires a laptop.
- Automated attendance recording is still under development.
- Battery and power management design is not finalized.

## 8. Testing Status

Individual camera, RFID, and laptop-based face recognition tests have been performed.

Complete end-to-end system testing remains pending.
