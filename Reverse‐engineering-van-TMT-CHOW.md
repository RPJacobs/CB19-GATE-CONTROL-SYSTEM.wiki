**Nederlands** · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/How-we-reverse-engineered-TMT-CHOW) · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Wie-wir-das-TMT-CHOW-Protokoll-entschl%C3%BCsselt-haben)

Het onderzoek begon met een praktische vraag. De CHOW-app kon de poort bedienen via een externe dienst. Welke informatie wisselden de CHOW-wifimodule en de CB19 in de kast zelf uit? Als die verbinding te begrijpen was, kon de bestaande poortbesturing ook lokaal worden gebruikt. Het oorspronkelijke projectverslag van 27 oktober 2022 beschrijft de proef, met foto's en voorbeelden. [Oorspronkelijk verslag](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/591d9cbed277dc1ff06a8f73e7811425e1e9c9b1/README.md)

## Twee ESP's maakten de dialoog zichtbaar

Op de geopende CHOW-module stonden vijf opschriften bij de aansluiting: `RST`, `V5`, `RX`, `TX` en `GND`. Voor de meting bleef de originele module met de app werken. Een eerste ESP, aan de modulekant, draaide de Arduino-sketch `tmt-reverse.ino`. Een tweede ESP, aan de kant van de CB19, draaide **esp-link**. Via wifi gaven ze de seriële bytes in beide richtingen door.

| Onderdeel van de proef | Rol |
| --- | --- |
| Originele CHOW-module | Ontving de bediening vanuit de TMT-app en sprak met de meetbrug alsof de CB19 aangesloten was. |
| ESP aan de CHOW-kant | Gaf UART-data van de module door via de netwerkverbinding. Stuurde de terugkerende bytes naar de module en schreef in beide richtingen mee op de debugconsole. |
| ESP met esp-link | Verbond de netwerkzijde van de meetbrug met de seriële poort van de echte CB19. |
| CB19-print | Verwerkte de gewone opdrachten en leverde antwoorden en spontane gebeurtenissen. |

Op de meet-ESP liep de verbinding met de CHOW-module op **9600 baud, 8N1**. De USB-debugconsole liep op **115200 baud**. De woorden `gate:` en `tmt:` in de console kwamen uit de sketch zelf. Ze behoren dus niet tot het protocol op de draad. [Meetsketch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/tmt-reverse.ino) · [esp-link](https://github.com/jeelabs/esp-link) · [Foto van de geopende module](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/img/tmt1.jpg) · [Tweede modulefoto](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/img/tmt2.jpg) · [ESP-opstelling](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/img/esp.jpg)

## Van appknop naar betekenis

Na het openen van de app verschenen leesbare tekstregels. Door de knoppen in de originele app te bedienen en tegelijk de console te bekijken, kon de auteur een handeling koppelen aan de woorden op de seriële verbinding. Drie voorbeelden uit het project laten zien waarom dat werkte.

| Waarneming | Wat eruit af te leiden was |
| --- | --- |
| Op een statusvraag `READ STATUS` volgde `ACK STATUS:FULL CLOSED,0`. | De print kon haar eigen eindstand én een numerieke reispositie teruggeven. Een client kon na het verbinden de stand opvragen. |
| Bij het bereiken van de gesloten stand verscheen `$V1PKF0,17,Closed;src=0001`. | De print meldde een gebeurtenis uit zichzelf. De client kon die melding gebruiken als aanleiding om de precieze stand opnieuw op te vragen. |
| Bediening van de knoppen voor loophek, beide vleugels en stoppen leverde verschillende opdrachten op. | Het protocol onderscheidde voetgangersopening, volledige opening, gezamenlijk sluiten en stoppen. Diezelfde vier handelingen komen terug in het huidige dashboard. |

Dit verklaart een ontwerpkeuze die nog steeds zichtbaar is. Na het versturen van een opdracht kent de ESP de **gewenste** toestand. Voor de **werkelijke** eindstand wacht hij op de CB19. [Serieel protocol en hekstatus](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Serieel-protocol-en-hekstatus)

## De regelprint nabootsen op de werkbank

Voor onderzoek naar het instellingenmenu maakte de auteur een tweede opstelling. De CHOW-module bleef het apparaat onder test. Een kleine PHP-server nam de rol van de CB19 over. `server.php` las de binnenkomende tekst en gaf die door aan `commands.php`. Dat bestand schreef de vraag met een tijdstempel weg en gaf voor drie bekende leesvragen een vast antwoord terug.

| Vraag vanuit CHOW | Antwoord in de simulator |
| --- | --- |
| `READ STATUS` | `ACK STATUS:PED CLOSED,0` |
| `READ DEVINFO` | `ACK READ DEVINFO:P190,PS17062E,V0.3` |
| `READ FUNCTION` | Eén antwoord met de negentien velden `1` t/m `9` en `A` t/m `J`. |

Zo kon de app een herkenbare controller tonen terwijl de onderzoeker zag wat het instellingenmenu verstuurde. Het verschil tussen twee vastgelegde berichten is klein maar veelzeggend. In één voorbeeld verandert `9:7` in `9:0`, terwijl de overige velden blijven staan. In een ander verandert `2:01` in `2:02`. De app stuurde daarbij telkens de **hele reeks**. De code van de huidige instellingen-editor bewaart daarom de volgorde en de voorloopnullen en leest de reeks na een wijziging terug. De vaste antwoorden van de simulator zeggen op zichzelf niets over de fysieke stand of motorbeweging. [PHP-server](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/server.php) · [Antwoorden en vastgelegde instellingsberichten](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/commands.php)

## Van meetbrug naar dagelijks gebruik

De eerste lokale uitvoering verving de CHOW-module door een ESP met Tasmota en een Berry-driver. MQTT koppelde die aan Homebridge. De twee ESP's en de PHP-server hoorden bij het onderzoek. Voor de huidige installatie volstaat één ESP32 aan de CB19. De huidige driver bouwt voort op dezelfde statusvragen en gebeurtenissen, met onder meer configuratiecontrole, een lokaal dashboard en terugmelding per controller. [Historische uitvoering](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/591d9cbed277dc1ff06a8f73e7811425e1e9c9b1/README.md) · [Huidige driver](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be) · [Installatie op de ESP32](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Installatie-op-de-ESP32)