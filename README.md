# Spring-Damper Measurement System

ESP32 FreeRTOS + `MPU6500` SPI interrupt-driven accelerometer streaming over `AsyncWebSocket` to a live `matplotlib` Python dashboard (Differential Equations course project).

---

## Setup

1. Copy `Spring_damper_measurement_system_main/Credentials.example.h` to `Credentials.h` and set your Wi-Fi SSID and password.
2. Flash `Spring_damper_measurement_system_main/Spring_damper_measurement_system_main.ino` to an ESP32 (`MPU6500_WE`, `ESPAsyncWebServer`, `AsyncTCP`).
3. Run the Python plotter:
   ```bash
   pip install -r requirements.txt
   python Spring_damper_measurement_system_main/Python-dashboard.py
   ```
