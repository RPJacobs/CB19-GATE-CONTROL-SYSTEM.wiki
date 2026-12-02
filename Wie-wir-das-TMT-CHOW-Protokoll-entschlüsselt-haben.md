[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Reverse%E2%80%90engineering-van-TMT-CHOW) · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/How-we-reverse-engineered-TMT-CHOW) · **Deutsch**

Die ursprüngliche CHOW-App bediente das Tor über einen externen Dienst. Im Oktober 2022 untersuchte der Autor deshalb die Verbindung im Steuerkasten: Welche Nachrichten tauschen das CHOW-WLAN-Modul und die CB19 aus? Wer diese Verbindung versteht, kann die vorhandene Motorsteuerung lokal ansprechen. [Originaler Versuchsbericht mit Fotos](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/591d9cbed277dc1ff06a8f73e7811425e1e9c9b1/README.md)

## Beide Richtungen mitlesen

An der Stiftleiste des geöffneten CHOW-Moduls waren fünf Anschlüsse beschriftet: `RST`, `V5`, `RX`, `TX` und `GND`. App und Modul blieben während des Versuchs in Betrieb. Auf der CHOW-Seite lief `tmt-reverse.ino` auf einem ESP, auf der Seite der CB19 **esp-link** auf einem zweiten. Die ESPs reichten die seriellen Daten über WLAN weiter. Der erste ESP gab beide Richtungen zusätzlich auf seiner Debugkonsole aus.

| Verbindung | Übertragene Daten |
| --- | --- |
| CHOW-Modul zum Mess-ESP | UART mit **9600 Baud, 8N1** |
| Mess-ESP zu esp-link | Bytes von und zur echten Steuerplatine |
| Mess-ESP zur Debugkonsole | Kopie des Datenverkehrs mit **115200 Baud** |

Die Kennzeichnungen `gate:` und `tmt:` fügte der Sketch der Konsolenausgabe hinzu. Sie kommen in den Nachrichten auf der Leitung nicht vor. [Messsketch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/tmt-reverse.ino) · [esp-link](https://github.com/jeelabs/esp-link) · [Modulfoto 1](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/img/tmt1.jpg) · [Modulfoto 2](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/img/tmt2.jpg) · [ESP-Aufbau](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/img/esp.jpg)

## Von der Taste zur Nachricht

Schon beim Öffnen der App erschienen lesbare Textzeilen. Durch einzelnes Betätigen der Bedienelemente ließen sich Gehflügelöffnung, vollständiges Öffnen, gemeinsames Schließen und Stopp jeweils einem Befehl zuordnen. Zwei Beobachtungen erklären die heutige Positionsanzeige.

| Beobachtung | Schlussfolgerung |
| --- | --- |
| Auf `READ STATUS` folgte `ACK STATUS:FULL CLOSED,0`. | Die Platine konnte auf Anfrage eine benannte Endlage und einen Zahlenwert für die Position liefern. |
| Bei Erreichen der geschlossenen Stellung erschien `$V1PKF0,17,Closed;src=0001`. | Die Platine meldete ein Ereignis von sich aus. Daraufhin konnte der Treiber die genaue Position erneut abfragen. |

Ein gesendeter Befehl legt also das Ziel fest. Die tatsächliche Stellung bestätigt die Platine mit ihrer Rückmeldung. [Serielles Protokoll und Torstatus](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Serielles-Protokoll-und-Torstatus)

## Die Steuerplatine auf dem Prüfstand nachbilden

Für die Untersuchung des Einstellmenüs blieb das CHOW-Modul angeschlossen. An die Stelle der CB19 trat ein kleiner PHP-Server. `server.php` übergab eingehende Zeilen an `commands.php`. Das Skript protokollierte die Anfrage mit Zeitstempel und gab für drei bekannte Abfragen feste Antworten zurück.

| Anfrage | Antwort des Simulators |
| --- | --- |
| `READ STATUS` | `ACK STATUS:PED CLOSED,0` |
| `READ DEVINFO` | `ACK READ DEVINFO:P190,PS17062E,V0.3` |
| `READ FUNCTION` | Eine Antwort mit allen 19 Feldern von `1` bis `9` und `A` bis `J`. |

In einer aufgezeichneten Einstellnachricht wechselte `9:7` auf `9:0`, in einer anderen `2:01` auf `2:02`. Die App sendete jedes Mal den vollständigen Parametersatz. Deshalb erhält der heutige Editor Reihenfolge und führende Nullen und liest die Werte nach dem Schreiben zurück. Die festen Antworten des Simulators belegen für sich allein keine Bewegung eines realen Tors. [PHP-Server](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/server.php) · [Aufgezeichnete Parameter und simulierte Antworten](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/commands.php)

## Vom Messaufbau zur fertigen Anlage

Die erste lokale Lösung ersetzte CHOW durch Tasmota und einen Berry-Treiber. MQTT stellte die Verbindung zu Homebridge her. Der zweite ESP und der PHP-Server gehörten zum Versuch. Im laufenden Betrieb genügt ein ESP32 an der CB19. Dashboard, Home Assistant und getrennte MQTT-Themen pro Anlage verwenden dieselben Rückmeldungen der Platine. [Aktueller Treiber](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be) · [Installation auf dem ESP32](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Installation-auf-dem-ESP32)

[Inhalt](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Deutsch)