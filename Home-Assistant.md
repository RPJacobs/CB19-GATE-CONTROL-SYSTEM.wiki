**Nederlands** · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Home-Assistant-in-English) · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Home-Assistant-auf-Deutsch)

Home Assistant communiceert rechtstreeks met de ESP32 over lokaal HTTP. De ESP leest de CB19 via de seriële verbinding uit. Je kunt meerdere CB19's als afzonderlijke apparaten toevoegen. Gebruik voor de ESP-app en de integratie dezelfde release, vanaf **v1.1.0**. [Installatie op de ESP32](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Installatie-op-de-ESP32) · [Release v1.1.0](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/releases/tag/v1.1.0)

## Installeren en koppelen

1. Controleer of `/hek` op de ESP de stand van je poort toont.
2. Open **HACS → Custom repositories**. Voeg `https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM` toe met type **Integration**. Download **CB19 Gate** en herstart Home Assistant. Voor een handmatige installatie kopieer je `custom_components/cb19_gate` naar `custom_components` in je Home Assistant-configuratiemap.
3. Open **Instellingen → Apparaten & diensten**. Bevestig het ontdekte apparaat en geef het een herkenbare naam, bijvoorbeeld *Oprit*. Vul de Tasmota-webgebruikersnaam en het wachtwoord in als je die op de ESP gebruikt.
4. Ontbreekt het apparaat bij de ontdekkingen, kies dan **Integratie toevoegen → CB19 Gate** en voer de hostnaam of het IP-adres van de ESP in. Dit werkt ook waar multicast tussen netwerksegmenten ontbreekt. De ESP adverteert `_cb19-gate._tcp.local.` op poort 80 wanneer de Tasmota-build mDNS ondersteunt.

## Wat de entiteiten voorstellen

| Entiteit | Gedrag |
| --- | --- |
| Cover voor beide vleugels | Openen, volledig sluiten en stoppen. De attributen bevatten onder meer `gate_state`, `travel_percent`, `travel_path`, `devinfo` en de uitgelezen instellingen. |
| Cover voor het loophek | Opent de voetgangersvleugel. **Sluiten sluit de hele poort**. Stoppen onderbreekt de beweging. |
| Keuzelijst voor automatisch sluiten | Uit plus de acht F9-vertragingen, van 3 tot 300 seconden. De getoonde selectie komt uit het door de controller gerapporteerde F9-veld. |

De integratie haalt de actuele status ongeveer elke **vier seconden** op. Gedetailleerde informatie wordt normaal eens per minuut ververst en eerder opnieuw geprobeerd zolang de controlleridentificatie ontbreekt. Na een opdracht vraagt Home Assistant direct een verversing aan. De integratie controleert vooraf de identiteit van de ESP. Daardoor blijft de koppeling aan dezelfde controller gebonden wanneer adressen op het netwerk veranderen. [HTTP-client](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/custom_components/cb19_gate/api.py) · [Verversing en apparaatregistratie](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/custom_components/cb19_gate/__init__.py)

## De geanimeerde kaart toevoegen

Voeg bij de dashboardbronnen `/cb19-gate-card/cb19-gate-card.js` één keer toe als **JavaScript-module**. Vervang bij een eerdere losse kaart de oude bronvermelding. Voeg daarna een **Handmatige kaart** toe en neem de entiteits-ID van de cover voor **beide vleugels** over uit de apparaatpagina.

```yaml
type: custom:cb19-gate-card
entity: cover.oprit_both_gates
```

`cover.oprit_both_gates` is een voorbeeld. Bij een tweede hek kies je voor een tweede kaart de eigen cover van dat apparaat. De hoofdcover verwijst via zijn attributen ook naar de bijbehorende loophekcover en F9-keuzelijst. [Cover-implementatie](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/custom_components/cb19_gate/cover.py) · [Storingen onderzoeken](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Storingen-onderzoeken)