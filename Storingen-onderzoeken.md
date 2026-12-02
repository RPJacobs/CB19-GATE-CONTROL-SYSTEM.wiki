**Nederlands** · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Troubleshooting) · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Fehlersuche)

Begin bij de laag die je kunt waarnemen: de besturingsprint, de ESP of de app. Je kunt de meeste oorzaken van ontbrekende terugmelding onderzoeken met een stilstaand hek. Noteer bij een onverwachte stop de zichtbare hekstand, welke bediening werd gebruikt en het tijdstip. Lees het stoplog vóór een herstart, want de ESP bewaart het in werkgeheugen.

| Wat zie je? | Eerste controle | Wat kun je daaruit afleiden? |
| --- | --- | --- |
| De ESP is bereikbaar, maar `READ DEVINFO` blijft leeg en de stand is onbekend. | Kijk op de Tasmota-startpagina. Controleer of de CB19-driver geladen is en of de ESP-pinnen passen bij de productie-driver. Een geldige identiteitsreactie komt van de CB19-print. | De webpagina kan werken terwijl de seriële terugmelding ontbreekt. Bij rust probeert de driver een ontbrekende controlleridentificatie na circa 30 s opnieuw. |
| Tasmota werkt, maar `/hek` geeft 404. | Controleer of `CB19-Gate.tapp` in de hoofdmap staat, of de ESP is herstart en of oude CB19-bestanden het starten van het pakket verhinderen. | De losse driver kan waarden op de Tasmota-startpagina tonen zonder het verpakte dashboard te leveren. |
| Het dashboard werkt, maar HA vindt geen apparaat. | Controleer `/hek-data?identity=1` op de ESP. Voeg de integratie handmatig toe met hostnaam of IP-adres wanneer multicast het andere netwerksegment niet bereikt. | Een product-, API- en apparaat-ID tonen dat het identiteitsadres reageert. De gewone statuspagina gebruikt ook de ingestelde Tasmota-webtoegang. |
| Apple Woning toont *Geen reactie*. | Controleer de brokerverbinding en of Homebridge op het exacte LWT-topic de waarde `Online` ontvangt. | LWT gaat over de bereikbaarheid van de ESP. Het zegt niets over de laatste stand van de CB19. |
| LWT is `Online`, maar de tegels blijven op een oude stand staan. | Vergelijk het apparaat-ID in alle CB19-topics en vraag een verversing via `/hek/autoclose/start`. Vergelijk de ontvangen standen met het ESP-dashboard. | Dit test positie- en instellingenfeedback zonder de poort te bewegen. |
| Alleen de F9-schakelaar lijkt onjuist. | Lees de ruwe F9-code in het dashboard en vergelijk die met de tabel. | Zowel 3 s als 300 s geeft in Homebridge **aan**. De exacte tijd staat in de webeditor en Home Assistant. |

[Installatie op de ESP32](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Installatie-op-de-ESP32) · [Home Assistant](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Home-Assistant) · [Homebridge en MQTT](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-en-MQTT)

## Een onverwachte stop reconstrueren

Open op de ESP `/hek-data?stoplog=1`. Het log bevat de laatste **24** relevante regels. De tijdstempel is in milliseconden **sinds het opstarten van de ESP**. Herhaalde statusvragen met dezelfde beweging leveren geen reeks vrijwel identieke regels op. Daardoor blijven overgangen rond de stop langer zichtbaar.

| Wat staat in het log? | Hoe lees je dat? |
| --- | --- |
| `TX STOP` | De lokale driver heeft een stopopdracht verstuurd. De regel op zichzelf identificeert de bedienende persoon of app niet. |
| `SINGLE STOPPED` / `DUAL STOPPED` | De CB19 rapporteert stilstand in een enkelvoudige of gezamenlijke cyclus. Lees ook het percentage en de voorafgaande beweging. |
| Een stopmelding zonder `TX STOP` in het zichtbare fragment | De toestand is bekend, maar dit fragment levert geen sluitend bewijs voor de aanleiding. Eerdere regels kunnen uit het beperkte log zijn verdwenen. |

Een stilstandmelding alleen onderscheidt een fotocel, obstakel of bediening door de gebruiker niet. Noteer wat er ter plaatse gebeurde en vergelijk dat met de voorafgaande gebeurtenissen. Gebruik een al opgetreden stop voor deze analyse. [Stoplog en statusverwerking](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be) · [Serieel protocol en hekstatus](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Serieel-protocol-en-hekstatus)

## Twee identiteiten uit elkaar houden

`P190,PS17062E,V0.3` is de voorbeeldreactie van de motorbesturing op `READ DEVINFO`. De twaalf hexadecimale tekens in de HTTP-identiteit en het MQTT-prefix horen bij de wifi-interface van de ESP. Als Home Assistant het apparaat herkent maar het eerste veld leeg blijft, heb je daarmee twee afzonderlijke controles: bereikbaarheid van de netwerkadapter en communicatie met de besturingsprint. [HTTP-identiteit](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/custom_components/cb19_gate/api.py) · [CB19-driver](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)