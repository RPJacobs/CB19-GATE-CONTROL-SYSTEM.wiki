[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Instellingen-en-inleren) · **English** · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Einstellungen-und-Einlernen)

The CB19 stores 19 settings. The Tasmota home page shows each decoded value alongside its raw code. For example, an automatic closing delay of three minutes appears as `[7]` and corresponds to `9:7` in a serial reply. To inspect or change one setting, open the CB19 settings editor at `/cb19`.

## Parameter reference

| Parameter | Meaning |
| --- | --- |
| F1 | Motor feedback method: overcurrent detection, limit switch or Hall sensor. |
| F2 | Opening current limit. |
| F3 | Closing current limit. With Hall feedback selected in F1, this field represents additional closing current. |
| F4 / F5 / F6 | Opening, closing and deceleration speeds. |
| F7 / F8 | Delay between leaves during opening and closing. |
| F9 | Automatic closing delay. |
| FA | Safety input mode. |
| FB | Pedestrian mode. |
| FC | Warning light behaviour. |
| FD / FE | Photocells 1 and 2. |
| FF | Buzzer. |
| FG | Electric lock operation. |
| FH | Orientation of the display on the board. |
| FI | Number of gate leaves. |
| FJ | Reversal on overcurrent during closing. |

The PAPILLON250 manual covers the **PS17062E** board identified in this project. See printed pages 12–13 for settings. The CB19U manual covers parameters and operating logic in sections 7.2–7.3. Use the manual corresponding to your motors and inputs. [PAPILLON250 manual](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/PAPILLON250.pdf) · [CB19U manual](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/CB19U-34100-125-10-C_CB19_manual_std_Wi-Fi_au.pdf)

## What happens when you save

Suppose F9 is set to three minutes and you choose 60 seconds. The editor checks the gate is stationary, then reads all 19 fields again. If another client changed F9 in the meantime, the request expires. Otherwise the editor replaces `9:7` with `9:5` in the fresh frame, retaining the order, spelling and zero padding of the 18 other fields. It reads the values back and compares those other fields as well before reporting the outcome. [Settings editor](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

| Raw F9 code | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Delay | Off | 3 s | 10 s | 20 s | 40 s | 60 s | 120 s | 180 s | 300 s |

The editor and Home Assistant offer all nine choices. Switching automatic closing on in Homebridge selects **180 seconds**. Switching it off selects zero. Any nonzero delay reads as on, including 60 seconds selected elsewhere. [Homebridge and MQTT](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-and-MQTT)

## Pairing a transmitter and learning gate travel

| Task | Procedure | Feedback |
| --- | --- | --- |
| Pair a handheld transmitter | Open the remote learning form, start learning and press the intended button on the remote. | The ESP follows `LearnStart` and `LearnComplete` for up to one minute. |
| Learn the travel of the leaves | Stand by the gate, clear the entire travel area, open the gate travel learning form and confirm before starting. The leaves can move during this procedure. | The ESP first requests the current gate position. It then tracks progress and completion for up to five minutes. |
| Inspect progress only | Open `/inleren` and request the learning status. | The page shows the latest status reply and the most recent learning event. |

During a learning cycle the ESP asks for status roughly every three seconds. `SYSTEM LEARN COMPLETE` refers to **gate travel**. For a newly paired remote, look for `LearnComplete` after starting the transmitter procedure. If tracking expires, check the gate itself and request a fresh status. Printed pages 8–10 of the PAPILLON250 manual describe the on-board procedures. [Manual](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/PAPILLON250.pdf) · [Learning logic](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

[Contents](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/English)