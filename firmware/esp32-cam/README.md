# ESP32-CAM Firmware

## 1. Overview

This module is responsible for capturing student images using the AI Thinker ESP32-CAM.

## 2. Hardware Specifications

- Board: AI Thinker ESP32-CAM
- Camera Sensor: OV3660
- External PSRAM: Not available on the current module
- Connectivity: Wi-Fi
- Image Capture: Camera interface

## 3. Responsibilities

- Initialize the camera.
- Configure image capture settings.
- Capture student images.
- Communicate captured images to the recognition system.
- Support the RFID-based attendance workflow.

## 4. Development Environment

- Arduino IDE
- ESP32 Arduino Core
- ESP32 Camera Library

## 5. Development Status

- [x] Camera initialization tested.
- [x] Image capture tested.
- [x] Wi-Fi communication integration.
- [x] Image transfer to face recognition software.
- [x] RFID-triggered image capture.
- [x] Complete attendance integration.

## 6. Important Notes

The current ESP32-CAM module does not have external PSRAM. Firmware must use camera configurations compatible with the available memory.

Facial recognition is currently performed on a separate computer using Python and InsightFace.

---

**Status:** Under Development
