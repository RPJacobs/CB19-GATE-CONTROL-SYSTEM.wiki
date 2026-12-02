[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Reverse%E2%80%90engineering-van-TMT-CHOW) · **English** · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Wie-wir-das-TMT-CHOW-Protokoll-entschl%C3%BCsselt-haben)

The original CHOW app operated the gate through an external service. In October 2022 the project set out to answer a narrower question: what does the CHOW Wi-Fi module say to the CB19 inside the enclosure? Understanding that link would let a local controller use the original motor board. [Original lab notes and photographs](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/591d9cbed277dc1ff06a8f73e7811425e1e9c9b1/README.md)

## Watching both sides of the conversation

The opened CHOW module had five markings on its header: `RST`, `V5`, `RX`, `TX` and `GND`. The module and app stayed in use during the test. An ESP running `tmt-reverse.ino` sat at the CHOW end. A second ESP running **esp-link** sat at the CB19 end. The two forwarded the serial data over Wi-Fi while the first ESP printed traffic from both directions on its debug console.

| Link | What it carried |
| --- | --- |
| CHOW module to capture ESP | UART at **9600 baud, 8N1** |
| Capture ESP to esp-link | The bytes travelling to and from the actual control board |
| Capture ESP to debug console | A copy of the traffic at **115200 baud** |

The sketch added the labels `gate:` and `tmt:` to the console output. They were never part of the messages on the wire. [Capture sketch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/tmt-reverse.ino) · [esp-link](https://github.com/jeelabs/esp-link) · [Module photo 1](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/img/tmt1.jpg) · [Module photo 2](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/img/tmt2.jpg) · [ESP setup](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/img/esp.jpg)

## Matching app actions to messages

Opening the app produced readable text. Operating one control at a time let the author match pedestrian opening, full opening, full closing and stopping to distinct commands. Two observations revealed how to keep a local display in sync.

| Observation | Interpretation |
| --- | --- |
| `READ STATUS` was followed by `ACK STATUS:FULL CLOSED,0`. | The board could supply both a named endpoint and a numeric position whenever a client asked. |
| `$V1PKF0,17,Closed;src=0001` arrived when the gate closed. | The board also announced events on its own. The driver could use an event to trigger a fresh position query. |

The distinction still matters. Sending a command establishes a target. A reply from the board confirms the actual position. [Serial protocol and gate status](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Serial-protocol-and-gate-status)

## Giving the module a bench controller

To study the settings menu, the author kept the original CHOW module and used `server.php` to stand in for the CB19. The server passed each incoming line to `commands.php`, which logged the time and returned fixed replies to three known queries.

| Query | Simulated reply |
| --- | --- |
| `READ STATUS` | `ACK STATUS:PED CLOSED,0` |
| `READ DEVINFO` | `ACK READ DEVINFO:P190,PS17062E,V0.3` |
| `READ FUNCTION` | One reply with all 19 fields, `1` through `9` and `A` through `J`. |

In one recorded settings message, `9:7` changed to `9:0`. In another, `2:01` changed to `2:02`. Both times the app sent the entire set of fields. This explains why today's editor preserves the order and zero padding, then reads the settings back. The simulator's fixed replies describe its test fixture and cannot establish the position of a physical gate. [PHP server](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/server.php) · [Recorded settings and simulated replies](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/commands.php)

## From two test ESPs to one installed ESP32

The first local driver replaced CHOW with Tasmota, Berry and an MQTT connection to Homebridge. The second ESP and the PHP server were research tools. The installed system needs one ESP32 connected to the CB19. The dashboard, Home Assistant integration and separate MQTT topics per controller all build on the same board messages. [Current driver](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be) · [ESP32 installation](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/ESP32-installation)

[Contents](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/English)