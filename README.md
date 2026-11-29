# GreenPulse

<p align="center">
  <strong>Environmental Intelligence & Destination Risk Management System</strong>
  <br />
  <em>Sense. Understand. Visualise.</em>
</p>

GreenPulse is a site-level environmental intelligence platform designed to make changing environmental conditions measurable, interpretable, and actionable. It combines an ESP32-based sensing node with an MQTT telemetry pipeline, a FastAPI backend, external weather and air-quality context, a composite Environmental Monitoring Score (EMS), and a Streamlit dashboard.

The project is intended for environmentally sensitive locations—such as forests, waterfalls, caves, rivers, and eco-tourism destinations—where regional forecasts and occasional inspections may not describe the conditions at an individual site.

GreenPulse aims to bridge that gap by bringing together **local sensor observations, environmental context, and decision support** in one system.

> **Prototype status:** This repository contains the ESP32 telemetry firmware, MQTT-to-PostgreSQL ingestion, FastAPI endpoints, an EMS calculation pipeline, and a Streamlit dashboard. The wider multi-site destination-management and field-validated hazard-prediction capabilities are part of the proposed deployment direction and should not be interpreted as production-ready features.

---

## The problem

Meghalaya's tourism assets are closely tied to sensitive natural environments. Visitor activity, rainfall, soil conditions, and local environmental quality can change significantly at an individual destination.

Existing regional information—weather observations, forecasts, geological assessments, and hazard maps—provides an important picture of the larger area. However, it does not necessarily provide continuous, multi-parameter observations from the exact site where decisions need to be made.

GreenPulse is designed to add that missing site-level layer:

- **Site-specific:** observe conditions at the monitored location.
- **Continuous:** collect repeated measurements instead of relying only on periodic inspections.
- **Multi-parameter:** consider ground, weather, air-quality, and human-activity indicators together.
- **Actionable:** convert observations into interpretable scores, alerts, and operational advisories.

## The GreenPulse approach

GreenPulse follows a four-stage workflow:

| Stage | What happens |
|---|---|
| **Sense** | The ESP32 collects local environmental and activity measurements. |
| **Understand** | Firmware and backend processing convert measurements into normalised scores and environmental indicators. |
| **Visualise** | The dashboard presents the EMS, contributing dimensions, telemetry, context, and alerts. |
| **Act** | A deterministic playbook selects a recommended response, which can be expressed as a concise advisory. |

The system also combines local readings with external weather and air-quality data to provide a broader environmental picture.

## System architecture

The current prototype follows this data path:

```text
┌─────────────────────────────────────────────┐
│              ESP32 SENSOR NODE              │
│                                             │
│  DHT11 · Soil · Sound · PIR/IR · MQ-135    │
│                    GPS                     │
│                                             │
│  Sampling · Filtering · Normalisation       │
│  Parameter-score calculation · JSON         │
└──────────────────────┬──────────────────────┘
                       │ Wi-Fi
                       ▼
┌─────────────────────────────────────────────┐
│                MQTT BROKER                  │
│                  Mosquitto                  │
│              greenpulse/telemetry           │
└──────────────────────┬──────────────────────┘
                       │ MQTT subscription
                       ▼
┌─────────────────────────────────────────────┐
│               FASTAPI BACKEND               │
│                                             │
│  Pydantic validation · SQLAlchemy           │
│  Telemetry ingestion · PostgreSQL           │
│                                             │
│  ┌───────────────────────────────────────┐  │
│  │          ENVIRONMENTAL CONTEXT        │  │
│  │  Open-Meteo Weather + Air Quality     │  │
│  └───────────────────┬───────────────────┘  │
│                      ▼                      │
│  ┌───────────────────────────────────────┐  │
│  │             EMS PIPELINE              │  │
│  │  Rainfall score · AQI · Dimensions    │  │
│  │  Overall EMS · Alert · Primary driver │  │
│  └───────────────────┬───────────────────┘  │
│                      ▼                      │
│  ┌───────────────────────────────────────┐  │
│  │         ADVISORY GENERATION           │  │
│  │  Deterministic playbook + Ollama      │  │
│  └───────────────────────────────────────┘  │
└──────────────────────┬──────────────────────┘
                       │
             ┌─────────┴──────────┐
             ▼                    ▼
       REST API               WebSocket
             │                    │
             └─────────┬──────────┘
                       ▼
┌─────────────────────────────────────────────┐
│             STREAMLIT DASHBOARD             │
│                                             │
│  EMS · Dimension scores · Alerts            │
│  Local telemetry · Environmental context   │
│  Monitoring location · Historical charts   │
└─────────────────────────────────────────────┘
```

### Architecture components

**1. Field sensing and firmware**

The ESP32 reads the connected sensors, smooths selected readings using circular buffers, calculates local parameter scores, serialises the telemetry to JSON, and publishes it through MQTT.

**2. Communication**

Mosquitto acts as the MQTT broker. The firmware publishes to the configured telemetry topic, while the backend subscribes to it using Paho MQTT.

**3. Backend and persistence**

FastAPI provides the REST interface and runs the MQTT subscriber during the application lifecycle. Pydantic validates API payloads, SQLAlchemy maps sensor readings to **Neon**, the project’s cloud-hosted PostgreSQL database, and newly received telemetry can be broadcast to connected WebSocket clients.

**4. Environmental context**

The backend obtains historical rainfall and surface-pressure information from Open-Meteo, alongside PM₂.₅ and PM₁₀ data from the Open-Meteo Air Quality API. Device GPS coordinates are preferred; configured Shillong coordinates are used as a fallback when a valid location is unavailable.

**5. Environmental intelligence**

The EMS pipeline combines ESP32-derived scores with calculated rainfall and air-quality scores. It identifies the weakest environmental dimension, determines an alert level, and selects a response using a deterministic playbook.

**6. Advisory and visualisation**

Ollama with a local Llama model is used to express the already-determined system decision in natural language. The output is validated, with a deterministic fallback when the model is unavailable or produces invalid output. The Streamlit dashboard consumes the backend API to visualise the resulting state.

---

## Environmental Monitoring Score (EMS)

The Environmental Monitoring Score is GreenPulse's composite indicator for presenting multiple environmental parameters on a common 0–100 scale.

The current implementation combines three dimensions:

### 1. Ground Stability

Represents soil and rainfall-related ground conditions.

```text
Ground Stability =
    0.70 × Soil Score
  + 0.30 × Rainfall Score
```

### 2. Human Pressure

Represents local activity-related pressure using movement, sound activity, and CO₂ indicators.

```text
Human Pressure =
    0.50 × PIR Score
  + 0.30 × Sound Score
  + 0.20 × CO₂ Score
```

### 3. Environmental Quality

Represents air-quality, temperature, and humidity conditions.

```text
Environmental Quality =
    0.50 × AQI Score
  + 0.25 × Temperature Score
  + 0.25 × Humidity Score
```

### Overall score

The three dimensions are combined into the final EMS:

```text
EMS =
    0.40 × Ground Stability
  + 0.30 × Human Pressure
  + 0.30 × Environmental Quality
```

<details>
<summary><strong>Worked example</strong></summary>

For an illustrative set of dimension scores:

- Ground Stability = 74
- Human Pressure = 66
- Environmental Quality = 80

```text
EMS = (0.40 × 74) + (0.30 × 66) + (0.30 × 80)
    = 29.6 + 19.8 + 24
    = 73.4
```

The resulting EMS is **73.4 / 100**.

</details>

### Alert classification

The backend maps the overall EMS to four alert levels:

| EMS range | Level |
|---:|---|
| 80–100 | NORMAL |
| 60–79.99 | WATCH |
| 40–59.99 | WARNING |
| Below 40 | CRITICAL |

The lowest-scoring dimension becomes the primary driver. The deterministic playbook uses the alert level, primary driver, and component scores to select an action, reason, and priority.

**Scoring note:** Higher GreenPulse scores represent more favourable conditions and lower estimated stress. The weights and thresholds are prototype design choices; they are not official regulatory or scientific standards and require field validation before operational use.

### External environmental data

The current backend uses the following external context:

| Data source | Measurements | Role in GreenPulse |
|---|---|---|
| Open-Meteo Forecast API | Rainfall (1h, 24h, 72h), surface pressure | Rainfall stress calculation and contextual monitoring |
| Open-Meteo Air Quality API | PM₂.₅ and PM₁₀ | AQI calculation and environmental-quality scoring |

Rainfall scoring considers short-duration intensity and accumulated rainfall. The lowest available period score is used as the rainfall stress score.

The AQI module calculates pollutant sub-indices using the breakpoint tables implemented in the repository. The highest valid sub-index determines the overall AQI, which is then converted to a GreenPulse score. Surface pressure is currently exposed as context and is not included in the EMS formula.

---

## Hardware

The current firmware targets an ESP32 DevKit and defines the following sensor interfaces:

| Hardware | Measurement / purpose | ESP32 interface |
|---|---|---|
| ESP32 DevKit | Processing and connectivity | Main controller |
| DHT11 | Temperature and humidity | GPIO 4 |
| Soil-moisture sensor module | Soil moisture | GPIO 34 (analog) |
| LM393 sound sensor module | Sound activity | GPIO 35 (analog) |
| IR activity sensor | Local movement/activity input | GPIO 27 |
| MQ-135 module | Gas-sensor input / estimated CO₂ | GPIO 32 (analog) |
| NEO-6M GPS | Geographic coordinates | UART RX 16, TX 17 |

### Firmware processing

The firmware follows this sequence:

```text
Sensor reading
      ↓
Sampling
      ↓
Circular-buffer smoothing
      ↓
Normalisation
      ↓
Parameter-score calculation
      ↓
Telemetry structure
      ↓
JSON serialisation
      ↓
MQTT publication
```

The configured sensor sampling interval is approximately two seconds. Soil and sound readings use circular buffers to smooth selected measurements before processing.

### Calibration and measurement limitations

- The soil sensor's dry and wet ADC reference values are provisional and need calibration against the deployed sensor and soil.
- The LM393 sound module is used to derive a sound-activity proxy from ADC variation. It does **not** provide calibrated sound-pressure level in dB.
- MQ-135 ppm values are estimates based on initial ADC-to-concentration calibration constants. They should not be treated as reference-grade CO₂ measurements.
- A GPS fallback coordinate is explicitly marked as `FALLBACK`, so it is not mistaken for a valid GPS fix.

The project overview also proposes a field-ready hardware direction, including improved temperature/humidity sensors, more suitable soil probes, local particulate and CO₂ sensing, rainfall and pressure instrumentation, weatherproof enclosures, solar/battery power, and connectivity options for mountainous terrain. These are future deployment considerations rather than a claim that all such hardware is currently integrated.

---

## Software stack

| Layer | Technologies |
|---|---|
| Firmware | C++, Arduino framework, PlatformIO |
| Microcontroller | ESP32 |
| Sensor and utility libraries | DHT Sensor Library, Adafruit Unified Sensor, TinyGPSPlus |
| Serialisation | ArduinoJson |
| Messaging | MQTT, Mosquitto, PubSubClient |
| Backend | Python, FastAPI, Uvicorn |
| Telemetry validation | Pydantic |
| Database | [Neon](https://neon.tech/) (cloud-hosted PostgreSQL), SQLAlchemy |
| MQTT subscriber | Paho MQTT |
| External context | Open-Meteo Forecast API, Open-Meteo Air Quality API |
| Numerical processing | NumPy |
| Advisory generation | Ollama, Llama |
| Dashboard | Streamlit, Pandas, PyDeck |

---

## Repository structure

```text
GreenPulse/
├── getting-started/
│   └── installation.md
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

## Installation

Setup instructions are maintained separately to keep the project overview focused.

See **[Getting Started & Installation](getting-started/installation.md)** for prerequisites, environment configuration, firmware setup, and instructions for running the broker, backend, and dashboard.

---

## API reference

The FastAPI backend listens on port `8000` by default.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | API status |
| `POST` | `/readings` | Validate and store a sensor reading |
| `GET` | `/latest` | Retrieve the latest reading |
| `GET` | `/history` | Retrieve the latest 10 readings |
| `GET` | `/readings/all` | Retrieve all stored readings |
| `GET` | `/dashboard/current` | Run the EMS pipeline and return dashboard state |
| `WebSocket` | `/ws` | Receive telemetry broadcasts |

Interactive Swagger documentation:

```text
http://localhost:8000/docs
```

### Dashboard response

The `/dashboard/current` endpoint groups its response into:

- `ems`: total score, three dimension scores, alert level, primary driver, and advisory.
- `local_telemetry`: selected values from the most recent ESP32 reading.
- `environmental_context`: rainfall, rainfall score, AQI, AQI category, AQI score, and surface pressure.

The endpoint runs the EMS pipeline when requested. It therefore depends on the required sensor scores being present and on successful retrieval of the configured external environmental context.

---

## Telemetry format

The firmware publishes JSON telemetry on the configured MQTT topic. The backend schema accepts these fields:

| Field | Description |
|---|---|
| `temperature_c` | Temperature in degrees Celsius |
| `temperature_score` | Normalised temperature score |
| `humidity_percent` | Relative humidity percentage |
| `humidity_score` | Normalised humidity score |
| `soil_moisture` | Soil moisture measurement |
| `soil_score` | Soil condition score |
| `sound_activity` | Sound activity proxy |
| `sound_score` | Sound activity score |
| `pir_activity` | Movement/activity measurement |
| `pir_score` | Human activity score |
| `co2_ppm` | Estimated CO₂ concentration |
| `co2_score` | CO₂ score |
| `latitude` | Latitude in decimal degrees |
| `longitude` | Longitude in decimal degrees |
| `gps_source` | GPS location source: `GPS` or `FALLBACK` |

Scores are expected on the 0–100 scale. The database generates the record `id` and `time`; these do not need to be sent by the ESP32.

Example payload (illustrative values):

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

To inspect messages directly from the broker:

```bash
mosquitto_sub -h YOUR_MQTT_BROKER_HOST -p 1883 -t greenpulse/telemetry
```

---

## Dashboard

The Streamlit interface currently displays:

- Overall EMS and alert classification.
- Ground Stability, Human Pressure, and Environmental Quality scores.
- Primary driver and generated advisory.
- Current temperature and humidity.
- Soil, sound, movement, and estimated CO₂ indicators.
- Rainfall context, AQI, and surface pressure.
- Monitoring-node location and GPS source.
- Recent telemetry charts for temperature, humidity, soil/sound/activity scores, and CO₂.

The dashboard reads from `/dashboard/current`, `/latest`, and `/history`. Its current refresh interval is five seconds.

---

## Current implementation and limitations

The distinction between a working prototype and the broader GreenPulse vision is important.

### Implemented in this repository

- ESP32 firmware for the configured sensor interfaces.
- Sensor sampling, selected circular-buffer smoothing, parameter-score calculations, and JSON telemetry serialisation.
- Wi-Fi and MQTT publishing through PubSubClient.
- FastAPI application with REST endpoints.
- MQTT subscription and PostgreSQL persistence.
- WebSocket telemetry broadcasting.
- Open-Meteo weather and air-quality retrieval.
- AQI, rainfall, EMS dimension, and overall EMS calculations.
- Deterministic alert classification and action playbook.
- Ollama-based advisory wording with validation and fallback.
- Streamlit dashboard with current readings, environmental context, map, and recent telemetry charts.

### Limitations to account for

- The current architecture is centred on a single monitoring node; multi-node coordination and a destination-wide network are not yet established by this codebase.
- Sensor calibration is provisional and requires controlled testing and site-specific field validation.
- The LM393 sound module provides an activity proxy rather than calibrated sound-level measurements.
- MQ-135-derived CO₂ values are estimates and require appropriate calibration.
- When GPS data is unavailable, fallback coordinates are used and marked accordingly.
- The current EMS pipeline requires the expected ESP32-derived scores. Missing scores can prevent the dashboard EMS calculation from completing.
- The dashboard's EMS endpoint depends on external weather and air-quality services being reachable and returning usable observations.
- The project overview describes ML models trained on public/Kaggle data rather than Meghalaya-specific field data. The currently inspected backend pipeline is based on deterministic EMS logic and a constrained LLM advisory; it should not be represented as a field-validated landslide prediction system.
- EMS thresholds and weights are prototype choices, not certified hazard thresholds.

**GreenPulse is a decision-support prototype, not a certified early-warning system.** It must not replace official forecasts, geological assessments, emergency services, or expert judgement.

---

## Future direction

The project overview proposes evolving GreenPulse from a prototype monitoring node into a deployable environmental intelligence layer.

Potential development directions include:

1. **Field-ready sensing:** improved sensor accuracy, appropriate calibration, weatherproof enclosures, and solar/battery-powered nodes.
2. **Mountainous-terrain connectivity:** combinations of 4G/LTE, Wi-Fi, and local wireless gateways.
3. **Offline-first operation:** local data storage, EMS calculation, and alerts that continue during connectivity loss, followed by cloud synchronisation.
4. **Multi-node GIS monitoring:** site maps that combine observations from several deployment locations.
5. **Visitor-pressure intelligence:** estimation of visitor density and activity patterns to support destination management.
6. **Field-data infrastructure:** longitudinal, site-specific datasets for validating and improving environmental models.
7. **Operational decision support:** automated alerts, historical trends, and sustainability reporting for site operators, research institutions, conservation teams, and relevant public agencies.

These items describe the proposed direction of the project. They should be treated as future work until implemented and validated.

---

## Team

**Samridh Sarkar** — System design, architecture, technical planning, firmware, and backend development.

**Saumyapriyo Mandal** — Frontend design and implementation.

**Vivek Gupta** — Machine-learning implementation and model integration.

---

<p align="center">
  <strong>GreenPulse</strong>
  <br />
  Sense. Understand. Visualise.
  <br />
  <em>Making environmental conditions visible, locally and in real time.</em>
</p>