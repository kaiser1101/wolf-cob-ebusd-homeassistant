# Wolf COB mit ebusd und Home Assistant

ebusd-Konfiguration und Home-Assistant-Pakete für eine **Wolf COB** (Öl-Brennwertkessel) mit **Bedienmodul BM**.

![Heizungs-Dashboard in Home Assistant](docs/dashboard.png)

> [!WARNING]
> Privates Projekt, **nicht von Wolf** und nur an **einer einzigen Anlage** getestet. Nutzung auf eigene Gefahr.
> `35.csv` und `bm_regler.yaml` können Werte an der Heizung **verstellen**.

## Was es kann

- Kessel-, Speicher- und Außentemperatur **mithören statt abfragen**, der Kessel sendet sie etwa alle 31 Sekunden von selbst
- Flamme, 2. Brennerstufe und Heizkreispumpe erkennen
- Brennerstarts, Laufzeit und geschätzten Ölverbrauch pro Tag berechnen
- Heizkurve, Tag-, Spar- und Warmwassertemperatur in Home Assistant einstellen

## Voraussetzungen

- eBUS-Adapter, der von [ebusd](https://github.com/john30/ebusd) unterstützt wird
- Home Assistant mit MQTT-Broker und ebusd-Add-on
- getestet mit ebusd 26.1

## Aufbau

| Pfad | Inhalt |
|---|---|
| `ebusd/wolf-cob/08.csv` | Kessel (Adresse 08) und seine automatischen Sendungen |
| `ebusd/wolf-cob/35.csv` | Bedienmodul BM (Adresse 35), enthält auch Schreibbefehle |
| `homeassistant/packages/brenner_gesendet.yaml` | Flamme, Stufe 2 und Heizkreispumpe |
| `homeassistant/packages/brenner.yaml` | Starts, Laufzeit und Ölverbrauch |
| `homeassistant/packages/bm_regler.yaml` | Regler, **schreibt an die Heizung** (optional) |
| `homeassistant/automations/heizung_sensoren_automatik.yaml` | verteilt mitgehörte Werte auf die normalen Sensoren (optional) |

## Installation

1. Den Ordner `ebusd/wolf-cob` in den Konfigurationsordner des ebusd-Add-ons kopieren.
2. Diese Optionen im Add-on eintragen, IP-Adresse und Port anpassen:

   ```
   --device=ens:<IP-ADRESSE>:<PORT>
   --configpath=/config/wolf-cob
   --mqttjson
   --latency=50
   --pollinterval=5
   ```

   Nur wer Werte verstellen will, ergänzt `--mqttvar=filter-direction=r|u|^w`.
3. Add-on neu starten. Im Log muss `got 75 messages` stehen.
4. Die gewünschten Dateien aus `homeassistant/packages` nach `/config/packages` kopieren und in der `configuration.yaml` einbinden:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

5. Konfiguration prüfen und Home Assistant neu starten.

Die Entitätsnamen (z. B. `sensor.heating_ebusd_bm_tagtemperatur`) können bei dir anders lauten und müssen dann angepasst werden. `bm_regler.yaml` erwartet außerdem eine vorhandene Entität `number.heizkurve_bm`.

## Automatische Sendungen des Kessels

Telegramm `03 fe 0503`, Datenblock `01`:

```
03 fe 0503 08 01 08 5c 40 62 ff 2e 04
```

| Byte | Bedeutung | Umrechnung | Beispiel |
|---|---|---|---|
| `08` | Status | Zahl | 8 |
| `5c` | Aktion | Bits, siehe unten | 92 |
| `40` | Leistung bzw. Gebläse | % | 64 % |
| `62` | Kesseltemperatur | geteilt durch 2 | 49 °C |
| `ff` | kein Wert | – | – |
| `2e` | Speichertemperatur | direkt | 46 °C |
| `04` | Außentemperatur | direkt | 4 °C |

| Bit in `aktion` | Wert | Bedeutung |
|---|---|---|
| 3 | 8 | Flamme |
| 4 | 16 | Ventil 1 |
| 5 | 32 | Ventil 2 (2. Stufe) |
| 6 | 64 | Heizkreispumpe |

Die Bits wurden durch Vergleich mit abgefragten Werten ermittelt, nicht aus einer Wolf-Dokumentation.

## Grenzen

- Der Ölverbrauch ist eine **Schätzung**. Die Literwerte in `brenner.yaml` müssen an den eigenen Kessel angepasst werden, am besten nach dem Messprotokoll.
- Starts und Stopps werden bis zu etwa 31 Sekunden verspätet erkannt.

## Quellen und Lizenz

- [ebusd](https://github.com/john30/ebusd) von John Baier (GPL-3.0)
- [ism7mqtt](https://github.com/zivillian/ism7mqtt) (GPL-3.0), Quelle der Registernummern und Datentypen

Dieses Projekt steht unter der [GPL-3.0](LICENSE). Wolf ist eine Marke des jeweiligen Inhabers, es besteht keine Verbindung zum Hersteller.
