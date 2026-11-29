# OV5640 Test Code (ESP32-S3)

A minimal bring-up sketch that **initializes the OV5640 camera** on the ESP32-S3 and loads its **autofocus firmware**. Use it to confirm the camera is wired correctly and responding before adding streaming or image processing.

---

## What it does

- Builds the `camera_config_t` and initializes the **OV5640** sensor via `esp_camera`.
- Loads the autofocus engine with the [`ESP32_OV5640_AF`](https://github.com/0015/ESP32-OV5640-AF) library.
- Reports status over serial so you can verify init success and capture a frame.

## Tech stack

| | |
|---|---|
| MCU | ESP32-S3 (with PSRAM) |
| Camera | OV5640 (autofocus) |
| Libraries | `esp_camera`, `ESP32_OV5640_AF` |
| IDE | Arduino IDE (ESP32 board support) |

## Project structure

```
OV5640_Test_Code_Esp32_S3.ino   Camera config + init + autofocus load, serial status
```

## Getting started

1. Select an ESP32-S3 board with PSRAM enabled.
2. Install `ESP32_OV5640_AF` and match the camera pin definitions to your board.
3. Upload and open the serial monitor at 115200 to confirm the camera initializes.

## Notes

- Bench/test utility — the first step before the [video-feed test](https://github.com/MwarandusLab/OV5640_Video_Test_Feed_Esp32_S3) or any vision project.

---

© MwarandusLab. All rights reserved.
