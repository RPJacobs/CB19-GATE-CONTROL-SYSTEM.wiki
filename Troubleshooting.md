[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Storingen-onderzoeken) · **English** · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Fehlersuche)

Start with the layer you can observe: the CB19 board, the ESP or the client app. Most feedback checks can be performed with the gate stationary. After an unexpected stop, note the time, the visible position and which control was used. Read the stop log before restarting the ESP because it is held in RAM.

## Symptoms and checks

| Symptom | First check | What it tells you |
| --- | --- | --- |
| ESP is reachable, but `READ DEVINFO` is empty and position unknown | Check the Tasmota home page, whether the CB19 driver loaded and whether the ESP pins match the installed driver. | The web server can work without a serial reply from the board. When idle, the driver retries missing board identification after about 30 seconds. |
| Tasmota loads but `/hek` returns 404 | Check that `CB19-Gate.tapp` is in the filesystem root, that the ESP restarted and that old CB19 files are not preventing the packaged app from loading. | The standalone driver can show values on the Tasmota home page without serving the packaged dashboard. |
| Dashboard works, but Home Assistant discovers nothing | Check `/hek-data?identity=1`. Add the integration manually by hostname or IP address if multicast does not reach that segment. | Product, API and device ID confirm that the identity endpoint responded. Normal status requests use your configured Tasmota web access. |
| Apple Home shows *No Response* | Check broker connectivity and whether Homebridge receives `Online` on the exact LWT topic. | LWT reports ESP availability. It does not confirm the gate's position. |
| LWT is `Online`, but tiles show stale states | Compare the device ID across all CB19 topics. Request a refresh on `/hek/autoclose/start` and compare the results with the dashboard. | This exercises position and settings feedback without moving the gate. |
| Only the F9 switch looks wrong | Look up the raw F9 value on the dashboard. | Both 3 s and 300 s appear as **on** in Homebridge. The web editor and Home Assistant show the exact delay. |

[ESP32 installation](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/ESP32-installation) · [Home Assistant](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Home-Assistant-in-English) · [Homebridge and MQTT](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-and-MQTT)

## Reconstruct an unexpected stop

Open `/hek-data?stoplog=1` on the ESP. It keeps the most recent **24** relevant lines and records time in milliseconds **since ESP boot**. Repeated polls reporting the same ongoing movement are condensed, leaving room for changes around the stop.

| Log entry | Interpretation |
| --- | --- |
| `TX STOP` | The local driver sent a stop request. This entry alone does not identify a person or client app. |
| `SINGLE STOPPED` / `DUAL STOPPED` | The board reports that a single-leaf or full-gate cycle has stopped. Check the percentage and preceding movement. |
| A stop with no `TX STOP` in the visible segment | The stopped state is known. Its cause may be missing from the limited history, and older entries may already have rolled out. |

A stopped state alone cannot distinguish a photocell event, an obstruction or a user action. Compare the sequence with what happened on site. Use an already observed stop for this analysis. [Stop log and status processing](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be) · [Serial protocol and gate status](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Serial-protocol-and-gate-status)

## Distinguish the two identities

`P190,PS17062E,V0.3` is an example of a **motor board** reply to `READ DEVINFO`. The twelve hexadecimal characters in the HTTP identity and MQTT prefix identify the **ESP's Wi-Fi interface**. If HA recognises the ESP but the board identity stays empty, you have narrowed the issue to two separate checks: reaching the network adapter and obtaining a reply from the control board. [HTTP identity](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/custom_components/cb19_gate/api.py) · [CB19 driver](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

[Contents](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/English)