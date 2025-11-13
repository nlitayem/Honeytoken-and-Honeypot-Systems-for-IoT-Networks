# HoneyESP — ESP32‑S3 Micro‑Honeypot with Honeytokens

**License:** MIT • **Target:** ESP‑IDF v5.x (ESP32‑S3) • **Status:** PoC

This repository contains a resource‑constrained deception framework for IoT, inspired by
*"Honeytoken and Honeypot Systems for IoT Networks: Proof of Concept and Implementation using ESP32‑S3"*.
It emulates believable but **safe** services (HTTP, TCP banner/Telnet‑like, MQTT stub, CoAP stub),
exposes **per‑device honeytokens**, and emits **high‑signal telemetry** (NDJSON + ATT&CK tags),
all under tight CPU/RAM/power budgets.

> **Ethical use only**: operate this on networks you are authorized to monitor.

## Quick start

```bash
idf.py set-target esp32s3
idf.py menuconfig           # configure Wi‑Fi & "HoneyESP" options
idf.py build flash monitor
```

**Default ports**: HTTP 8080, Banner 2323, MQTT 1883, CoAP 5683  
**Logs**: `/spiffs/telemetry.ndjson` (NDJSON).  
**Uplink (optional)**: UDP to `CONFIG_HESP_UPLINK_ADDR:CONFIG_HESP_UPLINK_PORT`.

## Telemetry examples

```json
{"ts":"2025-11-12T11:19:06Z","type":"http","path":"/config","peer":"sha256:...","attck":"TA0006"}
{"ts":"2025-11-12T11:19:10Z","type":"conn","svc":"telnet","user":"admin","peer":"sha256:...","attck":"TA0108"}
{"ts":"2025-11-12T11:19:21Z","type":"token_use","svc":"mqtt","peer":"sha256:...","attck":"TA0006"}
```

## Project layout

```text
esp32s3-honey-mit/
├─ CMakeLists.txt
├─ partitions.csv
├─ sdkconfig.defaults
├─ Kconfig.projbuild
├─ .gitignore
├─ .github/workflows/build.yml
├─ README.md
├─ LICENSE
├─ THIRD_PARTY_NOTICES.md
└─ main/
   ├─ CMakeLists.txt
   ├─ config.h
   ├─ telemetry.h
   ├─ telemetry.c
   ├─ honeytoken.h
   ├─ honeytoken.c
   ├─ services.h
   ├─ svc_http.c
   ├─ svc_tcp_banner.c
   ├─ svc_mqtt.c
   ├─ svc_coap.c
   ├─ power_mgr.h
   ├─ power_mgr.c
   └─ main.c
```

## License

- Code in this repository is licensed under the **MIT License** (see `LICENSE`).
- This project builds against **ESP‑IDF** and its components (e.g., lwIP, mbedTLS),
  which are licensed under their respective upstream licenses (Apache‑2.0, BSD, etc.).
  See `THIRD_PARTY_NOTICES.md` for details.

## GitHub CI (optional)

A minimal GitHub Actions workflow (`.github/workflows/build.yml`) builds the firmware
inside the official Espressif Docker image for IDF v5.2.

## Security & Responsibility

- The emulated services are **read‑only** and intentionally shallow.
- Honeytokens are **synthetic** and rotate periodically.
- IP addresses are hashed by default (privacy‑preserving).
- Use responsibly and lawfully.
