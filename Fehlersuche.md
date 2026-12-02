[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Storingen-onderzoeken) · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Troubleshooting) · **Deutsch**

Beginne bei der Ebene, die du beobachten kannst: CB19-Platine, ESP oder Bedienoberfläche. Die meisten Prüfungen der Rückmeldung sind bei stillstehendem Tor möglich. Notiere bei einem unerwarteten Stopp Zeitpunkt, sichtbare Torstellung und verwendete Bedienung. Lies das Stoppprotokoll vor einem Neustart aus, weil der ESP es im Arbeitsspeicher hält.

## Symptome und Prüfungen

| Beobachtung | Erste Prüfung | Aussage |
| --- | --- | --- |
| ESP erreichbar, aber `READ DEVINFO` bleibt leer und die Position unbekannt | Auf der Tasmota-Startseite prüfen, ob der CB19-Treiber geladen ist. Pinbelegung mit dem Treiber für den Dauerbetrieb vergleichen. | Der Webserver kann ohne serielle Antwort der Platine funktionieren. Im Ruhezustand versucht der Treiber eine fehlende Platinenkennung nach rund 30 Sekunden erneut abzufragen. |
| Tasmota funktioniert, aber `/hek` liefert 404 | Prüfen, ob `CB19-Gate.tapp` im Stammverzeichnis liegt, der ESP neu gestartet wurde und alte CB19-Dateien den Paketstart verhindern. | Der einzelne Treiber kann Werte auf der Tasmota-Startseite anzeigen, ohne das Dashboard bereitzustellen. |
| Dashboard erreichbar, aber Home Assistant erkennt kein Gerät | `/hek-data?identity=1` prüfen. Wenn Multicast das Netzsegment nicht erreicht, Gerät manuell über Hostname oder IP-Adresse hinzufügen. | Produkt-, API- und Gerätekennung belegen eine Antwort der Identitätsabfrage. Für den normalen Status gelten die eingerichteten Tasmota-Webzugangsdaten. |
| Apple Home zeigt *Keine Antwort* | Brokerverbindung prüfen. Empfängt Homebridge `Online` auf dem richtigen LWT-Topic? | LWT meldet die Erreichbarkeit des ESP. Die Torstellung wird separat gemeldet. |
| LWT ist `Online`, aber die Anzeige ist veraltet | Gerätekennung in allen CB19-Topics vergleichen. Über `/hek/autoclose/start` eine Aktualisierung anfordern und mit dem Dashboard vergleichen. | So lassen sich Positions- und Parameterrückmeldung ohne Torfahrt prüfen. |
| Nur der F9-Schalter scheint falsch | F9-Rohwert im Dashboard mit der Parametertabelle vergleichen. | Sowohl 3 s als auch 300 s erscheinen in Homebridge als **ein**. Die genaue Verzögerung steht im Webeditor und in Home Assistant. |

[Installation auf dem ESP32](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Installation-auf-dem-ESP32) · [Home Assistant](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Home-Assistant-auf-Deutsch) · [Homebridge und MQTT](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-und-MQTT)

## Einen unerwarteten Stopp nachvollziehen

Öffne `/hek-data?stoplog=1` auf dem ESP. Das Protokoll enthält die letzten **24** relevanten Zeilen. Der Zeitstempel gibt Millisekunden **seit dem Start des ESP** an. Wiederholte Statusabfragen während derselben Bewegung werden zusammengefasst. Dadurch bleiben Zustandswechsel rund um den Stopp länger sichtbar.

| Eintrag | Bedeutung |
| --- | --- |
| `TX STOP` | Der lokale Treiber hat einen Stoppbefehl gesendet. Die Zeile allein nennt weder Person noch App. |
| `SINGLE STOPPED` / `DUAL STOPPED` | Die Platine meldet Stillstand bei einer Fahrt des Gehflügels oder des gesamten Tors. Prozentwert und vorherige Bewegung mitlesen. |
| Stopp ohne `TX STOP` im sichtbaren Ausschnitt | Der Zustand ist bekannt. Der Ausschnitt reicht für eine Ursachenzuordnung nicht aus. Ältere Zeilen können bereits verdrängt worden sein. |

Eine Stillstandsmeldung allein unterscheidet weder Lichtschranke noch Hindernis noch Bedienereingriff. Vergleiche die Ereignisfolge mit den Beobachtungen vor Ort. Verwende dafür einen bereits aufgetretenen Stopp. [Stoppprotokoll und Statusverarbeitung](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be) · [Serielles Protokoll und Torstatus](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Serielles-Protokoll-und-Torstatus)

## Die beiden Kennungen unterscheiden

`P190,PS17062E,V0.3` ist eine Beispielantwort der **Motorsteuerung** auf `READ DEVINFO`. Die zwölf Hexadezimalzeichen in der HTTP-Identität und im MQTT-Präfix bezeichnen die **WLAN-Schnittstelle des ESP**. Erkennt Home Assistant den ESP bei leerer Platinenkennung, lassen sich zwei Prüfungen getrennt durchführen: Erreichbarkeit des Netzwerkadapters und Antwort der Steuerplatine. [HTTP-Identität](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/custom_components/cb19_gate/api.py) · [CB19-Treiber](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

[Inhalt](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Deutsch)