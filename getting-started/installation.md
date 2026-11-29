# Getting Started & Installation

This guide covers the prerequisites and setup steps for running GreenPulse locally. For the system overview, architecture, EMS methodology, API, and project scope, see the [main README](../README.md).

---

## Getting started

### Prerequisites

- Git
- Python with support for the syntax used by the backend (Python 3.10+ recommended)
- PlatformIO CLI or the PlatformIO IDE extension
- ESP32 DevKit and supported sensors
- Mosquitto MQTT broker and client utilities
- A [Neon](https://neon.tech/) account and a PostgreSQL project/database
- Ollama and the configured local model (optional; the backend has a fallback advisory path)

### 1. Clone the repository

```bash
git clone https://github.com/radicalSanta/GreenPulse.git
cd GreenPulse
```

### 2. Set up the MQTT broker

Install Mosquitto using your distribution's package manager.

**Debian / Ubuntu**

```bash
sudo apt update
sudo apt install mosquitto mosquitto-clients
sudo systemctl enable --now mosquitto
```

**Fedora**

```bash
sudo dnf install mosquitto
sudo systemctl enable --now mosquitto
```

**Arch Linux**

```bash
sudo pacman -S mosquitto
sudo systemctl enable --now mosquitto
```

The ESP32 and backend must be able to reach the broker. For LAN testing, configure a listener reachable from the ESP32 and permit the MQTT port on the local firewall. Do not expose an anonymous broker to the public internet.

### 3. Configure the backend

```bash
cd GreenPulseBackend/app

python -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt

cp .env.example .env
```

Create a PostgreSQL project on [Neon](https://neon.tech/). In the Neon dashboard, open the project’s **Connect** dialog and copy its PostgreSQL connection string. Use the connection string for the database and branch you intend to run GreenPulse against.

Paste that Neon connection string into `DATABASE_URL` in the backend's `.env` file:

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST/DBNAME?sslmode=require"
MQTT_BROKER=YOUR_MQTT_BROKER_HOST
MQTT_PORT=1883
MQTT_TOPIC=greenpulse/telemetry
OLLAMA_URL=http://localhost:11434/api/generate
OLLAMA_MODEL=llama3.2:1b
```

Replace the example `DATABASE_URL` with the actual connection string copied from Neon; do not use the placeholder values. Keep the connection string intact, including its SSL query parameter if Neon provides one. The MQTT broker and topic must match the firmware configuration.

The backend loads environment variables from `.env`. It requires the Neon PostgreSQL connection string in `DATABASE_URL` during startup and creates the `sensor_readings` table through SQLAlchemy's metadata initialisation.

### 4. Configure the firmware

Open `GreenPulseFirmware/` in PlatformIO.

Before flashing, configure the local development settings in `src/config.h`:

- Wi-Fi SSID and password.
- MQTT broker address, port, and topic.
- Sensor pin assignments.
- Sensor calibration values and GPS fallback coordinates, where appropriate.

Build and upload:

```bash
cd ../../GreenPulseFirmware
pio run
pio run --target upload
pio device monitor
```

The serial monitor is configured for 115200 baud.

### 5. Configure Ollama (optional)

Install Ollama, start its local service, and pull the model configured in the backend environment:

```bash
ollama pull llama3.2:1b
```

The current advisory implementation calls the Ollama generate endpoint. When Ollama is unavailable or its response fails validation, a deterministic fallback advisory is returned. EMS calculation and action selection do not depend on the language model.

### 6. Run the backend

From `GreenPulseBackend/app`, with the virtual environment active:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

For same-machine development, `127.0.0.1` can be used instead of `0.0.0.0`. Expose the backend to the LAN only when required and protect it accordingly.

### 7. Run the dashboard

Open a separate terminal:

```bash
cd GreenPulseFrontend

python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
```

Set `API_BASE_URL` in `GreenPulseFrontend/app.py` to the address of the backend instance, then run:

```bash
streamlit run app.py
```

The current dashboard refreshes every five seconds.

---