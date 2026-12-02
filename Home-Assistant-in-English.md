[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Home-Assistant) · **English** · [Deutsch](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Home-Assistant-auf-Deutsch)

Home Assistant communicates directly with the ESP32 over local HTTP. The ESP obtains gate data from the board over serial. Each CB19 can be added as a separate device. Use the same release for the ESP dashboard package and HA integration, starting with **v1.1.0**. [ESP32 installation](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/ESP32-installation) · [Release](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/releases/tag/v1.1.0)

## Install and connect

1. Open `/hek` on the ESP. Check that the dashboard shows the actual position of your gate.
2. In **HACS → Custom repositories**, add `https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM` with type **Integration**. Download **CB19 Gate** and restart Home Assistant. For manual installation, copy `custom_components/cb19_gate` into the `custom_components` folder in your HA configuration.
3. In **Settings → Devices & services**, confirm the discovered gate, give it a name and enter the Tasmota web credentials if configured.
4. If discovery does not reach your network segment, select **Add integration → CB19 Gate** and enter the ESP hostname or IP address. Tasmota builds with mDNS support advertise `_cb19-gate._tcp.local.` on port 80.

## What the entities represent

| Entity | Behaviour |
| --- | --- |
| Both-gates cover | Open, fully close or stop. Attributes include `gate_state`, `travel_percent`, `travel_path`, `devinfo` and the reported settings. |
| Pedestrian cover | Opens the pedestrian leaf. Closing from this entity **closes the whole gate**. Stop interrupts movement. |
| Automatic closing selector | Off and eight F9 delays from 3 to 300 seconds. The displayed value comes from the F9 field reported by the controller. |

Home Assistant polls roughly every **four seconds**. Device details normally refresh about once a minute and are retried sooner while the board identification is missing. Commands trigger a fresh update. Before issuing a command, the integration checks the ESP identity, so the installation remains associated with the same controller even if network addresses change. [HTTP client](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/custom_components/cb19_gate/api.py) · [Update coordinator](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/custom_components/cb19_gate/__init__.py)

## Animated dashboard card

Add `/cb19-gate-card/cb19-gate-card.js` once as a **JavaScript module** in dashboard resources. If you had a standalone card, replace its old resource URL. Add a **Manual card** and use the entity ID of the **both-gates cover** from the device page.

```yaml
type: custom:cb19-gate-card
entity: cover.driveway_both_gates
```

The entity ID above is an example. For a second controller, add another card and choose that controller's own cover. The main cover's attributes link to its pedestrian cover and F9 selector. [Cover implementation](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/custom_components/cb19_gate/cover.py) · [Troubleshooting](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Troubleshooting)

[Contents](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/English)