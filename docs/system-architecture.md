
# System Architecture

## 1. Introduction

The Smart Attendance System is designed to automate student identification and attendance verification using RFID technology, image capture, and AI-based facial recognition.

## 2. System Modules

### A. RFID Module
- ESP32 DevKit
- RC522 RFID reader
- Reads the student's RFID card UID.
- Sends identification information to the system.

### B. Camera Module
- AI Thinker ESP32-CAM
- OV3660 camera sensor
- Captures the student's image.
- Communicates with the recognition system over Wi-Fi.

### C. Face Recognition Module
- Python
- OpenCV
- InsightFace
- ONNX Runtime
- Processes captured images and compares faces with registered student data.

### D. Attendance Management
- Associates RFID identification with face verification.
- Records attendance after successful verification.
- Database integration is planned.

## 3. Proposed Workflow

1. Student presents an RFID card.
2. ESP32 DevKit reads the card UID.
3. The system initiates image capture.
4. ESP32-CAM captures the student's face.
5. Python-based recognition processes the image.
6. The system verifies the student's identity.
7. Attendance is recorded after successful verification.

## 4. Communication

The ESP32 DevKit and ESP32-CAM are intended to communicate wirelessly over Wi-Fi.

The laptop currently hosts the Python face-recognition software during development.

## 5. Development Architecture

The current implementation uses laptop-based facial recognition. The final objective is to achieve an integrated, portable attendance system without requiring a laptop during normal operation.

## 6. Architecture Status

This document describes the proposed system architecture. Complete hardware and software integration is still in progress.

