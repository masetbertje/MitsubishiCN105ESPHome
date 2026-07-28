# Apparatenregister

Laatst bijgewerkt: 28 juli 2026

IP-adressen zijn de laatst waargenomen DHCP-adressen. Gebruik voor normaal
beheer bij voorkeur de mDNS-naam; MAC-adressen zijn blijvend.

| Nr. | Ruimte | ESPHome-naam | Laatste IP | MAC-adres | Firmware | CN105 fysiek |
|---:|---|---|---|---|---|---|
| 1 | Woonkamer 1 | `airco-woonkamer-1` | `192.168.100.241` | `e8:f6:0a:98:f3:10` | Gereed | Geïnstalleerd en werkend |
| 2 | Woonkamer 2 | `airco-woonkamer-2` | `192.168.100.242` | `ac:a7:04:01:54:5c` | Gereed | Geïnstalleerd en werkend |
| 3 | Slaapkamer | `airco-slaapkamer` | `192.168.100.243` | `44:1b:f6:f6:6e:7c` | Gereed; wifi/API getest | Nog verifiëren na installatie |
| 4 | Lucien | `airco-lucien` | `192.168.100.244` | `44:1b:f6:f5:60:4c` | Gereed; wifi/API getest | Nog verifiëren na installatie |
| 5 | Kantoor | `airco-kantoor` | `192.168.100.245` | `50:78:7d:ce:8d:e4` | Gereed; wifi/API getest | Nog verifiëren na installatie |

## Configuratiebestanden

| ESPHome-naam | Configuratie |
|---|---|
| `airco-woonkamer-1` | `maset/airco-woonkamer-1.yaml` |
| `airco-woonkamer-2` | `maset/airco-woonkamer-2.yaml` |
| `airco-slaapkamer` | `maset/airco-slaapkamer.yaml` |
| `airco-lucien` | `maset/airco-lucien.yaml` |
| `airco-kantoor` | `maset/airco-kantoor.yaml` |

Nummer 5 heette tijdens de voorbereiding kort `airco-unit5`. Die build is vóór
het flashen gestopt en het apparaat is definitief als `airco-kantoor` geflasht.

## Nog af te ronden

- Slaapkamer fysiek aansluiten en CN105-verkeer via netwerklogs controleren.
- Lucien fysiek aansluiten en CN105-verkeer via netwerklogs controleren.
- Kantoor fysiek aansluiten en CN105-verkeer via netwerklogs controleren.
- Alle vijf apparaten aan Home Assistant toevoegen en duidelijke ruimtes
  toewijzen.
- Eventueel DHCP-reserveringen voor de vijf MAC-adressen instellen.
- Later echte kamersensoren via `remote_temperature_source` koppelen.
