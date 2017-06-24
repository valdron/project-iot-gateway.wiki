# Ausführen der Beispiele
## Starten des Beispiel OPC-Servers

Falls nach der Anleitung gebuildet wurde kann der Beispiel-Server wie folgt gestartet werden:
```bash
./build/OPCTest/Server_v2
```

## Starten des IoT-Gateways
### Requirements
* Es läuft ein OPC UA Server auf der in der Konfigurationsdatei angegebenen Adresse
* Es läuft ein MQTT Broker auf der in der Konfigurationsdatei angegebenen Adresse

### Running

```bash
cd build
./IoTGateway -f main_config.xml
```

## Starten der Visualisierung
### Requirements
Der MQTT-Broker ist über die adresse `localhost:1884` über das websocket-Protokoll erreichbar

### Starten
Dann kann einfach die `.html` Datei im /project_visual Ordner in einem Browser öffnen
