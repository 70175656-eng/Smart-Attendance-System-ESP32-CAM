
# Hardware Components Documentation

## 1. AI Thinker ESP32-CAM

**Purpose:** Image acquisition and wireless communication.

- Microcontroller: ESP32
- Camera sensor: OV3660
- Wi-Fi and Bluetooth connectivity
- Used to capture student facial images.
- External PSRAM is not available on our current module.
- Facial recognition is performed separately on a computer during development.

## 2. ESP32 DevKit

**Purpose:** RFID communication and system control.

- Microcontroller: ESP32
- Wi-Fi connectivity
- SPI communication support
- Interfaces with the RC522 RFID reader.
- Intended to coordinate RFID identification with the camera module.

## 3. RC522 RFID Reader

**Purpose:** Student identification through RFID cards.

- Operating frequency: 13.56 MHz
- Communication interface: SPI
- Logic voltage: 3.3V
- Reads RFID card identifiers.
- Connected to the ESP32 DevKit.

## 4. 18650 Lithium-Ion Battery Cells

**Purpose:** Portable power supply.

- Three 18650 cells are planned.
- Battery configuration is not finalized.
- Appropriate battery protection and charging circuitry will be required.
- Final voltage regulation design will depend on the selected battery configuration.

## 5. DC-DC Converter

**Purpose:** Regulated power distribution.

- Intended to provide a suitable regulated supply to the modules.
- Output voltage and current capacity must be verified against actual hardware requirements.
- Final converter selection is pending.

## 6. Push Button

**Purpose:** Manual image capture trigger.

- Used to initiate image capture.
- Will be integrated with the camera control workflow.

## 7. Veroboard

**Purpose:** Hardware assembly.

- Used for mounting and connecting electronic components.
- Supports a compact prototype design.
- Final circuit layout is under development.

## 8. Hardware Integration Status

| Component | Development Status |
|---|---|
| ESP32-CAM | Camera capture tested |
| ESP32 DevKit | RFID reader tested |
| RC522 | Tested with ESP32 DevKit |
| Battery pack | Planned |
| DC-DC converter | Selection pending |
| Push button | Integration pending |
| Veroboard | Assembly pending |

---

**Note:** Final wiring, voltage levels, current requirements, and battery protection must be verified before hardware assembly.

