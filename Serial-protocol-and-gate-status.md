[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Serieel-protocol-en-hekstatus) · **English** · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Serielles-Protokoll-und-Torstatus)

The CB19 exchanges lines of plain text at **9600 baud, 8 data bits, no parity and one stop bit (8N1)**. The Berry driver sends CRLF at the end of each line. It accepts CR, LF or CRLF on input and buffers an incomplete line across UART reads. A single read can end halfway through a message. [Driver](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

## Reading a capture

```text
READ STATUS;src=P0004A83
ACK STATUS:FULL CLOSED,0
$V1PKF0,17,Closed;src=0001
```

The first two lines are a request and its reply. The third is a separate example of an unsolicited event. In the reply, the comma separates the state `FULL CLOSED` from the travel position `0`. The event names the transition, `Closed`. The two `src` values appear exactly as recorded. This capture alone does not establish a general meaning for every source value or event number. [Original capture](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/591d9cbed277dc1ff06a8f73e7811425e1e9c9b1/README.md)

## Interpreting movement

| CB19 status | How the driver interprets it |
| --- | --- |
| `FULL OPENING` / `FULL CLOSING` | Full-gate movement. The reported percentage describes the combined travel. |
| `PED OPENING` / `PED CLOSING` | A pedestrian cycle. The large leaf is shown as closed. |
| `FULL CLOSED` / `PED CLOSED` | Confirms the closed endpoint for both controls. |
| `FULL OPENED` | Confirms the open endpoint for both controls. |
| `PED OPENED` | The pedestrian leaf is open and the large leaf is closed. |
| `SINGLE STOPPED` / `DUAL STOPPED` | Travel has stopped. The driver treats `SINGLE STOPPED,25` as the pedestrian open endpoint. An intermediate stop alone gives no cause. |

The board supplies **one percentage per movement**. MQTT represents the pedestrian endpoints as 0 and 25, and the full-gate endpoints as 0 and 100. During combined travel there are no independent measurements of the two leaf angles. If a full opening starts with the pedestrian leaf already open, the driver can keep that leaf displayed as open while the rest of the gate moves.

Events such as `Opening` or `PedClosing` trigger position polling. During movement the driver normally asks about once per second, leaving room for configuration queries. Immediately after a command, the board may still report the old endpoint. The driver allows for this and ends tracking after roughly 60 seconds if it receives no confirmed endpoint. [Status processing](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be) · [Troubleshooting](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Troubleshooting)

## Identifying the board and reading settings

In the documented installation, `READ DEVINFO` returned `P190,PS17062E,V0.3`. This identifies the **control board**. Home Assistant and MQTT use a separate **ESP32 device ID**, so two installations with identical boards remain distinguishable.

`READ FUNCTION` returns all 19 settings in one message. `2:01,3:01` illustrates the original zero padding. `9:7` is F9 with a 180-second delay. The editor reads settings back before it reports a verified change. [Settings and learning](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Settings-and-learning) · [Sample replies](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/commands.php)

[Contents](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/English)