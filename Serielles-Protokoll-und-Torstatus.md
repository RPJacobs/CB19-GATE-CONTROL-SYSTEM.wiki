[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Serieel-protocol-en-hekstatus) · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Serial-protocol-and-gate-status) · **Deutsch**

Die CB19 überträgt Textzeilen mit **9600 Baud, 8 Datenbits, ohne Parität und mit einem Stoppbit (8N1)**. Der Berry-Treiber beendet gesendete Zeilen mit CRLF. Beim Empfang erkennt er CR, LF und CRLF. Endet ein Lesevorgang mitten in einer Nachricht, bewahrt er das unvollständige Stück bis zum nächsten Empfang auf. [Treiber](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

## Einen Mitschnitt lesen

```text
READ STATUS;src=P0004A83
ACK STATUS:FULL CLOSED,0
$V1PKF0,17,Closed;src=0001
```

Die ersten zwei Zeilen sind Anfrage und Antwort. Die dritte ist ein separates Beispiel für eine spontane Meldung. In der Antwort trennt das Komma den Zustand `FULL CLOSED` vom Positionswert `0`. Das Ereignis `Closed` bezeichnet die gerade erreichte Stellung. Die beiden `src`-Werte entsprechen dem Mitschnitt. Er allein gibt keine allgemeine Bedeutung für sämtliche Quellwerte oder Ereignisnummern her. [Originaler Mitschnitt](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/591d9cbed277dc1ff06a8f73e7811425e1e9c9b1/README.md)

## Bewegungen einordnen

| Status der CB19 | Bedeutung im Treiber |
| --- | --- |
| `FULL OPENING` / `FULL CLOSING` | Das gesamte Tor fährt. Der Prozentwert beschreibt den gemeinsamen Fahrweg. |
| `PED OPENING` / `PED CLOSING` | Der Gehflügel fährt. Der große Flügel wird als geschlossen angezeigt. |
| `FULL CLOSED` / `PED CLOSED` | Geschlossene Endlage für beide Bedienelemente bestätigt. |
| `FULL OPENED` | Offene Endlage für beide Bedienelemente bestätigt. |
| `PED OPENED` | Der Gehflügel ist offen, der große Flügel geschlossen. |
| `SINGLE STOPPED` / `DUAL STOPPED` | Die Fahrt steht. `SINGLE STOPPED,25` gilt im Treiber als offene Endstellung des Gehflügels. Ein Zwischenhalt verrät allein keine Ursache. |

Die Platine liefert **einen Prozentwert je Fahrt**. In MQTT liegen die Endwerte des Gehflügels bei 0 und 25, die des gesamten Tors bei 0 und 100. Bei einer gemeinsamen Fahrt liegen keine zwei unabhängig gemessenen Flügelwinkel vor. Beginnt die vollständige Öffnung bei bereits offenem Gehflügel, kann der Treiber ihn weiterhin als offen anzeigen, während das restliche Tor fährt.

Ereignisse wie `Opening` oder `PedClosing` lösen Positionsabfragen aus. Während der Fahrt fragt der Treiber normalerweise ungefähr einmal pro Sekunde nach und lässt Zeit für Parameterabfragen. Direkt nach einem Fahrbefehl kann die Platine noch die vorherige Endlage melden. Der Treiber berücksichtigt das. Bleibt die Bestätigung der Endlage aus, endet die Überwachung nach etwa 60 Sekunden. [Statusverarbeitung](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be) · [Fehlersuche](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Fehlersuche)

## Platine und Parameter identifizieren

`READ DEVINFO` lieferte in der dokumentierten Anlage `P190,PS17062E,V0.3`. Diese Kennung gehört zur **Steuerplatine**. Home Assistant und MQTT nutzen eine eigene **ESP32-Gerätekennung**. Dadurch bleiben zwei Anlagen mit demselben Platinenmodell unterscheidbar.

`READ FUNCTION` liefert alle 19 Einstellungen in einer Nachricht. `2:01,3:01` zeigt die führenden Nullen im Originalformat. `9:7` steht bei F9 für 180 Sekunden. Der Editor liest die Werte nach einer Änderung zur Bestätigung zurück. [Einstellungen und Einlernen](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Einstellungen-und-Einlernen) · [Beispielantworten](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/commands.php)

[Inhalt](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Deutsch)