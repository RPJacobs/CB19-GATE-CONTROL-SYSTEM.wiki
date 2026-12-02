**Nederlands** · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-and-MQTT) · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-und-MQTT)

De ESP en Homebridge verbinden met dezelfde MQTT-broker. **Homebridge Easy MQTT** maakt twee garagedeuraccessoires en een schakelaar zichtbaar in Apple Woning. De twee deuren vertegenwoordigen de volledige poort en het loophek. De schakelaar bedient automatisch sluiten (F9). Home Assistant kan daarnaast onafhankelijk via HTTP blijven werken. [Volledig Easy MQTT-configuratievoorbeeld](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/README.md#2-configure-homebridge-easy-mqtt)

## Waarden voor je eigen installatie

| Gegeven | Waar vind je het? |
| --- | --- |
| MQTT-broker | Stel de broker in op de ESP via **Configuration → Configure MQTT** en gebruik dezelfde broker in Homebridge. |
| ID van de ESP | Open `/hek-data?identity=1` en lees `id`. Bij de losse driver geeft `Status 5` in de Tasmota-console het wifi-MAC-adres onder `StatusNET.Mac`. Gebruik twaalf kleine hexadecimale tekens zonder dubbele punten. |
| Beschikbaarheid | Met de standaard Tasmota-indeling is dit `tele/<Tasmota-Topic>/LWT`. Het onlinebericht is `Online`. Bij een eigen `FullTopic` gebruik je het daaruit volgende beschikbaarheidstopic. |

Vanaf **v1.1.0** begint elk CB19-topic met `cb19/<device-id>`. De tabel hieronder toont de achtervoegsels inclusief de schuine streep. Het LWT-topic heeft een eigen Tasmota-pad. Let bij alle topics op hoofdletters.

| Functie | Beide vleugels | Loophek |
| --- | --- | --- |
| Doelstand naar ESP | `/hek/set/percentage` | `/hek/set/ped_percentage` |
| Positie uit ESP | `/hek/percentage` | `/hek/ped_percentage` |
| Werkelijke toestand | `/gate/getCurrentDoorState` | `/gate/getCurrentPedState` |
| Doeltoestand | `/gate/getTargetDoorState` | `/gate/getTargetPedState` |
| Bewegingsrichting | `/gate/getState` | `/gate/getPState` |

De volledige poort gebruikt `100` (ook `99` wordt geaccepteerd) voor openen. Het loophek gebruikt `25`. Beide gebruiken `0` voor de **gezamenlijke sluitopdracht**. De gerapporteerde toestanden zijn `open`, `closed`, `opening`, `closing` en `stopped`. De aparte bewegingsrichting is `INCREASING`, `DECREASING` of `STOPPED`. Het positiecommando ondersteunt deze vaste doelen. Een getal als 50 is geen opdracht om halverwege te stoppen. [MQTT-verwerking in de driver](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

## Accessoires in Apple Woning

1. Installeer **Homebridge Easy MQTT** via **Plugins**. Het configuratievoorbeeld van het project is geschreven voor versie 2.2.1 van die plug-in.
2. Neem de drie accessoires uit het README-voorbeeld over in de bestaande Easy MQTT-configuratie. Vervang broker, apparaat-ID en LWT-pad. Laat de omzetting van `open` en `closed` naar de numerieke doelstanden op de twee uitgaande onderwerpen staan.
3. Laat **retain uit** voor bewegingsopdrachten. Een broker kan een bewaard commando bij opnieuw verbinden opnieuw bezorgen. Herstart de betreffende Homebridge-instantie of child bridge. De accessoires verschijnen in Apple Woning als deze bridge al gekoppeld is.
4. Controleer eerst de terugmelding met stilstaand hek. Een door HomeKit gevraagde doelstand zegt wat de gebruiker wil. De actuele toestand geeft weer wat de ESP van de CB19 heeft gehoord.

De F9-schakelaar leest `/hek/autoclose/state` en schrijft `ON` of `OFF` naar `/hek/autoclose/cmd`. Inschakelen kiest 180 s. Elke uitgelezen vertraging groter dan nul verschijnt als `ON`. Een bericht op `/hek/autoclose/start` vraagt een verse stand en instellingen op. Dat laatste is geschikt om de koppeling te testen zonder het hek te bewegen. [F9-codes](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Instellingen-en-inleren) · [Voorbeeldconfiguratie en controles](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/README.md)

## Migreren of een tweede hek toevoegen

Vervang oude gedeelde topics op alle lezende én schrijvende clients door de apparaatgebonden variant. Vergeet de F9-verversing bij het verbinden en bestaande automatiseringen niet. Behoud bij een bestaande Easy MQTT-installatie het type, de naam en `info.id` van elk accessoire. Zo blijven de bestaande tegels bruikbaar voor kamers, scènes en automatiseringen.

Gebruik voor een tweede ESP zijn eigen apparaat-ID, Tasmota Topic en MQTT Client ID. Geef de drie nieuwe accessoires eigen namen en `info.id`-waarden. Dezelfde broker kan beide installaties bedienen. [Migratietabel en voorbeeld](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/README.md)