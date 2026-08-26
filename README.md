# IoT Energy Monitor

IoT Energy Monitor ist eine IoT-Plattform zur Energieüberwachung, die zwei Ansätze für die Gerätekommunikation innerhalb eines Systems demonstriert:

| Gerät | Name | Kommunikation |
|---|---|---|
| `DEV-001` | HTTP-Energiezähler | HTTP mit einem gerätespezifischen API-Schlüssel |
| `DEV-002` | MQTT-Energiezähler | MQTT über Eclipse Mosquitto |

Beide Geräte verwenden dasselbe Laravel-Backend, dieselbe MySQL-Datenbank, dieselben Energieanalysen und dasselbe Dashboard.

![Dashboard des IoT Energy Monitor](docs/screenshots/dashboard-overview.png)

Beide Geräte werden unabhängig voneinander im selben Dashboard überwacht. Messwerte und Analysen beziehen sich dabei jeweils auf das ausgewählte Gerät.

## Was das Projekt demonstriert

- IoT-Datenerfassung über REST/HTTP und Publish/Subscribe-Kommunikation über MQTT
- Eclipse Mosquitto mit einem serverseitigen Laravel-MQTT-Consumer
- Durchsetzung des gerätespezifischen Übertragungswegs und Trennung der Gerätedaten
- Einen gemeinsamen `MeasurementIngestionService` für beide Erfassungswege
- Echtzeitdarstellung von Telemetriedaten, Leistungsverläufen und Energieanalysen
- Ein responsives Dashboard auf Basis gerätespezifischer Lese-APIs
- Eine Docker-basierte lokale Umgebung sowie automatisierte Unit- und Feature-Tests

## Architektur

```text
DEV-001: HTTP-Energiezähler
        |
        | HTTP + X-Device-Key
        v
Laravel-REST-API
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
Laravel-MQTT-Consumer
        ^
        |
Eclipse Mosquitto
        ^
        | MQTT
DEV-002: MQTT-Energiezähler


MySQL
  |
  +--> Gerätespezifische Lese-APIs -----+
  |                                     |
  +--> EnergyAnalyticsService ----------+--> Dashboard
```

Transportspezifische Authentifizierung und Validierung erfolgen an den HTTP- und MQTT-Schnittstellen. Nachdem eine Nachricht akzeptiert wurde, verwenden beide Wege denselben Erfassungsdienst, dasselbe Speichermodell, dieselben Lese-APIs und dieselbe Analyselogik.

## HTTP im Vergleich zu MQTT

| Gerät | Transport | Pfad |
|---|---|---|
| `DEV-001` | HTTP | Gerät → REST-API → Laravel |
| `DEV-002` | MQTT | Gerät → Mosquitto → Laravel-Consumer |

Das HTTP-Gerät authentifiziert sich mit `X-Device-Key`; die Identität des MQTT-Geräts wird aus seinem Topic abgeleitet. Versucht ein Gerät, den falschen Transportweg zu verwenden, wird die Anfrage abgelehnt. Gültige Messwerte aus beiden Wegen gelangen dagegen in den gemeinsamen `MeasurementIngestionService`.

## Dashboard

Das Dashboard bietet:

- Geräteauswahl mit HTTP-/MQTT-Transportkennzeichnung
- Online-/Offline-Status und Zeitpunkt des letzten Kontakts
- Spannung, Stromstärke und Leistung in Echtzeit
- Einen aktuellen Leistungsverlauf und die neuesten Messwerte
- Gerätespezifische Analysen des Energieverbrauchs

![Aktuelle IoT-Messwerte](docs/screenshots/recent-measurements.png)

Die Messwerte von `DEV-001` und `DEV-002` bleiben beim Wechsel zwischen den Geräten vollständig voneinander getrennt.

## Energieanalyse

Gespeicherte Leistungswerte werden anhand der verstrichenen Zeit in Energie umgerechnet:

```text
Leistungswerte + verstrichene Zeit → Wh → kWh
```

Der Analysedienst verwendet die Trapezregel und einen konfigurierbaren maximalen Abstand zwischen Telemetriedaten. Längere Datenlücken werden daher nicht einfach extrapoliert. Das Dashboard zeigt die Werte für heute, den Tagesdurchschnitt, den aktuellen Monat, den Monatsdurchschnitt, die letzten 30 Tage und die letzten 12 Monate an.

![Analyse des Energieverbrauchs](docs/screenshots/energy-analytics.png)

## Technologie-Stack

| Bereich | Technologien |
|---|---|
| Backend | PHP 8.3, Laravel 13 |
| Datenbank | MySQL 8.4 |
| MQTT | Eclipse Mosquitto, `php-mqtt/client` |
| Frontend | Blade, Vanilla JavaScript, Chart.js |
| Infrastruktur | Docker, Docker Compose, Nginx |
| Tests | Laravel-Feature- und Unit-Tests, PHPUnit |

## Zentrale technische Entscheidungen

1. **Ein Erfassungsdienst für beide Transportwege.** HTTP und MQTT verwenden dieselbe Persistenz- und Gerätestatuslogik.
2. **Transportspezifische Aufgaben bleiben an den Schnittstellen.** HTTP-Authentifizierung und MQTT-Topic-Validierung sind von der Speicherlogik getrennt.
3. **Das Dashboard ist transportunabhängig.** Unabhängig vom Übertragungsweg der Telemetriedaten greift es auf dieselben gerätespezifischen APIs zu.
4. **Gerätedaten bleiben voneinander getrennt.** Messwerte, aktuelle Werte und Analysen sind jeweils einem einzelnen Gerät zugeordnet.
5. **MQTT bleibt serverseitig.** Der Browser stellt keine direkte Verbindung zum Broker her.
6. **Analysen basieren auf gespeicherten Telemetriedaten.** HTTP- und MQTT-Messwerte durchlaufen denselben Berechnungsweg.
7. **Große Datenlücken werden übersprungen.** Fehlende Telemetriedaten werden nicht als kontinuierlicher Energieverbrauch interpretiert.

## Demogeräte

| Gerät | Name | Transport |
|---|---|---|
| `DEV-001` | HTTP-Energiezähler | HTTP |
| `DEV-002` | MQTT-Energiezähler | MQTT |

## Quellcode

Der vollständige Quellcode wird in einem privaten Repository verwaltet. Wenn Sie die Implementierung prüfen möchten, senden Sie mir bitte Ihren GitHub-Benutzernamen, damit ich Ihnen Zugriff gewähren kann.

## Sicherheitshinweise

- API-Schlüssel werden weder im Dashboard noch über die Lese-APIs offengelegt.
- Anonymer MQTT-Zugriff wurde ausschließlich für die lokale Entwicklung verwendet.
- Eine produktive MQTT-Bereitstellung erfordert Authentifizierung, Topic-ACLs und TLS.
- Der Browsercode enthält keine MQTT-Zugangsdaten.

## Zukünftige Verbesserungen

- MQTT-TLS und gerätespezifische ACLs
- Gerätebereitstellung
- WebSockets oder Server-Sent Events für Push-Aktualisierungen
- Benachrichtigungen
- Produktive Zeitreihenspeicherung
- Benutzerauthentifizierung
