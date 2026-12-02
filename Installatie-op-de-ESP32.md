**Nederlands** · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/ESP32-installation) · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Installation-auf-dem-ESP32)

De huidige opstelling bestaat uit de CB19 en één ESP32 met Tasmota32. Het pakket `CB19-Gate.tapp` bevat de Berry-driver, het dashboard en de Nederlandse, Engelse en Duitse taalbestanden. Home Assistant gebruikt het dashboardpakket voor de lokale HTTP-koppeling. Voor een zelfstandige seriële/MQTT-driver is er ook een losse `gate.be`. [Release v1.1.0](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/releases/tag/v1.1.0)

## Seriële aansluiting

De opschriften op de originele CHOW-module zijn `RST`, `V5`, `RX`, `TX` en `GND`. Let vooral op **vanuit welk apparaat** je RX en TX leest. Onderstaande tabel geeft de pinnen aan de kant van de ESP. De historische meet-ESP en de productie-ESP hebben verschillende rollen en gebruiken omgekeerde pininstellingen.

| Software op de ESP | Waarop aangesloten in het project | ESP ontvangt op | ESP zendt op |
| --- | --- | --- | --- |
| `tmt-reverse.ino` | Originele CHOW-module tijdens het onderzoek | GPIO16 | GPIO17 |
| `gate.be`, ook in het Tasmota-pakket | CB19-besturingsprint tijdens normaal gebruik | GPIO17 | GPIO16 |

De zender van het ene apparaat hoort bij de ontvanger van het andere. Controleer aan de hand van de documentatie van je eigen print en ESP welke pinnen en logicaniveaus geschikt zijn. Het opschrift `V5` bij de voeding zegt niets over het toegestane signaalniveau op een ESP-ingang. [Foto van de module](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/img/tmt1.jpg) · [Meetfirmware](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/tmt-reverse.ino) · [Seriële configuratie in de driver](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

## Dashboard installeren

1. Gebruik een ESP32 met een Tasmota32-build met Berry, bestandssysteem, webserver en MQTT-ondersteuning. De beschreven combinatie is getest met Tasmota32 14.4.1.
2. Download `CB19-Gate.tapp` uit de gewenste release. Laat het pakket intact. Open **Tools → Manage File system** in Tasmota en upload het bestand naar de hoofdmap van het ESP-bestandssysteem.
3. Herstart de ESP wanneer de poort stilstaat en je zicht hebt op de doorgang. Open **Hekoverzicht** op de Tasmota-startpagina, of open `/hek` op de ESP.
4. Controleer eerst de terugmelding. Komt de getoonde stand overeen met het hek? Verschijnt op de Tasmota-startpagina een antwoord bij **READ DEVINFO**? Een ingevulde controlleridentificatie laat zien dat de CB19 op een seriële vraag geantwoord heeft.
5. Voeg daarna de gewenste koppeling toe. Home Assistant heeft lokaal HTTP nodig. Voor Homebridge stel je bij **Configuration → Configure MQTT** ook de broker in.

[Download en release-informatie](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/releases/tag/v1.1.0) · [Home Assistant](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Home-Assistant) · [Homebridge en MQTT](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-en-MQTT)

## Bestaande installatie bijwerken of terugzetten

| Huidige installatie | Overstap naar het dashboardpakket |
| --- | --- |
| Er draait al één `CB19-Gate.tapp` | Bewaar het vorige pakket. Vervang het bestand onder dezelfde naam en herstart de ESP. Terugzetten gaat met het bewaarde pakket en een herstart. |
| Losse `gate.be` of `hek.be` en `hekweb.be` | Maak een back-up van de scripts en de bestaande `autoexec.be`. Haal de CB19-laadregels uit die laatste. Verplaats de bijbehorende losse drivers én hun `.bec`-bestanden uit de hoofdmap, of hernoem ze met `.bak`. |
| Eerder dashboard `Hekoverzicht.tapp` | Bewaar een kopie en verwijder het oude dashboardpakket vóór de overstap. Laat andere Tasmota-apps en hun opstartregels staan. |

Houd één actieve CB19-driver aan. Het pakket controleert bij de start op achtergebleven bestanden van de oude installatie en kan dan het laden overslaan. Om een losse installatie te herstellen verwijder je het nieuwe pakket, zet je de oude bestanden en laadregels terug en herstart je de ESP. Bij een overstap van v1.0.x naar v1.1.0 moeten ook bestaande MQTT-clients hun topics aanpassen. [Installatie- en migratienotities](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/README.md) · [MQTT-migratie](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-en-MQTT)

## Alleen de losse driver

Upload `gate.be` naar de hoofdmap en voeg `load("gate.be")` toe aan de bestaande `autoexec.be`. Gebruik die route als je de seriële driver en MQTT-functies wilt draaien zonder het verpakte dashboard. De losse driver toont de positie, controllerinformatie en instellingen op de Tasmota-startpagina. Voor het geanimeerde overzicht op `/hek` en de HTTP-integratie van Home Assistant installeer je het dashboardpakket. [Driver](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be) · [Dashboardbron](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/app/hekweb.be)