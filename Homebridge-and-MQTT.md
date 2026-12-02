[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-en-MQTT) · **English** · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-und-MQTT)

The ESP and Homebridge connect to the same MQTT broker. **Homebridge Easy MQTT** exposes three accessories in Apple Home: one for both leaves, one for the pedestrian leaf and a switch for automatic closing (F9). Home Assistant can use its own local HTTP connection alongside them. [Complete Easy MQTT configuration example](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/README.md#2-configure-homebridge-easy-mqtt)

## Values for your installation

| Value | Where to find it |
| --- | --- |
| Broker | Configure it on the ESP under **Configuration → Configure MQTT** and use the same broker in Homebridge. |
| ESP device ID | Open `/hek-data?identity=1` and read `id`. With the standalone driver, run `Status 5` in Tasmota and use `StatusNET.Mac`. Format the ID as twelve lowercase hexadecimal characters without colons. |
| Availability | The default Tasmota path is `tele/<Tasmota-Topic>/LWT`, with online payload `Online`. If you changed `FullTopic`, use the resulting availability topic. |

From **v1.1.0**, every CB19 topic starts with `cb19/<device-id>`. Append the suffix below, including its leading slash. LWT follows Tasmota's own topic layout. Topic names and payloads are case-sensitive.

| Purpose | Both leaves | Pedestrian leaf |
| --- | --- | --- |
| Send a target | `/hek/set/percentage` | `/hek/set/ped_percentage` |
| Read position | `/hek/percentage` | `/hek/ped_percentage` |
| Read current state | `/gate/getCurrentDoorState` | `/gate/getCurrentPedState` |
| Read target state | `/gate/getTargetDoorState` | `/gate/getTargetPedState` |
| Read movement | `/gate/getState` | `/gate/getPState` |

The full-gate topic accepts `100` or `99` to open. The pedestrian topic accepts `25`. On either topic `0` **closes the whole gate**. Current states are `open`, `closed`, `opening`, `closing` and `stopped`. The movement topic reports `INCREASING`, `DECREASING` or `STOPPED`. The numeric command topics accept the listed targets only. For example, 50 does not request a halfway stop. [Driver handling](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

## Configure the accessories

1. Install **Homebridge Easy MQTT** from **Plugins**. The project example uses its version 2.2.1 configuration format.
2. Merge the three accessories from the example into your Easy MQTT configuration. Substitute your broker, device ID and LWT path. Keep the expressions that translate `open` and `closed` into numeric values on the outgoing topics.
3. Leave **retain off** for movement commands. A broker can redeliver a retained command when the ESP reconnects. Restart the relevant Homebridge instance or child bridge. Its accessories appear in Apple Home if the bridge is already paired.
4. With the gate stationary, compare the actual states against the ESP dashboard. A target records the user's request. The current state records the board's feedback.

The F9 switch reads `/hek/autoclose/state` and sends `ON` or `OFF` to `/hek/autoclose/cmd`. Switching on always selects 180 seconds. Any nonzero delay reads as `ON`. Sending a message to `/hek/autoclose/start` requests a fresh position and settings report without moving the gate. [F9 values](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Settings-and-learning) · [Configuration and read-only checks](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/README.md)

## Migration and additional gates

Replace shared legacy topics on subscribers and publishers, including automations and the F9 refresh sent at connect time. Keep each existing Easy MQTT accessory's type, name and `info.id` to preserve its identity in rooms, scenes and automations.

A second ESP needs its own device ID, Tasmota Topic and MQTT Client ID. Give its three accessories unique names and `info.id` values. Both controllers can use the same broker. [Migration table](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/README.md)

[Contents](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/English)