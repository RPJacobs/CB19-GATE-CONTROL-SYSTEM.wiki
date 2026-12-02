**Nederlands** · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/English) · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Deutsch)

Met dit project bedien je een TMT CB19-draaipoort lokaal. Een ESP32 neemt op de seriële aansluiting de plaats in van de CHOW-wifimodule. De CB19 blijft de motoren aansturen, de ingangen bewaken en de hekstand bepalen. De ESP32 vertaalt de berichten van de print naar een webdashboard, Home Assistant en MQTT voor Homebridge.

## Wegwijs

| Wat wil je doen? | Pagina |
| --- | --- |
| Begrijpen hoe het protocol is achterhaald | [Reverse-engineering van TMT CHOW](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Reverse%E2%80%90engineering-van-TMT-CHOW) |
| Een seriële melding of een positiepercentage verklaren | [Serieel protocol en hekstatus](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Serieel-protocol-en-hekstatus) |
| De ESP32 installeren, upgraden of terugzetten | [Installatie op de ESP32](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Installatie-op-de-ESP32) |
| F1–FJ opzoeken, automatisch sluiten instellen of het hek inleren | [Instellingen en inleren](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Instellingen-en-inleren) |
| Het hek en de dashboardkaart toevoegen aan Home Assistant | [Home Assistant](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Home-Assistant) |
| De twee hekbedieningen en F9 in Apple Woning gebruiken | [Homebridge en MQTT](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-en-MQTT) |
| Uitzoeken waarom een hek als gestopt, offline of verouderd verschijnt | [Storingen onderzoeken](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Storingen-onderzoeken) |

## Hoe de onderdelen samenwerken

```mermaid
flowchart TD
    CB["CB19-besturingsprint"] <-->|Seriële verbinding| ESP["ESP32 met Tasmota en Berry"]
    ESP <--> WEB["Webdashboard op de ESP"]
    ESP <-->|Lokaal HTTP| HA["Home Assistant"]
    ESP <-->|MQTT| M["MQTT-broker"]
    M <--> HB["Homebridge met Easy MQTT"]
    HB <--> APPLE["Apple Woning"]
```

De browser, Home Assistant en Homebridge kijken naar dezelfde besturingsprint. Geef je met de originele handzender een opdracht, dan ontvangt de ESP ook de gebeurtenis van de CB19. De driver vraagt vervolgens de actuele stand op. Zo kunnen de bedieningen elkaar volgen.

**Eén belangrijk bedieningsdetail.** Openen kan voor het loophek of voor beide vleugels. Sluiten gebruikt in beide gevallen de gezamenlijke sluitopdracht. Staat ook de grote vleugel open, dan gaat die mee dicht.

Deze wiki beschrijft release **v1.1.0**. De projectdocumentatie vermeldt een installatie met **Tasmota32 14.4.1** en controlleridentificatie `P190,PS17062E,V0.3`. De oorspronkelijke metingen dateren uit oktober 2022. [Release v1.1.0](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/releases/tag/v1.1.0) · [Project en README](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/)