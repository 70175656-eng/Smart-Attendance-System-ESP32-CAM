Smart Attendance System using ESP32-CAM, RFID & AI
An IoT-based Smart Attendance System designed to automate student attendance through RFID identification and AI-powered face recognition.
Project Status: Under Development
1. Project Overview
The Smart Attendance System aims to provide an automated and reliable attendance solution by combining embedded systems, RFID technology, computer vision, and digital record management.
The system uses an ESP32-based hardware setup to identify students through RFID cards and capture their images for facial verification.
2. Main Objectives
Automate student attendance recording.
Identify students using RFID cards.
Verify student identity through facial recognition.
Maintain digital attendance records.
Reduce manual attendance errors and proxy attendance.
Develop a compact and portable embedded system.
3. Hardware Components
Component
Purpose
AI Thinker ESP32-CAM
Image capture
ESP32 DevKit
RFID communication and system control
RC522 RFID Module
RFID card identification
18650 Battery Cells
Portable power supply
Buck / DC-DC Converter
Voltage regulation
Push Button
Manual image capture trigger
Veroboard
Hardware assembly

Final hardware configuration and power design are still being developed.
4. Software & Technologies
Embedded C/C++
Arduino IDE
Python
OpenCV
InsightFace
ONNX Runtime
Git & GitHub
5. System Architecture
The proposed system consists of separate hardware and software modules:
The ESP32 DevKit communicates with the RC522 RFID reader.
The RFID card provides the student's identification.
The ESP32-CAM captures the student's image.
Python-based facial recognition processes the captured image.
The system compares the detected face with registered student data.
Attendance recording and database integration will be implemented as development progresses.
6. Current Development Progress
[x] ESP32-CAM camera initialization and image capture tested.
[x] RC522 RFID reader tested with ESP32 DevKit.
[x] Python environment configured.
[x] InsightFace model successfully loaded.
[x] Initial student face registration tested.
[x] Laptop-based face recognition tested.
[x] ESP32-CAM and RFID communication integration.
[x] Complete automated attendance workflow.
[x] Database and attendance record integration.
[x] Portable power system.
[x] Final hardware assembly and testing.
7. Repository Structure
Smart-Attendance-System-ESP32-CAM/
│
├── README.md
├── .gitignore
├── docs/
├── firmware/
│   ├── esp32-cam/
│   └── esp32-rfid-devkit/
├── face-recognition/
├── backend/
├── hardware/
├── data/
├── tests/
└── media/

8. Privacy & Security
This project may process biometric information. Student photographs, facial embeddings, personal records, passwords, and API credentials must not be uploaded to this public repository.
9. Future Improvements
Fully automated attendance workflow.
Laptop-independent operation.
Secure database integration.
Improved face verification reliability.
Portable battery-powered hardware.
Attendance reporting and monitoring interface.
10. Project Information
Project Name: Smart Attendance System
Platform: ESP32-CAM & ESP32 DevKit
Domain: Embedded Systems, IoT, RFID & Artificial Intelligence
Development: Ongoing

This repository documents the development, implementation, testing, and future improvements of the Smart Attendance System.

