# IoT Energy Monitor

IoT Energy Monitor is an IoT energy monitoring platform built to demonstrate two device communication approaches within one system:

| Device | Name | Communication |
|---|---|---|
| `DEV-001` | HTTP Energy Meter | HTTP with a per-device API key |
| `DEV-002` | MQTT Energy Meter | MQTT through Eclipse Mosquitto |

Both devices use the same Laravel backend, MySQL storage, energy analytics, and dashboard.

![IoT Energy Monitor Dashboard](docs/screenshots/dashboard-overview.png)

Both devices are monitored independently in the same dashboard, with measurements and analytics scoped to the selected device.

## What the Project Demonstrates

- REST/HTTP IoT ingestion and MQTT publish/subscribe messaging
- Eclipse Mosquitto with a server-side Laravel MQTT consumer
- Per-device transport enforcement and device isolation
- A shared `MeasurementIngestionService` for both ingestion paths
- Real-time telemetry display, power trends, and energy analytics
- A responsive dashboard backed by device-scoped read APIs
- A Dockerized local environment and automated unit and feature tests

## Architecture

```text
DEV-001: HTTP Energy Meter
        |
        | HTTP + X-Device-Key
        v
Laravel REST API
        |
        v
AuthenticateDevice
        |
        +-----------------------------+
                                      |
                                      v
                        MeasurementIngestionService
                                      |
                                      v
                                    MySQL
                                      ^
                                      |
                        MeasurementIngestionService
                                      ^
                                      |
        +-----------------------------+
        |
MqttMeasurementHandler
        ^
        |
Laravel MQTT Consumer
        ^
        |
Eclipse Mosquitto
        ^
        | MQTT
DEV-002: MQTT Energy Meter


MySQL
  |
  +--> Device-scoped read APIs --------+
  |                                    |
  +--> EnergyAnalyticsService ---------+--> Dashboard
```

Transport-specific authentication and validation stay at the HTTP and MQTT boundaries. After a message is accepted, both paths use the same ingestion service, storage model, read APIs, and analytics logic.

## HTTP vs MQTT

| Device | Transport | Path |
|---|---|---|
| `DEV-001` | HTTP | Device → REST API → Laravel |
| `DEV-002` | MQTT | Device → Mosquitto → Laravel consumer |

The HTTP device authenticates with `X-Device-Key`; the MQTT device identity comes from its topic. A device attempting to use the wrong transport is rejected, while valid measurements from both paths finish in the shared `MeasurementIngestionService`.

## Dashboard

The dashboard provides:

- device selection with HTTP/MQTT transport badges
- online/offline state and last-seen time
- voltage, current, and real-time power
- a recent power trend and recent measurements
- device-specific energy consumption analytics

![Recent IoT Measurements](docs/screenshots/recent-measurements.png)

Measurements from `DEV-001` and `DEV-002` remain isolated when users switch between devices.

## Energy Analytics

Stored power samples are converted to energy using elapsed time:

```text
Power samples + elapsed time → Wh → kWh
```

The analytics service uses trapezoidal integration and a configurable maximum telemetry gap, so long gaps are not blindly extrapolated. The dashboard reports Today, Daily Average, Current Month, Monthly Average, Last 30 Days, and Last 12 Months.

![Energy Consumption Analytics](docs/screenshots/energy-analytics.png)

## Technology Stack

| Area | Technologies |
|---|---|
| Backend | PHP 8.3, Laravel 13 |
| Database | MySQL 8.4 |
| MQTT | Eclipse Mosquitto, `php-mqtt/client` |
| Frontend | Blade, vanilla JavaScript, Chart.js |
| Infrastructure | Docker, Docker Compose, Nginx |
| Testing | Laravel feature and unit tests, PHPUnit |

## Key Engineering Decisions

1. **One ingestion service for both transports.** HTTP and MQTT share persistence and device-state behavior.
2. **Transport concerns stay at the boundaries.** HTTP authentication and MQTT topic validation remain outside storage logic.
3. **The dashboard is transport-agnostic.** It reads the same device-scoped APIs regardless of how telemetry arrived.
4. **Device data stays isolated.** Measurements, latest readings, and analytics are scoped to one device.
5. **MQTT remains server-side.** The browser never connects directly to the broker.
6. **Analytics use stored telemetry.** HTTP and MQTT measurements follow the same calculation path.
7. **Large gaps are skipped.** Missing telemetry is not treated as continuous energy consumption.

## Demo Devices

| Device | Name | Transport |
|---|---|---|
| `DEV-001` | HTTP Energy Meter | HTTP |
| `DEV-002` | MQTT Energy Meter | MQTT |

## Source Code

The full source code is maintained in a private repository. If you would like to review the implementation, please send me your GitHub username and I can grant access.

## Security Notes

- API keys are not exposed through the dashboard or read APIs.
- MQTT anonymous access was used only for local development.
- A production MQTT deployment would require authentication, topic ACLs, and TLS.
- Browser code contains no MQTT credentials.

## Future Improvements

- MQTT TLS and per-device ACLs
- device provisioning
- WebSockets or Server-Sent Events for push updates
- alerting
- production time-series storage
- user authentication
