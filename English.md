[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki) · **English** · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Deutsch)

An ESP32 replaces the CHOW Wi-Fi module on the serial header of a TMT CB19 swing gate. The CB19 still drives the motors, monitors its inputs and reports gate travel. The ESP32 makes that information available to a web dashboard, Home Assistant and Homebridge. Day-to-day operation is local.

## Contents

- [How we reverse engineered TMT CHOW](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/How-we-reverse-engineered-TMT-CHOW)
- [Serial protocol and gate status](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Serial-protocol-and-gate-status)
- [ESP32 installation](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/ESP32-installation)
- [Settings and learning](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Settings-and-learning)
- [Home Assistant in English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Home-Assistant-in-English)
- [Homebridge and MQTT](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-and-MQTT)
- [Troubleshooting](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Troubleshooting)

## How the components fit together

```mermaid
flowchart TD
    CB["CB19 control board"] <-->|Serial| ESP["ESP32 with Tasmota and Berry"]
    ESP <--> WEB["Web dashboard on the ESP"]
    ESP <-->|Local HTTP| HA["Home Assistant"]
    ESP <-->|MQTT| M["MQTT broker"]
    M <--> HB["Homebridge with Easy MQTT"]
    HB <--> APPLE["Apple Home"]
```

When someone uses the original handheld transmitter, the CB19 sends the ESP an event. The driver asks the board for its current position. This lets all three interfaces follow movements initiated elsewhere.

**Closing affects the whole gate.** You can open the pedestrian leaf separately or open both leaves. Closing from either control also closes the large leaf if it is open.

This wiki covers **v1.1.0**. The project documents Tasmota32 **14.4.1** with a CB19 that identifies itself as `P190,PS17062E,V0.3`. The original measurements date from October 2022. [Release v1.1.0](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/releases/tag/v1.1.0) · [Project README](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/README.md)