[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Installatie-op-de-ESP32) · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/ESP32-installation) · **Deutsch**

Die Anlage benötigt die CB19-Motorsteuerung und einen ESP32 mit Tasmota32. `CB19-Gate.tapp` enthält den Berry-Treiber, das Dashboard und die deutschen, englischen und niederländischen Sprachdateien. Für die lokale HTTP-Anbindung an Home Assistant wird dieses Paket benötigt. Für seriellen Betrieb mit MQTT gibt es auch die einzelne Datei `gate.be`. [Version v1.1.0](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/releases/tag/v1.1.0)

## Serieller Anschluss

Am originalen CHOW-Modul sind `RST`, `V5`, `RX`, `TX` und `GND` beschriftet. Die Pinangaben in der Tabelle gelten **aus Sicht des ESP**. Messaufbau und Dauerbetrieb verwenden unterschiedliche Belegungen.

| Software | Angeschlossen an | ESP empfängt auf | ESP sendet auf |
| --- | --- | --- | --- |
| `tmt-reverse.ino` | Originales CHOW-Modul während der Messung | GPIO16 | GPIO17 |
| `gate.be`, auch im Tasmota-Paket | CB19-Platine im Betrieb | GPIO17 | GPIO16 |

Der Sender der einen Seite gehört an den Empfänger der Gegenseite. Prüfe Schnittstelle und zulässige Logikpegel für deine Platine und deinen ESP. Aus der Versorgungsbeschriftung `V5` lässt sich kein zulässiger Signalpegel für den ESP-Eingang ableiten. [Modulfoto](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/img/tmt1.jpg) · [Messfirmware](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/tmt-reverse.ino) · [Serielle Konfiguration im Treiber](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

## Dashboard installieren

1. Verwende einen Tasmota32-Build für den ESP32 mit Berry, Dateisystem, Webserver und MQTT-Unterstützung. Im Projekt wurde Tasmota32 14.4.1 eingesetzt.
2. Lade `CB19-Gate.tapp` aus der gewünschten Version herunter und belasse das Paket als eine Datei. Lade es in Tasmota unter **Tools → Manage File system** ins Stammverzeichnis.
3. Starte den ESP neu, während das Tor stillsteht und du die Durchfahrt im Blick hast. Öffne auf der Tasmota-Startseite die Torübersicht oder rufe `/hek` auf.
4. Vergleiche die Anzeige mit der tatsächlichen Stellung. Ein Wert bei **READ DEVINFO** auf der Tasmota-Startseite bestätigt eine serielle Antwort der CB19.
5. Home Assistant nutzt lokales HTTP. Für Homebridge trägst du zusätzlich unter **Configuration → Configure MQTT** den Broker ein.

[Veröffentlichte Version](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/releases/tag/v1.1.0) · [Home Assistant](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Home-Assistant-auf-Deutsch) · [Homebridge und MQTT](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-und-MQTT)

## Aktualisieren oder zurücksetzen

| Bisherige Installation | Umstieg |
| --- | --- |
| Ein einzelnes `CB19-Gate.tapp` | Altes Paket sichern, Datei unter gleichem Namen ersetzen und den ESP neu starten. Für die Rückkehr zur vorherigen Version die gesicherte Datei zurückspielen und neu starten. |
| Lose Dateien `gate.be` oder `hek.be` mit `hekweb.be` | Skripte und `autoexec.be` sichern. Die CB19-Ladezeilen entfernen. Alte CB19-Treiber und ihre `.bec`-Dateien aus dem Stammverzeichnis verschieben oder mit `.bak` umbenennen. |
| `Hekoverzicht.tapp` | Kopie sichern und das alte Dashboardpaket vor der Umstellung entfernen. Ladezeilen anderer Anwendungen beibehalten. |

Es sollte genau ein CB19-Treiber aktiv sein. Erkennt das Paket alte Dateien, kann es den Start überspringen. Um eine Einzeldatei-Installation wiederherzustellen, entferne das neue Paket, spiele die gesicherten Dateien und Ladezeilen zurück und starte neu. Beim Wechsel von v1.0.x auf v1.1.0 müssen auch die MQTT-Clients auf gerätespezifische Topics umgestellt werden. [Migrationshinweise](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/README.md) · [MQTT-Umstellung](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-und-MQTT)

## Einzelnen Treiber installieren

Lade `gate.be` ins Stammverzeichnis und ergänze in der vorhandenen `autoexec.be` die Zeile `load("gate.be")`. Der einzelne Treiber zeigt Position, Platinenkennung und Einstellungen auf der Tasmota-Startseite. Die animierte Torübersicht unter `/hek` und die HTTP-Anbindung an Home Assistant verwenden das Dashboardpaket. [Treiber](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be) · [Dashboard-Quelltext](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/app/hekweb.be)

[Inhalt](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Deutsch)