[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Installatie-op-de-ESP32) · **English** · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Installation-auf-dem-ESP32)

The installed system uses one ESP32 running Tasmota32 and the CB19 motor board. The `CB19-Gate.tapp` package contains the Berry driver, dashboard and Dutch, English and German language files. Install this package for Home Assistant's local HTTP connection. A standalone `gate.be` is also available for serial and MQTT operation. [Release v1.1.0](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/releases/tag/v1.1.0)

## Serial connection

The original CHOW header is marked `RST`, `V5`, `RX`, `TX` and `GND`. The table gives the pins from the **ESP's** point of view. The unit used for capturing and the unit used in service take different roles.

| Software | Connected to | ESP receives on | ESP transmits on |
| --- | --- | --- | --- |
| `tmt-reverse.ino` | Original CHOW module during capture | GPIO16 | GPIO17 |
| `gate.be`, including the packaged version | CB19 board in normal operation | GPIO17 | GPIO16 |

The transmitter at one end connects to the receiver at the other. Check the serial interface and logic levels for your particular board and ESP. The `V5` power label does not specify the permitted voltage on an ESP signal input. [Module photo](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/img/tmt1.jpg) · [Capture firmware](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/tmt-reverse.ino) · [Driver serial configuration](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be)

## Install the dashboard

1. Use a Tasmota32 build for ESP32 with Berry, filesystem, web server and MQTT support. The project documents Tasmota32 14.4.1.
2. Download `CB19-Gate.tapp` from your chosen release. Keep it intact. In Tasmota open **Tools → Manage File system** and upload it to the filesystem root.
3. With the gate stationary and in sight, restart the ESP. Choose the gate overview on the Tasmota home page or open `/hek`.
4. Compare the displayed position with the actual gate. On the Tasmota home page, a value next to **READ DEVINFO** confirms a serial reply from the CB19.
5. For Home Assistant, use local HTTP. For Homebridge, also configure the broker in **Configuration → Configure MQTT**.

[Releases](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/releases/tag/v1.1.0) · [Home Assistant](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Home-Assistant-in-English) · [Homebridge and MQTT](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-and-MQTT)

## Upgrade or roll back

| Previous installation | Migration |
| --- | --- |
| One `CB19-Gate.tapp` | Save the old package, replace the file under the same name and restart. Restore the saved version and restart to roll back. |
| Loose `gate.be` or `hek.be` with `hekweb.be` | Back up the scripts and `autoexec.be`. Remove the CB19 load lines. Move the old CB19 drivers and their compiled `.bec` files out of the root, or rename them with a `.bak` suffix. |
| `Hekoverzicht.tapp` | Save a copy and remove the old dashboard package before installing the new one. Preserve startup lines belonging to other apps. |

Keep a single active CB19 driver. Leftover legacy files can cause the package to skip startup. To restore a loose-file setup, remove the new package, restore the old files and load lines, then restart. When moving from v1.0.x to v1.1.0, update MQTT clients to the per-controller topics. [Migration notes](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/README.md) · [MQTT migration](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Homebridge-and-MQTT)

## Standalone driver

Upload `gate.be` to the root and add `load("gate.be")` to the existing `autoexec.be`. The standalone driver exposes gate position, board information and settings on the Tasmota home page. The animated overview at `/hek` and Home Assistant's HTTP integration use the dashboard package. [Driver](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/gate.be) · [Dashboard source](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/app/hekweb.be)

[Contents](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/English)