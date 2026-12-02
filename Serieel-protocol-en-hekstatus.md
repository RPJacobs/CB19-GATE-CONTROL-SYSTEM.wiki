**Nederlands** · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Serial-protocol-and-gate-status) · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Serielles-Protokoll-und-Torstatus)

De CB19 wisselt leesbare tekstregels uit op **9600 baud, 8 databits, geen pariteit en 1 stopbit (8N1)**. De huidige Berry-driver sluit uitgaande regels af met CRLF. Bij ontvangst herkent hij CR, LF en CRLF en bewaart hij een onvolledige regel tot het volgende stukje binnenkomt. Dat is nodig omdat één uitlezing van de UART midden in een bericht kan eindigen. [Driver](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

## Drie regels uit de oorspronkelijke meting

```text
READ STATUS;src=P0004A83
ACK STATUS:FULL CLOSED,0
$V1PKF0,17,Closed;src=0001
```

De eerste twee regels horen bij een vraag en antwoord. De derde is een afzonderlijk voorbeeld van een spontane melding. In het antwoord scheidt de komma de toestand `FULL CLOSED` van de gerapporteerde positie `0`. In de gebeurtenis geeft `Closed` aan wat er zojuist gebeurde. `src` is hier letterlijk het veld dat in de opname staat. De voorbeelden onderbouwen geen algemene betekenis voor alle mogelijke bronwaarden of gebeurtenisnummers. [Oorspronkelijke opname en toelichting](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/591d9cbed277dc1ff06a8f73e7811425e1e9c9b1/README.md)

## Hoe de driver de stand bepaalt

| Status van de CB19 | Vertaling in de huidige driver |
| --- | --- |
| `FULL OPENING` / `FULL CLOSING` | De volledige poort beweegt. De driver volgt de gezamenlijke reispositie. |
| `PED OPENING` / `PED CLOSING` | Alleen de voetgangerscyclus is actief. De grote vleugel wordt als gesloten weergegeven. |
| `FULL CLOSED` / `PED CLOSED` | De driver bevestigt de gesloten eindstand voor beide bedieningen. |
| `FULL OPENED` | De driver bevestigt de open eindstand voor beide bedieningen. |
| `PED OPENED` | Het loophek staat open en de grote vleugel is dicht. |
| `SINGLE STOPPED` / `DUAL STOPPED` | De beweging staat stil. Bij `SINGLE STOPPED,25` behandelt deze driver de voetgangersstand als het open eindpunt. Een tussenstop geeft op zichzelf geen oorzaak. |

De print rapporteert **één percentage per beweging**. Bij een gezamenlijke beweging zijn er dus geen twee onafhankelijk gemeten vleugelhoeken. In de MQTT-weergave heeft het loophek als bevestigde eindpunten 0 en 25 en de volledige poort 0 en 100. Een voorbeeld: staat het loophek al open en begint daarna een volledige opening, dan kan de driver het loophek als open blijven tonen terwijl de volledige poort verder opent.

Bij `Opening`, `Closing`, `PedOpening` en vergelijkbare gebeurtenissen start de driver het opvragen van de actuele stand. Tijdens het volgen vraagt hij normaal ongeveer elke seconde om een status, met ruimte voor het opvragen van de instellingen. Direct na een lokaal bewegingscommando kan de print nog heel even de oude eindstand melden. De driver houdt daar rekening mee. Blijft een bevestigde eindstand uit, dan beëindigt hij de volgperiode na ongeveer 60 seconden. [Positieverwerking in gate.be](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be) · [Storingen onderzoeken](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Storingen-onderzoeken)

## Identiteit en instellingen uitlezen

`READ DEVINFO` geeft in het gedocumenteerde voorbeeld `P190,PS17062E,V0.3` terug. Dit is de identificatie van de **CB19-print**. Voor Home Assistant en MQTT gebruikt het project daarnaast een ID van de **ESP32**, zodat twee installaties met hetzelfde model print apart herkenbaar blijven.

`READ FUNCTION` levert alle negentien instellingen in één bericht. Een fragment als `2:01,3:01` bewaart de voorloopnullen uit de controller. `9:7` betekent bij F9 een sluitvertraging van 180 seconden. De editor controleert de teruggelezen gegevens voordat hij een wijziging als bevestigd toont. [Instellingen en inleren](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Instellingen-en-inleren) · [Vastgelegde voorbeeldantwoorden](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/commands.php)