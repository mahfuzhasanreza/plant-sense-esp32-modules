<div align="center">

# PlantSense — ESP32 Modules & Edge Server

**ESP32-CAM and ESP32 hub firmware, plus the Raspberry Pi 5 inference server, for the PlantSense plant disease detection system**

[![ESP32](https://img.shields.io/badge/ESP32-Arduino-E7352C?logo=espressif&logoColor=white)](https://docs.espressif.com/projects/arduino-esp32/)
[![PlatformIO](https://img.shields.io/badge/Build-PlatformIO-F5822A?logo=platformio&logoColor=white)](https://platformio.org)
[![Raspberry Pi 5](https://img.shields.io/badge/Raspberry_Pi-5-A22846?logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/products/raspberry-pi-5/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![TensorFlow Lite](https://img.shields.io/badge/TensorFlow-Lite-FF6F00?logo=tensorflow&logoColor=white)](https://www.tensorflow.org/lite)

[Demo video](https://youtu.be/vgtTrY1KByk) · [Live site](https://yourplantsense.vercel.app) · [REST API](https://plant-disease-detection-server-one.vercel.app/diseases) · [Project page](https://www.mahfuzhasanreza.dev/projects/plantsense)

</div>

---

## Table of contents

- [Overview](#overview)
- [System architecture](#system-architecture)
- [Detection sequence](#detection-sequence)
- [Hardware](#hardware)
- [Wiring](#wiring)
- [UART image protocol](#uart-image-protocol)
- [Device feedback](#device-feedback)
- [Getting started](#getting-started)
- [Edge server API](#edge-server-api)
- [Hub web interface](#hub-web-interface)
- [Model and classes](#model-and-classes)
- [Configuration reference](#configuration-reference)
- [Project structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)
- [Related repositories](#related-repositories)
- [Team](#team)
- [Acknowledgements](#acknowledgements)

## Overview

PlantSense is a low-cost IoT system that photographs a plant leaf, classifies its disease with a ResNet50 model, shows the result on the device, and records every scan in the cloud.

This repository contains the **device side** of the system:

| Component | Code | Role |
| --- | --- | --- |
| **ESP32-CAM** (AI-Thinker) | `src/cam/main.cpp` | Captures a VGA JPEG with the LED flash on request and streams it to the hub over UART. |
| **ESP32 hub** (ESP32-WROOM-32) | `src/hub/main.cpp` | Push-button trigger, receives and verifies the image, uploads it to the Pi over Wi-Fi, shows status and results on an OLED with LEDs and a buzzer. |
| **Edge server** (Raspberry Pi 5) | `pi5_server.py` | FastAPI service that runs the ResNet50 TFLite model, returns the diagnosis and treatment, and forwards the result to the cloud API. |

## System architecture

```mermaid
flowchart LR
    subgraph Device["On-site device"]
        BTN(["Push button<br/>GPIO 14"]) --> HUB
        CAM["<b>ESP32-CAM</b><br/>OV2640 · flash GPIO 4"]
        HUB["<b>ESP32 hub</b><br/>ESP32-WROOM-32"]
        CAM -- "JPEG packet<br/>UART 921 600 baud" --> HUB
        HUB -- "'C' capture command" --> CAM
        HUB --> OLED["OLED 128×64<br/>SH1106 / SSD1306"]
        HUB --> LED["Green / red LEDs"]
        HUB --> BUZ["Buzzer"]
    end

    subgraph Edge["Local network"]
        PI["<b>Raspberry Pi 5</b><br/>FastAPI · TFLite ResNet50<br/>:8000"]
    end

    subgraph Cloud["Cloud"]
        API["Express API<br/>(Vercel)"]
        DB[("MongoDB Atlas")]
        WEB["React dashboard"]
    end

    HUB -- "POST /upload (image/jpeg)<br/>GET /result (poll 5 s)" --> PI
    PI -- "POST /diseases" --> API
    API <--> DB
    WEB -- "GET /diseases" --> API
```

## Detection sequence

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Hub as ESP32 hub
    participant Cam as ESP32-CAM
    participant Pi as Raspberry Pi 5
    participant API as Cloud API

    User->>Hub: Press button
    Hub->>Hub: OLED "Capturing…", red LED blinks
    Hub->>Cam: 'C' over UART
    Cam->>Cam: Flash on, grab fresh frame (640×480 JPEG)
    Cam-->>Hub: "PVIC" + length + CRC16 + JPEG
    Hub->>Hub: Verify length and CRC16
    Hub->>Pi: POST /upload (image/jpeg)
    Pi->>Pi: Save to upload/, resize 224×224, run TFLite
    Pi-->>Hub: {leaf_name, disease, solution, timestamp}
    Pi-)API: POST /diseases (background thread)
    Hub->>Hub: OLED shows leaf / disease / solution
    Hub->>User: Green LED pulse + buzzer beep
    loop Every 5 s
        Hub->>Pi: GET /result
        Pi-->>Hub: Latest result (refreshes OLED if new)
    end
```

## Hardware

| Part | Qty | Notes |
| --- | --- | --- |
| ESP32-CAM (AI-Thinker) with OV2640 | 1 | PSRAM required; on-board flash LED on GPIO 4 |
| ESP32-WROOM-32 dev board | 1 | Hub |
| OLED 128×64 I²C (SH1106 or SSD1306) | 1 | Address 0x3C or 0x3D, auto-detected |
| LED, green + red | 2 | Each with a 220 Ω resistor |
| Active buzzer | 1 | |
| Momentary push button | 1 | To GND, internal pull-up |
| Raspberry Pi 5 (or any Linux machine) | 1 | Runs the edge server |
| USB-to-serial adapter (3.3 V) | 1 | For flashing the ESP32-CAM |
| 5 V supply, breadboard, jumper wires | — | Common ground between both ESP32s |

## Wiring

### ESP32-CAM ↔ ESP32 hub

| ESP32-CAM | ESP32 hub |
| --- | --- |
| U0TXD (GPIO 1) | RX2 (GPIO 16) |
| U0RXD (GPIO 3) | TX2 (GPIO 17) |
| GND | GND |

### ESP32 hub peripherals

| Hub pin | Connects to |
| --- | --- |
| GPIO 21 (SDA) | OLED SDA |
| GPIO 22 (SCL) | OLED SCL |
| 3V3 / GND | OLED VCC / GND |
| GPIO 14 | Push button → GND |
| GPIO 27 | Green LED → 220 Ω → GND |
| GPIO 26 | Red LED → 220 Ω → GND |
| GPIO 25 | Buzzer (+), buzzer (−) → GND |

```mermaid
flowchart LR
    subgraph CAM["ESP32-CAM"]
        C1["GPIO 1 TX"]
        C3["GPIO 3 RX"]
        CG["GND"]
    end
    subgraph HUB["ESP32 hub"]
        H16["GPIO 16 RX2"]
        H17["GPIO 17 TX2"]
        HG["GND"]
        H21["GPIO 21 SDA"]
        H22["GPIO 22 SCL"]
        H14["GPIO 14"]
        H27["GPIO 27"]
        H26["GPIO 26"]
        H25["GPIO 25"]
    end
    C1 --> H16
    H17 --> C3
    CG --- HG
    H21 --- OLED["OLED"]
    H22 --- OLED
    H14 --- BTN["Button → GND"]
    H27 --- GL["Green LED"]
    H26 --- RL["Red LED"]
    H25 --- BZ["Buzzer"]
```

## UART image protocol

The camera answers each single-byte `C` command with one framed packet. All multi-byte fields are big-endian.

| Offset | Size | Field | Value |
| --- | --- | --- | --- |
| 0 | 4 | Magic | `PVIC` (image) or `PVIE` (capture error) |
| 4 | 4 | Length | JPEG size in bytes (`0` on error) |
| 8 | 2 | CRC16 | Modbus CRC16 (poly `0xA001`, init `0xFFFF`) of the JPEG |
| 10 | *Length* | Body | JPEG bytes |

The hub rejects a packet when the length is out of range or the CRC does not match, and reports the failure on the OLED.

## Device feedback

| State | OLED | Red LED | Green LED | Buzzer |
| --- | --- | --- | --- | --- |
| Booting / Wi-Fi | `Booting…`, `WiFi connecting`, then IP | off | off | off |
| Capturing / processing | `Capturing…`, `Processing…` | blinking (250 ms) | off | off |
| Result ready | Leaf, disease, solution | off | on 1.5 s | beep 0.4 s |
| Capture or upload error | `Capture FAILED` / `Upload failed` + reason | solid | off | off |
| No Wi-Fi after 15 s | `WiFi FAIL`, starts AP `cam-hub` | — | — | — |

## Getting started

### 1. Install the tools

- [PlatformIO](https://platformio.org/install) (CLI or VS Code extension)
- Python 3.11 on the Raspberry Pi

### 2. Configure the hub

Edit `src/hub/main.cpp`:

```cpp
#define PI5_UPLOAD_URL "http://<PI_IP>:8000/upload"
#define PI5_RESULT_URL "http://<PI_IP>:8000/result"

const char* WIFI_SSID = "<your-2.4GHz-ssid>";
const char* WIFI_PASS = "<your-password>";
```

The hub and the Pi must be on the same 2.4 GHz network.

### 3. Flash the ESP32-CAM

```bash
# Hold GPIO 0 to GND, press RST, then release GPIO 0 (download mode)
pio run -e esp32cam -t upload
```

Disconnect GPIO 0 from GND and press RST to run the firmware.

### 4. Flash the ESP32 hub

```bash
pio run -e esp32hub -t upload
pio device monitor -b 115200
```

### 5. Start the edge server on the Raspberry Pi

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install fastapi uvicorn pillow numpy requests tflite-runtime
uvicorn pi5_server:app --host 0.0.0.0 --port 8000
```

`run_pi5_server.sh` does the same with a pyenv Python 3.11.9; change the `cd` path in it to your checkout before using it.

On start-up the server loads `leaf_resnet50_float.tflite`. If neither `tflite-runtime` nor TensorFlow is installed, or the model file is missing, it falls back to a colour-based heuristic so the pipeline still works.

### 6. Scan a leaf

Power both boards, wait for `WiFi OK` on the OLED, place a leaf under the camera, and press the button.

## Edge server API

Served by `pi5_server.py` on port `8000`.

### `POST /upload`

Body: raw JPEG bytes, `Content-Type: image/jpeg`.

```bash
curl -X POST http://<PI_IP>:8000/upload \
  -H "Content-Type: image/jpeg" \
  --data-binary @sample.jpg
```

```json
{
  "status": "success",
  "message": "Image saved as image_20251020_103938.jpg",
  "size_bytes": 23817,
  "timestamp": "20251020_103938",
  "filename": "image_20251020_103938.jpg",
  "leaf_name": "Tomato - Late Blight",
  "disease": "Tomato Late Blight",
  "solution": "Remove plants and treat with a systemic fungicide immediately.",
  "metrics": {
    "model_confidence": 0.9234,
    "model_class_index": 30,
    "model_label": "Tomato___Late_blight",
    "analysis_source": "tflite_model"
  }
}
```

The image is saved to `upload/`, and the result is posted to `https://plant-disease-detection-server-one.vercel.app/diseases` in a background thread.

### `GET /result`

Returns the latest analysis (same fields as above), or `404 {"error": "No analysis available yet"}`. The hub polls this every 5 seconds.

## Hub web interface

When connected to Wi-Fi, the hub also serves a small page at `http://<HUB_IP>/`:

| Route | Description |
| --- | --- |
| `/` | Page with a **Capture** button and image preview |
| `/capture` | Trigger a capture and upload |
| `/image.jpg` | Last captured image |
| `/capture.jpg` | Capture and return the JPEG |

If Wi-Fi fails, the hub starts its own access point `cam-hub` so the page is still reachable.

## Model and classes

| Property | Value |
| --- | --- |
| Architecture | ResNet50 (ImageNet weights) + dense head |
| Dataset | PlantVillage, colour images |
| Classes | 38 (14 crops) |
| Input | 224 × 224 × 3 RGB |
| Runtime file | `leaf_resnet50_float.tflite` (float32) |

Training details are in [plant-sense-resnet50](https://github.com/mahfuzhasanreza/plant-sense-resnet50).

<details>
<summary><b>All 38 classes</b></summary>

| Crop | Classes |
| --- | --- |
| Apple | Apple scab, Black rot, Cedar apple rust, Healthy |
| Blueberry | Healthy |
| Cherry | Powdery mildew, Healthy |
| Corn (maize) | Cercospora / Gray leaf spot, Common rust, Northern leaf blight, Healthy |
| Grape | Black rot, Esca (black measles), Leaf blight, Healthy |
| Orange | Huanglongbing (citrus greening) |
| Peach | Bacterial spot, Healthy |
| Pepper (bell) | Bacterial spot, Healthy |
| Potato | Early blight, Late blight, Healthy |
| Raspberry | Healthy |
| Soybean | Healthy |
| Squash | Powdery mildew |
| Strawberry | Leaf scorch, Healthy |
| Tomato | Bacterial spot, Early blight, Late blight, Leaf mold, Septoria leaf spot, Spider mites, Target spot, Yellow leaf curl virus, Mosaic virus, Healthy |

</details>

Labels default to the built-in PlantVillage order in `pi5_server.py`. To override them, place `leaf_labels.txt` (one label per line) and/or `leaf_labels.json` (label → `{disease, solution}`) next to the server.

## Configuration reference

| Setting | Where | Default |
| --- | --- | --- |
| Pi upload / result URLs | `src/hub/main.cpp` (`PI5_UPLOAD_URL`, `PI5_RESULT_URL`) | `http://10.141.5.128:8000/…` |
| Wi-Fi credentials | `src/hub/main.cpp` (`WIFI_SSID`, `WIFI_PASS`) | — |
| UART baud | `CAM_UART_BAUD` (cam) and `CAM_BAUD` (hub); must match | `921600` |
| OLED driver | `platformio.ini` → `USE_SH1106=1` (SH1106) or `0` (SSD1306) | SH1106 |
| OLED address | `platformio.ini` → `OLED_ADDR` (auto-detect tries 0x3C, 0x3D first) | `0x3C` |
| Camera frame / quality | `src/cam/main.cpp` (`frame_size`, `jpeg_quality`) | VGA, 12 |
| Cloud API URL | `pi5_server.py` (`_CLOUD_POST_URL`) | Vercel API |

## Project structure

```
plant-sense-esp32-modules/
├── platformio.ini              # Two environments: esp32cam, esp32hub
├── src/
│   ├── cam/main.cpp            # ESP32-CAM firmware (current)
│   ├── hub/main.cpp            # ESP32 hub firmware (current)
│   └── i2c_scanner.cpp         # I²C address scanner utility
├── pi5_server.py               # FastAPI edge server + TFLite inference
├── run_pi5_server.sh           # Start script for the Pi
├── leaf_resnet50_float.tflite  # ResNet50 model (float32, ~100 MB)
├── sample.jpg                  # Test image for /upload
├── upload/                     # Images received by the Pi
├── DEBUG.md                    # ESP32-CAM flashing notes
│
│   # Earlier prototypes, kept for reference
├── cam_src/, hub_src/          # First split cam/hub firmware
├── esp/                        # Standalone PlatformIO prototype
├── esp32/                      # Arduino IDE sketches
├── esp32cam_capture_send.cpp
└── test_cam.cpp
```

## Troubleshooting

| Symptom | Check |
| --- | --- |
| ESP32-CAM will not flash | GPIO 0 held to GND during reset; adapter at 3.3 V logic; upload speed 115200 |
| Flash LED blinks fast forever | Camera init failed: reseat the ribbon cable and check PSRAM |
| `Capture FAILED` on OLED | TX/RX crossed correctly, common ground, same baud on both boards; lower to 115200 for long wires |
| `WiFi FAIL` | 2.4 GHz network only; SSID/password in `src/hub/main.cpp` |
| `Upload failed` | Pi IP in `PI5_UPLOAD_URL`; server running on port 8000; same network |
| OLED blank | SDA/SCL on 21/22; `USE_SH1106` matches your display; run `src/i2c_scanner.cpp` |
| Results say `Healthy Leaf` / `Stressed Leaf` | Model did not load; the heuristic fallback is active. Install `tflite-runtime` and check the model path |

## Known limitations

- **Preprocessing mismatch.** The model was trained with `tf.keras.applications.resnet50.preprocess_input` (BGR, ImageNet mean subtracted, 0–255 range), but `pi5_server.py` scales pixels to [0, 1]. Matching the training preprocessing should improve on-device accuracy.
- **Confidence.** The Pi posts a fixed `"95%"` to the cloud API, and the API replaces it with a random 80–99% value. The real model confidence is only in the `/upload` response (`metrics.model_confidence`).

## Related repositories

| Repository | Description |
| --- | --- |
| [plant-sense-client](https://github.com/mahfuzhasanreza/plant-sense-client) | React web dashboard |
| [plant-sense-server](https://github.com/mahfuzhasanreza/plant-sense-server) | Express + MongoDB REST API |
| [plant-sense-esp32-modules](https://github.com/mahfuzhasanreza/plant-sense-esp32-modules) | ESP32 firmware and Raspberry Pi 5 edge server (this repo) |
| [plant-sense-resnet50](https://github.com/mahfuzhasanreza/plant-sense-resnet50) | ResNet50 training notebook and TFLite model |

## Team

| Name | Role |
| --- | --- |
| **Mahfuz Hasan Reza** | ESP32 and web developer: ESP32-CAM and hub firmware, React dashboard, Express API, project workflow, documentation |
| **Provat Kundu** | ML model developer: trained ResNet50 on PlantVillage and exported it to TFLite |
| **Sumaiya Supti** | Researcher and Raspberry Pi developer |
| **Fahmida** | Hardware specialist: component setup and interfacing |
| **Zareen** | Researcher and Raspberry Pi developer, system testing |

Supervised by **Sidratul Tanzila Tasmi**.

## Acknowledgements

- [PlantVillage dataset](https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset)
- Espressif `esp32-camera` and Arduino-ESP32
- Adafruit GFX, SSD1306 and SH110X libraries
- ArduinoJson, PlatformIO, FastAPI, TensorFlow Lite
