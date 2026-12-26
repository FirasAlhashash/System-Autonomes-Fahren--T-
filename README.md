# System Autonomes Fahren (T) – S.A.F.T

## Mein Anteil

Das Projekt ist eine Teamarbeit an der Hochschule Harz. Dieses Repository ist mein Fork, das Original liegt bei [DerNunja/System-Autonomes-Fahren--T-](https://github.com/DerNunja/System-Autonomes-Fahren--T-).

Ich habe hauptsächlich an der Kommunikation zwischen den Programmteilen gearbeitet:

- **MQTT:** Ich habe die MQTT-Kommunikation aufgebaut. Ein Skript sammelt die Daten zu Fahrspur, Objekten und Fahrzeug und gibt sie als gemeinsamen Zustand weiter ([ursprünglicher Commit](https://github.com/FirasAlhashash/System-Autonomes-Fahren--T-/commit/ee8ff13393c27b7b55cbaf2255d4c35d494b0d2c)).
- **Fahrzeugdaten:** Aufgezeichnete Simulatordaten wie Gas, Bremse und Lenkradstellung habe ich aus einer CSV-Datei abgespielt und über MQTT gesendet. Damit lässt sich die Verarbeitung auch ohne laufenden Simulator testen.
- **Benutzeroberfläche:** Mit Tkinter habe ich ein Fenster gebaut, das die empfangenen Daten anzeigt.
- **Videoübertragung:** Ich habe an der Übertragung mit NDI mitgearbeitet und erste Skripte zum Senden und Empfangen geschrieben.

Von meinem Code ist im aktuellen Stand noch das Sammelskript `src/mqtt/mqtt_broker.py` enthalten. Die Oberfläche und die Simulation der Fahrzeugdaten liegen im Branch [`mqtt`](https://github.com/FirasAlhashash/System-Autonomes-Fahren--T-/tree/mqtt/mqtt). Die heutigen NDI-Skripte bauen auf meinen ersten Versionen auf und wurden im Team stark erweitert.

---

## Projektüberblick

Ziel ist ein System für **autonomes Fahren im Fahrsimulator der Hochschule Harz**.
Das Kamerabild des Simulators wird per NDI übertragen. Ein neuronales Netz erkennt die Fahrspur, daraus wird ein Lenkbefehl berechnet und per MQTT an den Simulator geschickt.

*(Das „T“ steht aktuell noch offen – Vorschläge sind willkommen!)*

---

## Aktueller Stand

| Ordner | Inhalt |
|---|---|
| [`src/ndi_tools`](src/ndi_tools) | Video senden und empfangen. `receiver_video.py` ist das Hauptskript mit Spurerkennung und Lenkung. |
| [`src/LaneDetection`](src/LaneDetection) | Spurerkennung mit Ultra-Fast-Lane-Detection-v2 (ResNet-34) |
| [`src/World`](src/World) | Weltmodell: berechnet aus den Spuren Abstand zur Mitte, Richtung und Krümmung |
| [`src/drive`](src/drive) | Lenkregler und Ausgabe an einen virtuellen Xbox-Controller oder ein Thrustmaster-Lenkrad |
| [`src/mqtt`](src/mqtt) | Fasst die Sensordaten zusammen und sendet sie unter `world/state` |
| [`little_helper`](little_helper) | Skripte zur Vorbereitung von Trainingsdaten ([Beschreibung](little_helper/README.md)) |

**Früher vorhanden, nicht mehr in `main`:**

- Tkinter-Oberfläche, Abspielen der Fahrzeugdaten und simulierte Objektdaten (Branch `mqtt`)

**In eigenen Branches, nicht in `main`:**

- Schildererkennung mit YOLO (Branch `vision`)
- Weltmodell mit Objekterkennung (Branch `Weltmodell`)

---

## Setup & Nutzung

Benötigt werden Python ab 3.10, [uv](https://docs.astral.sh/uv/), ein Mosquitto-Broker, die NDI-Tools und für die Spurerkennung in Echtzeit eine CUDA-fähige Grafikkarte.

```bash
# Repository klonen
git clone https://github.com/DerNunja/System-Autonomes-Fahren--T-.git
cd System-Autonomes-Fahren--T-

# Abhängigkeiten installieren
uv sync
```

Die Modellgewichte `culane_res34.pth` sind nicht im Repository. Sie gehören nach `src/LaneDetection/weights/`.

```bash
mosquitto -p 1883                            # MQTT-Broker starten
uv run src/ndi_tools/sender_video.py         # Video senden, vorher VIDEO_PATH anpassen
uv run src/ndi_tools/receiver_video.py       # Spurerkennung und Lenkbefehle
uv run src/drive/mqtt_to_thrustmaster.py     # Lenkrad ansteuern, vorher BROKER eintragen
uv run src/mqtt/mqtt_broker.py               # optional: Sensordaten zusammenfassen
```

Für den virtuellen Xbox-Controller gibt es `src/drive/mqtt_to_xbox.py`. Dafür wird zusätzlich das Paket `vgamepad` benötigt.

Mehr zu Aufbau und MQTT-Topics steht in [SETUP.md](SETUP.md). Dort stehen teilweise noch alte Pfade: Statt `Behavioural_Cloning_Basic/` heißt der Ordner jetzt `src/`, und `ui_world.py` gibt es in `main` nicht mehr.

---

## Geplante Erweiterungen

Schon umgesetzt sind die Spurerkennung mit UFLD, das Weltmodell für die Fahrspur und die Kommunikation über MQTT. Noch offen sind:

* Integration eines neuronalen Fahrmodells (Behavioural Cloning)
* Segmentierung mit SegFormer
* Web-Interface zur Visualisierung

---

## Mitwirken

Ideen, Verbesserungen oder Namensvorschläge für das **„T“** sind ausdrücklich willkommen!
Erstelle einfach ein Issue oder öffne einen Pull Request.

---

## Resources

Ultra-Fast-Lane-Detection-v2 pyTorch Implementation (verwendet in [`src/LaneDetection`](src/LaneDetection))
https://github.com/cfzd/Ultra-Fast-Lane-Detection-v2?tab=readme-ov-file
