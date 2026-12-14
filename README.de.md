🇬🇧 [English version](README.md)

# ESP32 + SHT31: Bluetooth-Proxy für Dieselheizungen mit Bluetooth + Temperatur- und Feuchtesensor für den Schuppen

> **Viele Dieselheizungen (z. B. VEVOR) haben nur Bluetooth. Dieser ESP32 bringt sie per WLAN in Home Assistant**, und misst nebenbei Temperatur und Luftfeuchte im Schuppen.

[ESPHome](https://esphome.io)-Firmware für einen ESP32 in Schuppen, Werkstatt oder Garage. Er macht zwei Dinge:

1. **Bluetooth-Proxy**: Er verbindet eine chinesische Diesel-Standheizung (die per Bluetooth-App gesteuerten Geräte) mit [Home Assistant](https://www.home-assistant.io), auch wenn der Home-Assistant-Rechner selbst dort keinen Bluetooth-Empfang hat.
2. **Klimastation**: Mit einem SHT31 misst er Temperatur und Luftfeuchte und macht daraus Werte, die im Schuppen wichtig sind: Taupunkt, Kondenswasser- und Schimmelrisiko, Frostwarnung, Tages-Minimum und -Maximum.

Gebaut wurde das für einen Schuppen mit schwachem WLAN (-75 bis -80 dBm): sparsames passives Bluetooth-Scannen, reduzierter CPU-Takt, gefilterte Updates.

> **Sicherheit.** Das Projekt liest und zeigt nur an. Es enthält **bewusst keine Automatik, die die Heizung einschaltet**. Bau so etwas nur, wenn du die Risiken (Brand, Kohlenmonoxid, unbeaufsichtigter Betrieb) wirklich verstehst. Nutzung auf eigene Gefahr, siehe [LICENSE](LICENSE).

## Funktionen

- SHT31 (I2C) für Temperatur und Luftfeuchte
- **Taupunkt, absolute Feuchte, Abstand zum Taupunkt** und eine **Schimmelrisiko**-Bewertung im Klartext
- **Zweistufiger Temperatur-Offset** (`Offset New` und `Apply Offset`) gegen die Eigenerwärmung des ESP32; die korrigierte **Luftfeuchte wird aus dem Taupunkt neu berechnet**
- **Frostgefahr** mit Hysterese, **Tages-Minimum und -Maximum**
- **Heizpuls für den Sensor**: Das Heizelement im SHT31 bleibt aus (Dauerheizen verfälscht die Messung). Es wird nur bei mehr als 95 % Feuchte für 30 Sekunden eingeschaltet, höchstens einmal pro Stunde. Währenddessen und 5 Minuten danach werden keine Werte gesendet.
- **Bluetooth-Proxy** und ein Signalsensor für die Heizung
- **Status-LED** mit Blinkcodes: schnelles Blinken = kein WLAN, Doppelblinken alle 3 s = Home Assistant oder Heizung nicht erreichbar
- Diagnose: WLAN-Signal, Laufzeit, Chip-Temperatur, freier Speicher, Neustart-Grund
- Werte werden nur bei Änderung gesendet (Temperatur ab 0,2 °C, Feuchte ab 1 %, spätestens alle 15 Minuten)

Die Entitäten heißen im Projekt englisch (z. B. `Temperature`, `Frost Risk`). Du kannst die Namen in der YAML-Datei beliebig ändern.

## Hardware

| Teil | Hinweis |
|---|---|
| ESP32-Entwicklerboard (klassischer ESP32) | Braucht Bluetooth |
| SHT31-Platine (GY-SHT31-D) | I2C-Adresse `0x44` |
| Optional: LED mit Widerstand | Standard ist die Onboard-LED an GPIO2 |
| Heizung mit Bluetooth-Steuerung | Mit einer Home-Assistant-Integration |

Verkabelung: [docs/wiring.md](docs/wiring.md)

Gehäuse: Ich verwende das 3D-druckbare [ESP32 Wroom Case with Sensor SHT31](https://www.printables.com/model/646229-esp32-wroom-case-with-sensor-sht31) von Yetti auf Printables. Es gehört nicht zu diesem Projekt; bitte die Lizenz dort prüfen.

## Schnellstart

1. ESPHome installieren (Home-Assistant-Add-on oder `pip install esphome`).
2. `esp32-shed-climate.yaml` und `secrets.example.yaml` in den ESPHome-Ordner kopieren, die zweite in `secrets.yaml` umbenennen und ausfüllen. Den API-Schlüssel erzeugst du mit `openssl rand -base64 32`.
3. Im Block `substitutions:` am Anfang der YAML anpassen: `heater_mac` (Bluetooth-MAC der Heizung), `heater_entity` (eine Entität der Heizung in Home Assistant, für den LED-Code „Heizung nicht erreichbar“), Pins und Schwellwerte.
4. Das erste Mal per USB flashen, danach per WLAN (OTA).
5. In Home Assistant das ESPHome-Gerät hinzufügen und die Integration deiner Heizung einrichten, zum Beispiel die [Diesel Heater Integration](https://github.com/Spettacolo83/homeassistant-diesel-heater) (früher „Vevor Heater“, Installation über den Marketplace (früher HACS) als benutzerdefiniertes Repository). Sie nutzt den Proxy automatisch.
6. Den Sensor **abseits vom ESP32** montieren und den Offset abgleichen ([docs/calibration.md](docs/calibration.md)).

## Wie es funktioniert

- **Eigenerwärmung:** Der SHT31 sitzt nahe am warmen ESP32 und misst zu hoch. Die Firmware zieht einen abgeglichenen Offset ab. *Taupunkt* und *absolute Feuchte* werden aus den **unkorrigierten** Werten berechnet (beide am selben, etwas wärmeren Ort gemessen), damit der Wassergehalt stimmt. Die *relative Feuchte* wird danach für die **korrigierte** Lufttemperatur neu berechnet (Magnus-Formel) und bei 100 % gedeckelt.
- **Warum das Sensor-Heizelement aus ist:** Dauerheizen erhöht die Temperatur um mehrere Grad und senkt die Feuchte. Es wird nur kurz eingesetzt, um Kondenswasser am Sensor zu vertreiben.
- **Warum passiv scannen:** Ein dauernd scannender ESP32 wird wärmer und der Proxy wird dadurch kaum besser. 30 ms alle 320 ms reichen für Heizungen, die ihre Signale regelmäßig wiederholen.

## Tipps

- Den Sensor **unterhalb und weg** vom ESP32 montieren, am besten an einem kurzen Kabel außerhalb des Gehäuses.
- Vor dem Offset mindestens eine halbe Stunde mit einem echten Thermometer im Schuppen vergleichen und in einer anderen Jahreszeit noch einmal prüfen. Ein sehr großer Offset deutet auf eine ungünstige Montage hin.
- Bei schwachem WLAN `power_save_mode: none` lassen. Bei gutem Signal erzeugt `light` weniger Wärme.

## Lizenz

[MIT](LICENSE)


## Heizungs-Integration

Getestet mit einer VEVOR-Dieselheizung (Protokoll "ABBA / HeaterCC") und der Marketplace-Integration (früher HACS) [homeassistant-diesel-heater](https://github.com/Spettacolo83/homeassistant-diesel-heater). Sie unterstützt Vevor, HeaterCC, Sunster u. a. und nutzt ESPHome-Bluetooth-Proxys. Keine Verbindung zum Projekt.
