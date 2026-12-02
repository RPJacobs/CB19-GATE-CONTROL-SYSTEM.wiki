[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki) · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/English) · **Deutsch**

Ein ESP32 ersetzt das CHOW-WLAN-Modul am seriellen Anschluss einer TMT-CB19-Drehtorsteuerung. Die CB19 steuert weiterhin die Motoren, überwacht ihre Eingänge und meldet die Torposition. Der ESP32 stellt diese Informationen im Web-Dashboard, in Home Assistant und über Homebridge bereit. Die Bedienung erfolgt im lokalen Netz.

## Inhalt

- [Wie wir das TMT CHOW Protokoll entschlüsselt haben](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Wie-wir-das-TMT-CHOW-Protokoll-entschl%C3%BCsselt-haben)
- [Serielles Protokoll und Torstatus](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Serielles-Protokoll-und-Torstatus)
- [Installation auf dem ESP32](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Installation-auf-dem-ESP32)
- [Einstellungen und Einlernen](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Einstellungen-und-Einlernen)
- [Home Assistant auf Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Home-Assistant-auf-Deutsch)
- [Homebridge und MQTT](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-und-MQTT)
- [Fehlersuche](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Fehlersuche)

## Zusammenspiel der Komponenten

```mermaid
flowchart TD
    CB["CB19-Steuerplatine"] <-->|Seriell| ESP["ESP32 mit Tasmota und Berry"]
    ESP <--> WEB["Web-Dashboard auf dem ESP"]
    ESP <-->|Lokales HTTP| HA["Home Assistant"]
    ESP <-->|MQTT| M["MQTT-Broker"]
    M <--> HB["Homebridge mit Easy MQTT"]
    HB <--> APPLE["Apple Home"]
```

Auch beim Betätigen des Originalhandsenders erhält der ESP eine Meldung von der CB19. Der Treiber fragt daraufhin die aktuelle Position ab. So zeigen die verschiedenen Bedienoberflächen auch Fahrten an, die an anderer Stelle ausgelöst wurden.

**Schließen betrifft das gesamte Tor.** Der Gehflügel lässt sich einzeln öffnen. Sind beide Flügel offen, schließt auch die Schaltfläche für den Gehflügel beide.

Dieses Wiki beschreibt **v1.1.0**. Im Projekt ist eine Anlage mit **Tasmota32 14.4.1** und der Platinenkennung `P190,PS17062E,V0.3` dokumentiert. Die ersten Messungen stammen vom Oktober 2022. [Version v1.1.0](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/releases/tag/v1.1.0) · [Projektbeschreibung](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/README.md)