[Nederlands](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Home-Assistant) · [English](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Home-Assistant-in-English) · **Deutsch**

Home Assistant kommuniziert direkt über lokales HTTP mit dem ESP32. Der ESP liest die Torsteuerung über die serielle Verbindung aus. Jede CB19 lässt sich als eigenes Gerät hinzufügen. Verwende für ESP-Dashboard und HA-Integration dieselbe Version, beginnend mit **v1.1.0**. [Installation auf dem ESP32](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Installation-auf-dem-ESP32) · [Veröffentlichte Version](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/releases/tag/v1.1.0)

## Installieren und verbinden

1. Öffne `/hek` auf dem ESP und prüfe, ob die angezeigte Torstellung stimmt.
2. Füge unter **HACS → Benutzerdefinierte Repositories** das Repository `https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM` als **Integration** hinzu. Lade **CB19 Gate** herunter und starte Home Assistant neu. Für eine manuelle Installation kopiere `custom_components/cb19_gate` in den Ordner `custom_components` deiner HA-Konfiguration.
3. Bestätige unter **Einstellungen → Geräte & Dienste** das erkannte Tor. Gib ihm einen eindeutigen Namen und trage die Tasmota-Webzugangsdaten ein, falls eingerichtet.
4. Erreicht die automatische Erkennung dein Netzwerksegment nicht, wähle **Integration hinzufügen → CB19 Gate** und gib Hostname oder IP-Adresse des ESP ein. Tasmota-Builds mit mDNS unterstützen die Ankündigung von `_cb19-gate._tcp.local.` auf Port 80.

## Bedeutung der Entitäten

| Entität | Verhalten |
| --- | --- |
| Torentität für beide Flügel | Öffnen, vollständig schließen und stoppen. Zu den Attributen gehören `gate_state`, `travel_percent`, `travel_path`, `devinfo` und die ausgelesenen Einstellungen. |
| Torentität für den Gehflügel | Öffnet den Gehflügel. Schließen über diese Entität **schließt das gesamte Tor**. Stopp unterbricht die Fahrt. |
| Auswahl für automatisches Schließen | Aus und acht F9-Verzögerungen zwischen 3 und 300 Sekunden. Die angezeigte Auswahl stammt aus dem zurückgemeldeten F9-Feld. |

Home Assistant fragt den Status ungefähr alle **vier Sekunden** ab. Gerätedetails werden normalerweise etwa jede Minute aktualisiert. Fehlt die Platinenkennung, versucht es die Integration früher erneut. Nach einem Befehl fordert sie eine Aktualisierung an. Vor der Bedienung prüft sie die Gerätekennung des ESP. So bleibt die Anlage derselben Steuerung zugeordnet, auch wenn sich Adressen im Netz ändern. [HTTP-Client](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/custom_components/cb19_gate/api.py) · [Datenaktualisierung](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/custom_components/cb19_gate/__init__.py)

## Animierte Dashboard-Karte

Trage `/cb19-gate-card/cb19-gate-card.js` einmal als **JavaScript-Modul** in den Dashboard-Ressourcen ein. Ersetze bei einer früheren Einzelinstallation die alte Ressourcen-URL. Füge eine **manuelle Karte** hinzu und übernimm von der Geräteseite die Entitäts-ID für **beide Torflügel**.

```yaml
type: custom:cb19-gate-card
entity: cover.einfahrt_both_gates
```

Die Entitäts-ID im Beispiel ist ein Platzhalter. Für eine zweite Steuerung lege eine zweite Karte mit deren eigener Torentität an. Die Hauptentität verweist in ihren Attributen auf den zugehörigen Gehflügel und die F9-Auswahl. [Implementierung der Torentitäten](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/blob/b0db805ea3d5642ece891ce1d26f9ea07077d121/custom_components/cb19_gate/cover.py) · [Fehlersuche](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Fehlersuche)

[Inhalt](https://github.com/RPJacobs/CB19-GATE-CONTROL-SYSTEM/wiki/Deutsch)