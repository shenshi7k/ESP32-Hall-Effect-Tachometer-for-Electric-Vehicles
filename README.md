# ESP32-Hall-Effect-Tachometer-for-Electric-Vehicles
Custom ESP32 tachometer firmware built for our SAE INDIA E-Baja 2026 electric ATV. Calculates real-time motor &amp; wheel RPM using a Hall-effect sensor. Features native 9:1 transmission gear reduction handling and 20% slip correction for accurate telemetry. Optimized with non-blocking interrupts to prevent data drift during high-speed racing
# ESP32 Hall-Effect Tachometer 

Custom ESP32 tachometer firmware built for our SAE INDIA E-Baja 2026 electric ATV. Calculates real-time motor & wheel RPM using a Hall-effect sensor. Features native 9:1 transmission gear reduction handling and 20% slip correction for accurate telemetry. Optimized with non-blocking interrupts to prevent data drift during high-speed racing.

##  Project Background
This custom sensor and firmware package was developed from scratch by **Team Raptor 8.0** for the **SAE INDIA E-Baja 2026** competition. Securing **18th place** in the grueling Endurance event required reliable, real-time data monitoring. Instead of relying on off-the-shelf speedometers, we engineered our own solution to precisely monitor our powertrain's performance under heavy race loads.

##  Key Features
* **Interrupt-Driven Counting:** Uses hardware interrupts on the ESP32 to accurately capture every magnet pass without slowing down the main processor loop.
* **Non-Blocking Logic:** Safely pauses interrupts *only* during the microsecond calculation phase to prevent data corruption/drift over long race durations.
* **Hardware-Specific Math:** Natively handles our custom setup (2 magnets per revolution).
* **Transmission Aware:** Automatically calculates Wheel RPM by dividing the motor RPM by our exact `9.0:1` gear ratio.
* **Slip Correction:** Applies a `20%` slip correction factor to estimate actual ground speed/effective RPM in off-road conditions.

##  Hardware Setup

### Components Used
* **Microcontroller:** ESP32 Development Board
* **Sensor:** Hall-Effect Sensor Module
* **Magnets:** 2x High-Field Neodymium Magnets (mounted 180° apart on the motor shaft)

### Wiring Guide
| Hall Sensor Pin | ESP32 Pin | Note |
| :--- | :--- | :--- |
| **VCC** | `3V3` | Powers the sensor (ensure your sensor supports 3.3V) |
| **GND** | `GND` | Common ground |
| **DATA (OUT)** | `GPIO 32` | Configured with `INPUT_PULLUP` in code |

## 🚀 How to Use

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/shenshi7k/ESP32-Hall-Tachometer.git](https://github.com/shenshi7k/ESP32-Hall-Tachometer.git)
