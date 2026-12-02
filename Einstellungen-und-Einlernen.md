[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Instellingen-en-inleren) · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Settings-and-learning) · **Deutsch**

Die CB19 speichert 19 Einstellungen. Auf der Tasmota-Startseite stehen die übersetzte Bedeutung und der Rohwert nebeneinander. Drei Minuten automatische Schließverzögerung erscheinen als `[7]` und entsprechen `9:7` in der seriellen Antwort. Zum Anzeigen oder Ändern eines einzelnen Parameters öffne den CB19-Einstellungseditor unter `/cb19`.

## Parameterübersicht

| Parameter | Bedeutung |
| --- | --- |
| F1 | Art der Motorrückmeldung: Überstromerkennung, Endschalter oder Hall-Sensor. |
| F2 | Stromgrenze beim Öffnen. |
| F3 | Stromgrenze beim Schließen. Bei Hall-Rückmeldung über F1 bezeichnet F3 den zusätzlichen Schließstrom. |
| F4 / F5 / F6 | Geschwindigkeit beim Öffnen, Schließen und Abbremsen. |
| F7 / F8 | Verzögerung zwischen den Flügeln beim Öffnen und Schließen. |
| F9 | Verzögerung bis zum automatischen Schließen. |
| FA | Funktion des Sicherheitseingangs. |
| FB | Gehflügelbetrieb. |
| FC | Verhalten der Warnleuchte. |
| FD / FE | Lichtschranke 1 und 2. |
| FF | Summer. |
| FG | Ansteuerung des Elektroschlosses. |
| FH | Ausrichtung der Platinenanzeige. |
| FI | Anzahl der Torflügel. |
| FJ | Rücklauf bei Überstrom während des Schließens. |

Das PAPILLON250-Handbuch beschreibt die hier identifizierte Platine **PS17062E**. Die Einstellungen stehen auf den gedruckten Seiten 12–13. Das CB19U-Handbuch erläutert Parameter und Betriebslogik in den Abschnitten 7.2–7.3. Richte dich bei der Auswahl nach der Anleitung für deine Motoren und Eingänge. [PAPILLON250-Handbuch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/PAPILLON250.pdf) · [CB19U-Handbuch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/CB19U-34100-125-10-C_CB19_manual_std_Wi-Fi_au.pdf)

## Was beim Speichern passiert

Angenommen, F9 steht auf drei Minuten und du wählst 60 Sekunden. Der Editor prüft den Stillstand und liest alle 19 Felder erneut. Wurde F9 zwischenzeitlich an anderer Stelle geändert, verfällt die Anfrage. Andernfalls ersetzt der Editor im frisch gelesenen Satz `9:7` durch `9:5`. Reihenfolge, Schreibweise und führende Nullen der anderen 18 Felder bleiben erhalten. Anschließend liest er die Werte zurück und vergleicht auch die übrigen Felder, bevor er das Ergebnis meldet. [Einstellungseditor](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

| Rohwert F9 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Verzögerung | Aus | 3 s | 10 s | 20 s | 40 s | 60 s | 120 s | 180 s | 300 s |

Im Webeditor und in Home Assistant stehen alle neun Werte zur Wahl. Einschalten über Homebridge setzt **180 Sekunden**, Ausschalten setzt null. Jeder ausgelesene Wert über null erscheint in Homebridge als eingeschaltet, auch eine anderswo gewählte Verzögerung von 60 Sekunden. [Homebridge und MQTT](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-und-MQTT)

## Handsender oder Torlauf einlernen

| Ziel | Vorgehen | Rückmeldung |
| --- | --- | --- |
| Handsender anlernen | Lernformular für den Handsender öffnen, Lernmodus starten und die gewünschte Taste am Sender drücken. | Der ESP verfolgt `LearnStart` und `LearnComplete` bis zu einer Minute. |
| Torlauf einlernen | Am Tor bleiben, den gesamten Fahrbereich freihalten, das Formular für den Torlauf öffnen, bestätigen und den Lernzyklus starten. Die Flügel können sich bewegen. | Zuerst fragt der ESP die aktuelle Stellung ab. Fortschritt und Abschluss werden bis zu fünf Minuten verfolgt. |
| Nur den Fortschritt sehen | Unter `/inleren` den Lernstatus abfragen. | Angezeigt werden die letzte Statusantwort und das zuletzt empfangene Lernereignis. |

Während des Lernens fragt der ESP den Status ungefähr alle drei Sekunden ab. `SYSTEM LEARN COMPLETE` bezieht sich auf den **Torlauf**. Für einen gerade angelernten Handsender zählt `LearnComplete` nach dem Start des Handsender-Lernvorgangs. Verstreicht die Zeit ohne Abschlussmeldung, prüfe das Tor vor Ort und frage den Status erneut ab. Die Bedienung an der Platine steht auf den gedruckten Seiten 8–10 des PAPILLON250-Handbuchs. [Handbuch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/PAPILLON250.pdf) · [Einlernlogik](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

[Inhalt](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Deutsch)