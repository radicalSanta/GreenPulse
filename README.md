# GreenPulse

**Environmental Intelligence & Destination Risk Management System**

GreenPulse is a site-level environmental monitoring platform designed to make local environmental conditions visible and interpretable. It combines an ESP32 sensor node, MQTT telemetry, a FastAPI backend, environmental context from Open-Meteo, an Environmental Monitoring Score (EMS), deterministic alerts and advisories, and a Streamlit dashboard.

The project is motivated by the needs of environmentally sensitive destinations such as forests, waterfalls, caves, rivers, and other high-visitor-pressure locations. Regional forecasts and periodic inspections provide important context, but GreenPulse aims to add continuous, multi-parameter observations from the monitored site itself.

> **Project status:** This repository contains a working prototype pipeline for sensor telemetry, backend processing, EMS calculation, and dashboard visualisation. The broader destination-management features described in the project overview—such as multi-site visitor distribution, field-validated hazard prediction, and large-scale deployment—are intended extensions, not claims of completed production functionality.

---

## Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [System Architecture](#system-architecture)
- [Environmental Monitoring Score](#environmental-monitoring-score-ems)
- [Hardware](#hardware)
- [Software Stack](#software-stack)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Running the System](#running-the-system)
- [API Reference](#api-reference)
- [Telemetry Format](#telemetry-format)
- [Dashboard](#dashboard)
- [Current Scope and Limitations](#current-scope-and-limitations)
- [Security Notes](#security-notes)
- [Roadmap](#roadmap)
- [Team](#team)

---

## Overview

GreenPulse follows four core stages:

1. **Sense** — collect local environmental measurements from an ESP32-based sensor node.
2. **Understand** — validate and store telemetry, combine it with external weather and air-quality context, and calculate interpretable 0–100 scores.
3. **Visualise** — present the current environmental state, its contributing dimensions, alerts, contextual measurements, and recent telemetry.
4. **Act** — provide a deterministic response playbook and a human-readable advisory based on the calculated environmental state.

The current EMS is organised around three dimensions:

| Dimension | Inputs used by the current backend | Interpretation |
|---|---|---|
| Ground Stability | Soil score and rainfall score | Higher score indicates better ground conditions / lower rainfall-related stress |
| Human Pressure | PIR score, sound score, and CO₂ score | Higher score indicates lower activity-related pressure |
| Environmental Quality | AQI score, temperature score, and humidity score | Higher score indicates better environmental conditions |

GreenPulse uses a higher-is-better scoring convention: **100 represents the most favourable condition and 0 represents the highest stress** within the corresponding GreenPulse score.

## How It Works

The current data flow is:

```text
Environmental Sensors
        |
        v
ESP32 Firmware
  - Read sensors
  - Smooth selected readings
  - Normalise measurements
  - Calculate local parameter scores
        |
        | Wi-Fi / MQTT
        v
Mosquitto Broker
  Topic: greenpulse/telemetry
        |
        v
FastAPI Backend
  - MQTT subscriber
  - Validate and persist telemetry
  - Fetch weather and air-quality context
  - Calculate AQI and rainfall scores
  - Calculate EMS dimensions and total EMS
  - Determine alert level and primary driver
  - Generate action playbook and advisory
        |
        +--------------------+
        |                    |
        v                    v
   REST API              WebSocket
        |                    |
        +---------+----------+
                  |
                  v
          Streamlit Dashboard
```

The firmware calculates the local sensor scores and publishes them with the raw readings. The backend calculates external-context scores and combines the two sources. The language model is not responsible for determining the risk level or selecting the action: those decisions are made by deterministic backend logic before an advisory is generated.

## System Architecture

### 1. Sensor and firmware layer

The ESP32 firmware samples the connected sensors, applies moving-average smoothing to selected readings using circular buffers, derives parameter scores, serialises a telemetry structure to JSON, and publishes it over MQTT.

### 2. Messaging layer

Mosquitto receives messages on the configured MQTT topic. The backend's Paho MQTT client subscribes to that topic and stores incoming readings in PostgreSQL. Successfully stored readings are also broadcast to connected WebSocket clients.

### 3. Backend and data layer

The FastAPI application provides REST endpoints, the MQTT subscriber lifecycle, SQLAlchemy database integration, and the EMS pipeline. PostgreSQL stores timestamped sensor readings.

### 4. Environmental context

The backend retrieves rainfall and surface-pressure context from the Open-Meteo Forecast API, and PM₂.₅ / PM₁₀ data from the Open-Meteo Air Quality API. The current implementation uses the latest valid GPS coordinates when available and otherwise falls back to configured Shillong coordinates.

### 5. EMS and advisory layer

The backend calculates rainfall and AQI scores, derives the three EMS dimensions, calculates the overall EMS, identifies an alert level and the weakest dimension, and selects a deterministic action from a playbook. Ollama/Llama is then used to turn that already-selected decision into concise text. A validator checks the generated advisory; a deterministic fallback is used when the local model is unavailable or its output fails validation.

### 6. Presentation layer

The Streamlit dashboard consumes the backend REST API and displays the current EMS, three dimensions, advisory, local telemetry, external environmental context, monitoring location, and recent telemetry charts.

## Environmental Monitoring Score (EMS)

The current backend uses weighted combinations of normalised 0–100 scores.

### Dimension calculations

**Ground Stability**

```text
Ground Stability = 0.70 × Soil Score
                 + 0.30 × Rainfall Score
```

**Human Pressure**

```text
Human Pressure = 0.50 × PIR Score
               + 0.30 × Sound Score
               + 0.20 × CO₂ Score
```

**Environmental Quality**

```text
Environmental Quality = 0.50 × AQI Score
                       + 0.25 × Temperature Score
                       + 0.25 × Humidity Score
```

### Overall EMS

```text
EMS = 0.40 × Ground Stability
    + 0.30 × Human Pressure
    + 0.30 × Environmental Quality
```

The result is bounded to the 0–100 range. These weights are GreenPulse design choices for the prototype; they are **not official regulatory or scientific weighting standards**.

### Alert levels

The current backend maps the overall EMS to the following levels:

| EMS | Alert level |
|---:|---|
| 80–100 | NORMAL |
| 60–79.99 | WATCH |
| 40–59.99 | WARNING |
| Below 40 | CRITICAL |

The primary driver is the dimension with the lowest score. A deterministic playbook uses that driver and its component scores to select a recommended action, reason, and priority.

### External data scoring

- **Rainfall:** 1-hour, 24-hour, and 72-hour historical rainfall accumulations are converted into a rainfall stress score. The lowest of the available period scores is used so that a strong short-duration or accumulated-rainfall signal is not hidden by a less severe period.
- **Air quality:** the backend calculates PM₂.₅ and PM₁₀ sub-indices using the breakpoint tables in the repository's AQI module. The highest valid sub-index determines the AQI. The AQI is then normalised to a GreenPulse 0–100 score.
- **Surface pressure:** fetched and exposed as environmental context; it is not currently included in the EMS calculation.

## Hardware

The firmware code currently defines interfaces for the following components:

| Component | Purpose | Firmware interface / pin |
|---|---|---|
| ESP32 DevKit | Sensor acquisition and MQTT communication | Main controller |
| DHT11 | Temperature and humidity | GPIO 4 |
| Soil-moisture sensor module | Soil moisture measurement | GPIO 34 (analog) |
| LM393 sound sensor module | Sound activity measurement | GPIO 35 (analog) |
| IR activity / obstacle sensor | Local movement/activity signal | GPIO 27 |
| MQ-135 module | Gas / CO₂ estimate input | GPIO 32 (analog) |
| NEO-6M GPS | Latitude and longitude | UART RX 16, TX 17 |

**Sensor interpretation matters:** the current LM393 sound implementation measures an activity proxy from ADC variation; it does not measure calibrated sound-pressure level in dB. The MQ-135 conversion uses initial calibration constants and should be treated as an estimate until calibrated against a suitable reference instrument. Soil and sound calibration values are also provisional and should be tuned for the actual sensors and deployment conditions.

The project overview describes possible future field hardware upgrades, including more suitable environmental sensors, local rainfall and pressure instrumentation, improved air-quality sensing, GNSS, weatherproof enclosures, and solar/battery power. Those are deployment considerations, not necessarily part of the present prototype bill of materials.

## Software Stack

| Layer | Technology |
|---|---|
| Firmware | C++, Arduino framework, PlatformIO |
| Microcontroller | ESP32 |
| Sensor libraries | DHT Sensor Library, Adafruit Unified Sensor, TinyGPSPlus |
| Telemetry serialisation | ArduinoJson |
| Messaging | MQTT, Mosquitto, PubSubClient |
| Backend API | Python, FastAPI, Uvicorn |
| MQTT subscriber | Paho MQTT |
| Validation | Pydantic |
| Persistence | SQLAlchemy, PostgreSQL |
| Environmental context | Open-Meteo Forecast API, Open-Meteo Air Quality API |
| Numerical processing | NumPy |
| Advisory generation | Ollama local API, Llama model |
| Dashboard | Streamlit, Pandas, PyDeck |

---

## Repository Structure

```text
GreenPulse/
├── GreenPulseFirmware/
│   ├── platformio.ini
│   ├── src/
│   │   ├── main.cpp
│   │   ├── config.h
│   │   ├── Telemetry.h
│   │   ├── TelemetrySerializer.cpp
│   │   ├── DataProcessor.cpp
│   │   ├── CircularBuffer.cpp
│   │   ├── MQTTClient.cpp
│   │   ├── WifiManager.cpp
│   │   ├── DHTSensor.cpp
│   │   ├── SoilSensor.cpp
│   │   ├── SoundSensor.cpp
│   │   ├── IRSensor.cpp
│   │   ├── CO2Sensor.cpp
│   │   └── GPS.cpp
│   └── README.md
│
├── GreenPulseBackend/
│   └── app/
│       ├── main.py
│       ├── database.py
│       ├── model.py
│       ├── schema.py
│       ├── mqtt_client.py
│       ├── connection_manager.py
│       ├── requirements.txt
│       ├── .env.example
│       ├── Dockerfile
│       ├── ems/
│       │   ├── aqi.py
│       │   ├── alerts.py
│       │   ├── calculator.py
│       │   ├── dimensions.py
│       │   └── pipeline.py
│       ├── processing/
│       │   ├── normalisation.py
│       │   └── sensor_scores.py
│       ├── external/
│       │   ├── open_meteo.py
│       │   └── open_meteo_air.py
│       └── advisory/
│           ├── llama.py
│           ├── playbook.py
│           └── validator.py
│
└── GreenPulseFrontend/
    ├── app.py
    └── requirements.txt
```

---

## Getting Started

### Prerequisites

Install or arrange the following before running the complete system:

- Python 3.10 or newer (the backend uses modern Python type syntax).
- Git.
- PlatformIO CLI or the PlatformIO extension in VS Code.
- ESP32 board and the sensors listed in the hardware section.
- A running Mosquitto MQTT broker.
- A PostgreSQL database (the project setup guide uses a Neon PostgreSQL connection string).
- Ollama and the configured Llama model for local model-generated advisories. The backend has a deterministic fallback when the model service is unavailable.

The firmware setup guide in `GreenPulseFirmware/README.md` contains board configuration, pin information, MQTT setup, and firmware build instructions. The backend setup guide is maintained at `GreenPulseBackend/app/NEXUS_BACKEND_SETUP_README.md`.

### Clone the repository

```bash
git clone https://github.com/radicalSanta/GreenPulse.git
cd GreenPulse
```

### Start the MQTT broker

Install Mosquitto using your distribution's package manager. On Debian/Ubuntu:

```bash
sudo apt update
sudo apt install mosquitto mosquitto-clients
sudo systemctl enable --now mosquitto
```

On Fedora:

```bash
sudo dnf install mosquitto
sudo systemctl enable --now mosquitto
```

On Arch Linux / EndeavourOS:

```bash
sudo pacman -S mosquitto
sudo systemctl enable --now mosquitto
```

For a local development network where the ESP32 needs to reach the broker, configure a listener bound to an interface reachable from the device. Do not expose an unauthenticated broker to the public internet. See the firmware and backend setup guides for the local prototype configuration.

### Configure the backend

```bash
cd GreenPulseBackend/app
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
cp .env.example .env
```

Edit `.env`:

```env
DATABASE_URL=postgresql://USER:PASSWORD@HOST/DBNAME?sslmode=require
MQTT_BROKER=YOUR_MQTT_BROKER_HOST
MQTT_PORT=1883
MQTT_TOPIC=greenpulse/telemetry
OLLAMA_URL=http://localhost:11434/api/generate
OLLAMA_MODEL=llama3.2:1b
```

Set `DATABASE_URL` to your PostgreSQL connection string. Set `MQTT_BROKER` to the hostname or LAN IP reachable by the backend. The topic must match the firmware's configured topic.

The database module loads environment variables from `.env` and requires `DATABASE_URL` at startup. The SQLAlchemy model creates the `sensor_readings` table when the FastAPI application starts.

### Configure Ollama (optional, for model-generated advisory text)

Install and start Ollama using its official installation instructions, then pull the model configured in `.env`:

```bash
ollama pull llama3.2:1b
```

The backend calls the Ollama generate API at the configured `OLLAMA_URL`. If Ollama is not reachable or the generated advisory fails validation, the backend uses a deterministic fallback advisory. The EMS and action selection do not depend on the LLM.

### Configure and build the firmware

Open `GreenPulseFirmware/` in PlatformIO. Before flashing, edit `src/config.h` and configure:

- `WIFI_SSID` and `WIFI_PASSWORD`
- `MQTT_BROKER` and `MQTT_PORT`
- `MQTT_TOPIC`
- Sensor pin assignments and calibration constants, where required

Build and upload:

```bash
cd ../../GreenPulseFirmware
pio run
pio run --target upload
pio device monitor
```

The serial monitor uses 115200 baud. The firmware samples sensors on the configured interval and publishes telemetry to the MQTT topic.

### Start the backend

From `GreenPulseBackend/app`, with the virtual environment active:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

For local development on the same machine, `--host 127.0.0.1` is sufficient. Use `0.0.0.0` only when other devices on the network need to access the API, and protect the service appropriately.

### Start the dashboard

In a separate terminal:

```bash
cd GreenPulseFrontend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

The dashboard currently reads from the backend base URL configured in `GreenPulseFrontend/app.py`. Update `API_BASE_URL` to the address of the backend you are running before launching the frontend. The dashboard refreshes periodically (currently every five seconds).

---

## Configuration

| Setting | Location | Description |
|---|---|---|
| Wi-Fi SSID / password | `GreenPulseFirmware/src/config.h` | Network used by the ESP32 |
| MQTT broker / port / topic | Firmware config and backend environment | Must match on publisher and subscriber |
| `DATABASE_URL` | `GreenPulseBackend/app/.env` | PostgreSQL connection URL |
| `OLLAMA_URL` | Backend `.env` | Local Ollama generate endpoint |
| `OLLAMA_MODEL` | Backend `.env` | Model used for advisory wording |
| `API_BASE_URL` | `GreenPulseFrontend/app.py` | Backend URL consumed by Streamlit |
| Sensor calibration | `GreenPulseFirmware/src/config.h` | Sensor-specific raw ranges and conversions |

**Important:** the repository's current firmware configuration contains hard-coded Wi-Fi credentials and local network details. Do not reuse, publish, or copy those values. Rotate any credentials that have been committed, remove secrets from tracked source, and use a local untracked configuration or a secrets-management mechanism. The README deliberately does not reproduce those values.

---

## Running the System

A typical local development session uses separate terminals:

**Terminal 1 — MQTT broker**

```bash
sudo systemctl start mosquitto
```

**Terminal 2 — FastAPI backend**

```bash
cd GreenPulseBackend/app
source .venv/bin/activate
uvicorn main:app --reload
```

**Terminal 3 — Streamlit dashboard**

```bash
cd GreenPulseFrontend
source .venv/bin/activate
streamlit run app.py
```

**Device — ESP32**

Power the ESP32 after configuring Wi-Fi, broker address, and topic. To inspect incoming telemetry independently of the backend:

```bash
mosquitto_sub -h YOUR_MQTT_BROKER_HOST -p 1883 -t greenpulse/telemetry
```

The ESP32 and broker must be able to reach one another over the network. The FastAPI backend must also be able to connect to the broker and the configured PostgreSQL database.

---

## API Reference

The backend runs FastAPI on port `8000` by default.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Health/status message |
| `POST` | `/readings` | Validate and store a sensor reading |
| `GET` | `/latest` | Retrieve the latest stored reading |
| `GET` | `/history` | Retrieve the latest 10 readings |
| `GET` | `/readings/all` | Retrieve all stored readings |
| `GET` | `/dashboard/current` | Compute and return the current EMS dashboard state |
| `WebSocket` | `/ws` | Receive newly stored telemetry broadcasts |

Interactive API documentation is available at:

```text
http://localhost:8000/docs
```

### Example: submit a reading

```bash
curl -X POST http://localhost:8000/readings \
  -H "Content-Type: application/json" \
  -d '{
    "temperature_c": 24.8,
    "temperature_score": 85,
    "humidity_percent": 78,
    "humidity_score": 80,
    "soil_moisture": 42,
    "soil_score": 75,
    "sound_activity": 0.61,
    "sound_score": 92,
    "pir_activity": 0,
    "pir_score": 100,
    "co2_ppm": 500,
    "co2_score": 93,
    "latitude": 25.5788,
    "longitude": 91.8933,
    "gps_source": "FALLBACK"
  }'
```

The exact values above are illustrative only. A successful create request returns the stored reading, including the database-generated `id` and `time`.

### Example: retrieve the current dashboard state

```bash
curl http://localhost:8000/dashboard/current
```

The response contains three top-level sections:

- `ems`: total EMS, three dimensions, alert level, primary driver, and advisory.
- `local_telemetry`: selected measurements from the latest sensor record.
- `environmental_context`: rainfall periods, rainfall score, AQI and category, AQI score, and surface pressure.

The dashboard endpoint runs the EMS pipeline on request. It depends on valid required ESP32 scores and successful external context retrieval.

---

## Telemetry Format

The firmware serialises telemetry as JSON and publishes it to the configured MQTT topic. The current backend schema accepts the following fields (nullable unless constrained):

| Field | Meaning |
|---|---|
| `temperature_c` | Temperature in °C |
| `temperature_score` | Normalised temperature score (0–100) |
| `humidity_percent` | Relative humidity (%) |
| `humidity_score` | Normalised humidity score (0–100) |
| `soil_moisture` | Soil moisture reading / normalised measurement |
| `soil_score` | Soil condition score (0–100) |
| `sound_activity` | Sound activity measurement / proxy |
| `sound_score` | Sound activity score (0–100) |
| `pir_activity` | PIR / movement activity measurement |
| `pir_score` | Human activity score (0–100) |
| `co2_ppm` | Estimated CO₂ concentration in ppm |
| `co2_score` | CO₂ score (0–100) |
| `latitude` | Latitude in decimal degrees |
| `longitude` | Longitude in decimal degrees |
| `gps_source` | `GPS` or `FALLBACK` |

The database adds `id` and `time`; the ESP32 does not need to send these fields.

A sample payload is:

```json
{
  "temperature_c": 24.8,
  "temperature_score": 85.0,
  "humidity_percent": 78.0,
  "humidity_score": 80.0,
  "soil_moisture": 42.0,
  "soil_score": 75.0,
  "sound_activity": 0.61,
  "sound_score": 92.0,
  "pir_activity": 0.0,
  "pir_score": 100.0,
  "co2_ppm": 500.0,
  "co2_score": 93.0,
  "latitude": 25.5788,
  "longitude": 91.8933,
  "gps_source": "FALLBACK"
}
```

This is an illustrative schema example, not a live reading or a guarantee that those values describe a particular site.

---

## Dashboard

The Streamlit dashboard currently presents:

- Overall Environmental Monitoring Score and alert level.
- Ground Stability, Human Pressure, and Environmental Quality.
- Primary driver and generated advisory.
- Current temperature, humidity, soil, sound, activity, and CO₂ values.
- Rainfall context and AQI.
- Surface pressure.
- Monitoring-node location and GPS source.
- Recent telemetry charts for temperature, humidity, soil/sound/activity scores, and CO₂.

The dashboard is configured to refresh every five seconds. It obtains the EMS state from `/dashboard/current`, the latest record from `/latest`, and recent records from `/history`.

---

## Current Scope and Limitations

The following points are important when interpreting the prototype:

1. **Single-node orientation:** the current firmware/backend flow is centred on a sensor node and its latest reading. A complete multi-node destination network is a future extension.
2. **Calibration:** soil, sound, and MQ-135-derived estimates use prototype calibration assumptions. They need site-specific calibration and validation before operational use.
3. **Sound measurement:** the LM393 module provides an activity proxy in this implementation, not calibrated dB SPL.
4. **GPS fallback:** when a valid device fix is unavailable, configured Shillong coordinates are used and marked with a fallback source. A fallback location is not a GPS fix.
5. **External API dependency:** the EMS pipeline fetches external weather and air-quality context when `/dashboard/current` is requested. Availability, latency, missing values, and API changes can affect this endpoint.
6. **Required scores:** the EMS pipeline expects soil, PIR, sound, CO₂, temperature, and humidity scores from the stored telemetry. Missing required values prevent a complete EMS calculation.
7. **Model scope:** the project overview states that the prototype's ML models were trained on public/Kaggle datasets, not Meghalaya-specific field data. The repository's currently inspected EMS pipeline uses deterministic scoring and a constrained local LLM advisory; a validated, locally trained landslide-prediction service should not be inferred from the presence of the broader project concept.
8. **Not a certified warning system:** EMS and alert thresholds are prototype decision-support logic. They are not a substitute for official weather warnings, geological assessments, emergency services, or expert judgement.

---

## Security Notes

- **Rotate committed credentials:** Wi-Fi credentials were present in the tracked firmware configuration. Treat them as exposed and rotate them.
- Keep `.env`, database URLs, passwords, API keys, and other secrets out of Git.
- Do not run Mosquitto with anonymous access on a publicly reachable interface.
- Use MQTT authentication and TLS for deployments beyond a controlled development network.
- Restrict database network access and use encrypted database connections.
- Restrict CORS origins before production; the current backend uses permissive CORS settings.
- Put the API behind an appropriately secured HTTPS endpoint before exposing it beyond a trusted network.
- Do not use fallback coordinates as if they were verified device location.

---

## Roadmap

The project overview identifies the following directions for future development:

- Field deployment with more robust, calibrated environmental sensors.
- Weatherproof sensor nodes with solar/battery power.
- Connectivity options suitable for mountainous terrain, including cellular, Wi-Fi, and local wireless/gateway approaches.
- Offline-first monitoring with local storage, local EMS, and alert generation, followed by synchronisation when connectivity returns.
- Multi-node and multi-site GIS risk visualisation.
- Sensor-health monitoring and longitudinal site-specific datasets.
- Field validation and recalibration of scoring and predictive models using Meghalaya-specific observations.
- Visitor-density estimation and destination-level visitor-pressure intelligence.
- Automated alerts, historical trends, and sustainability reporting.
- Decision support for site operators, conservation teams, researchers, and relevant government or scientific organisations.

These are roadmap items and should be evaluated and validated before being represented as delivered capabilities.

## Team

**The Starlings**  
North-Eastern Hill University

Developed as an environmental intelligence and destination-risk management prototype.

---

## Acknowledgements and Context

The project concept and deployment direction are documented in the GreenPulse project overview presented by The Starlings at PROTOPITCH 2026. The overview frames GreenPulse as an additional site-level intelligence layer that complements regional environmental information with continuous local measurements.

