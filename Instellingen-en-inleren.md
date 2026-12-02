**Nederlands** · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Settings-and-learning) · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Einstellungen-und-Einlernen)

De CB19 bewaart negentien instellingen. Op de Tasmota-startpagina staan de vertaalde waarde en de ruwe code naast elkaar. Zo kun je bijvoorbeeld **Aan, 180 s (3 min) [7]** bij F9 vergelijken met veld `9:7` in een seriële uitlezing. Open **CB19-instellingen wijzigen** (`/cb19`) om één instelling te bekijken of te wijzigen.

## Betekenis van F1 tot en met FJ

| Code | Betekenis in deze driver |
| --- | --- |
| F1 | Wijze van motorfeedback: overstroomdetectie, eindschakelaar of Hall-sensor. |
| F2 | Stroomgrens tijdens openen. |
| F3 | Stroomgrens tijdens sluiten. In de Hall-sensorstand van F1 toont de driver de extra sluitstroom. |
| F4 / F5 / F6 | Snelheid tijdens openen, tijdens sluiten en tijdens afremmen. |
| F7 / F8 | Vertraging tussen de vleugels bij openen en bij sluiten. |
| F9 | Tijd voordat de poort automatisch sluit. |
| FA | Functie van de veiligheidsingang. |
| FB | Voetgangersstand. |
| FC | Gedrag van het waarschuwingslicht. |
| FD / FE | Instellingen voor fotocel 1 en fotocel 2. |
| FF | Alarmzoemer. |
| FG | Aansturing van het elektrisch slot. |
| FH | Oriëntatie van het display op de print. |
| FI | Aantal vleugels. |
| FJ | Terugloop bij overstroom tijdens sluiten. |

De fabrieksdocumentatie voor de in het project geïdentificeerde **PS17062E** staat in de PAPILLON250-handleiding. De gedrukte pagina's 12–13 behandelen de instellingen. De CB19U-handleiding behandelt de parameters en werking in `7.2–7.3. Stem de keuze voor je eigen motoren en ingangen af op de bijbehorende handleiding. [PAPILLON250-handleiding](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/PAPILLON250.pdf) · [CB19U-handleiding](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/CB19U-34100-125-10-C_CB19_manual_std_Wi-Fi_au.pdf)

## Wat er gebeurt bij opslaan

Stel dat F9 op 3 minuten staat en je in het webformulier 60 seconden kiest. De editor vraagt de stand op, wacht op stilstand en leest alle negentien instellingen opnieuw. Is F9 intussen elders gewijzigd, dan vervalt de aanvraag. Anders vervangt hij `9:7` door `9:5` in de vers gelezen reeks. De andere achttien velden houden hun volgorde en schrijfwijze, inclusief eventuele voorloopnullen. Na het schrijven leest de ESP opnieuw uit en vergelijkt hij ook de andere parameters. Een melding dat de waarde door de CB19 is bevestigd, is dus gebaseerd op een teruglezing. [Implementatie van de instellingen-editor](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

| Ruwe F9-code | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Vertraging | Uit | 3 s | 10 s | 20 s | 40 s | 60 s | 120 s | 180 s | 300 s |

In de webeditor en Home Assistant kun je alle negen keuzes maken. De MQTT-schakelaar voor Homebridge schrijft bij **aan** altijd code 7 (180 s) en bij **uit** code 0. De schakelaar toont **aan** voor elke uitgelezen vertraging boven nul. Bij een ingestelde vertraging van 60 s is die weergave dus correct. [Homebridge en MQTT](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-en-MQTT)

## Een handzender koppelen of de slag van het hek inleren

| Doel | Wat je doet | Welke terugmelding telt |
| --- | --- | --- |
| Handzender koppelen | Kies **AB inleren**, start de inleermodus en druk op de bedoelde knop van de handzender. | De ESP volgt de gebeurtenissen `LearnStart` en `LearnComplete` tot één minuut. |
| Slag van de vleugels inleren | Ga bij het hek staan, maak de volledige bewegingsruimte vrij en open **Hek inleren**. Bevestig dit op het formulier en start de cyclus. De vleugels kunnen nu bewegen. | De ESP controleert eerst de actuele stand. Tijdens de cyclus volgt hij voortgang en eindmelding tot vijf minuten. |
| Alleen de voortgang bekijken | Open **Inleerstatus** (`/inleren`) en kies **Inleerstatus uitlezen**. | De pagina toont het laatste statusantwoord én de laatste ontvangen inleergebeurtenis. |

Tijdens een actieve cyclus vraagt de driver ongeveer elke drie seconden de leerstatus op. `SYSTEM LEARN COMPLETE` hoort bij het inleren van de **slag**. Voor een zojuist gekoppelde handzender kijk je naar `LearnComplete` na het starten van die zenderprocedure. Als de volgperiode verloopt zonder eindmelding, controleer je de werkelijke situatie en lees je de status opnieuw uit. De printbediening staat in de PAPILLON250-handleiding op de gedrukte pagina's 8–10. [Handleiding](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/PAPILLON250.pdf) · [Inleerlogica](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)