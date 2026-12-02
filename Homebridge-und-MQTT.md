[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-en-MQTT) · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-and-MQTT) · **Deutsch**

ESP und Homebridge verbinden sich mit demselben MQTT-Broker. **Homebridge Easy MQTT** stellt in Apple Home zwei Torbedienungen und einen Schalter bereit: beide Torflügel, Gehflügel und automatisches Schließen (F9). Parallel dazu kann Home Assistant die lokale HTTP-Verbindung nutzen. [Vollständiges Easy-MQTT-Konfigurationsbeispiel](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/README.md#2-configure-homebridge-easy-mqtt)

## Angaben für deine Anlage

| Angabe | Fundstelle |
| --- | --- |
| Broker | Auf dem ESP unter **Configuration → Configure MQTT** einrichten und denselben Broker in Homebridge verwenden. |
| Gerätekennung des ESP | Unter `/hek-data?identity=1` den Wert `id` ablesen. Beim einzelnen Treiber liefert `Status 5` in Tasmota den Wert `StatusNET.Mac`. Verwende zwölf kleine Hexadezimalzeichen ohne Doppelpunkte. |
| Verfügbarkeit | Bei Standardkonfiguration lautet das Tasmota-Topic `tele/<Tasmota-Topic>/LWT`. Die Online-Nachricht lautet `Online`. Bei geändertem `FullTopic` verwende das daraus resultierende Verfügbarkeitstopic. |

Ab **v1.1.0** beginnen alle CB19-Topics mit `cb19/<device-id>`. Hänge das jeweilige Suffix einschließlich des führenden Schrägstrichs an. LWT folgt dem eigenen Tasmota-Schema. Bei Topics und Nutzdaten ist die Groß- und Kleinschreibung relevant.

| Zweck | Beide Flügel | Gehflügel |
| --- | --- | --- |
| Sollstellung senden | `/hek/set/percentage` | `/hek/set/ped_percentage` |
| Position lesen | `/hek/percentage` | `/hek/ped_percentage` |
| Istzustand lesen | `/gate/getCurrentDoorState` | `/gate/getCurrentPedState` |
| Sollzustand lesen | `/gate/getTargetDoorState` | `/gate/getTargetPedState` |
| Bewegungsrichtung lesen | `/gate/getState` | `/gate/getPState` |

Zum vollständigen Öffnen werden `100` oder `99` akzeptiert, für den Gehflügel `25`. Auf beiden Topics **schließt `0` das gesamte Tor**. Mögliche Istzustände sind `open`, `closed`, `opening`, `closing` und `stopped`. Die Bewegungsrichtung lautet `INCREASING`, `DECREASING` oder `STOPPED`. Die numerischen Befehlstopics akzeptieren nur die aufgeführten Zielwerte. Mit 50 lässt sich beispielsweise kein Halt auf halber Strecke anfordern. [Verarbeitung im Treiber](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

## Geräte in Apple Home einrichten

1. Installiere **Homebridge Easy MQTT** unter **Plugins**. Das Projektbeispiel verwendet das Konfigurationsformat der Plugin-Version 2.2.1.
2. Ergänze die drei Geräte aus dem Beispiel in deiner Easy-MQTT-Konfiguration. Ersetze Broker, Gerätekennung und LWT-Pfad. Behalte auf den ausgehenden Topics die Ausdrücke bei, die `open` und `closed` in Zahlen übersetzen.
3. Lass **retain** bei Fahrbefehlen **ausgeschaltet**. Ein Broker kann einen gespeicherten Befehl beim Wiederverbinden des ESP erneut zustellen. Starte die zuständige Homebridge-Instanz oder Child Bridge neu. Bei bereits gekoppelter Bridge erscheinen die Geräte in Apple Home.
4. Vergleiche bei stillstehendem Tor die Istzustände mit dem ESP-Dashboard. Die Sollstellung zeigt die Anforderung des Benutzers, der Istzustand die Rückmeldung der Platine.

Der F9-Schalter liest `/hek/autoclose/state` und schreibt `ON` oder `OFF` nach `/hek/autoclose/cmd`. Einschalten setzt immer 180 Sekunden. Jeder ausgelesene Wert über null erscheint als `ON`. Eine Nachricht an `/hek/autoclose/start` fordert Position und Parameter neu an, ohne das Tor zu bewegen. [F9-Werte](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Einstellungen-und-Einlernen) · [Konfiguration und Lesetests](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/README.md)

## Umstieg und zweite Anlage

Ersetze alte gemeinsame Topics bei allen sendenden und empfangenden Clients. Dazu gehören Automatisierungen und die F9-Abfrage beim Verbinden. Behalte bei bestehenden Easy-MQTT-Geräten Typ, Name und `info.id` bei. So bleiben die Zuordnungen in Räumen, Szenen und Automatisierungen erhalten.

Ein zweiter ESP benötigt seine eigene Gerätekennung, sein eigenes Tasmota Topic und eine eigene MQTT Client ID. Vergib für die drei zusätzlichen Geräte eindeutige Namen und `info.id`-Werte. Beide Anlagen können denselben Broker verwenden. [Migrationstabelle](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/README.md)

[Inhalt](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Deutsch)