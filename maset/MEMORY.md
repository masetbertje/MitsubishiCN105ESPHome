# Maset-airco's — blijvend projectgeheugen

Laatst bijgewerkt: 28 juli 2026

Dit is het startpunt voor later werk aan de vijf Mitsubishi-airco's thuis.
Lees daarna:

- [DEVICES.md](DEVICES.md) voor namen, adressen en installatiestatus.
- [RUNBOOK.md](RUNBOOK.md) voor flashen, aansluiten, testen en bedienen.

## Project

- Lokale repo: `/Users/bruggeman/ClaudeProjects/MitsubishiCN105ESPHome`
- Werkbranch: `maset-aircos`
- Eigen remote: `git@github.com:masetbertje/MitsubishiCN105ESPHome.git`
- Configuratiemap: `maset/`
- ESPHome: `/Users/bruggeman/.local/bin/esphome`
- Tijdens de installatie gebruikt: ESPHome 2026.7.3 en ESP-IDF 5.5.5.

Niet committen of delen:

- `maset/secrets.yaml`
- wifiwachtwoorden, OTA-wachtwoorden en de ESPHome API-sleutel

`secrets.yaml` wordt door `maset/.gitignore` genegeerd.

## Besluiten en hardware

- Binnenunits: Mitsubishi Electric MSZ-HR35VF-familie.
  Het gefotografeerde typeplaatje was exact `MSZ-HR35VF`; controleer de
  overige typeplaatjes voordat dit voor alle vijf als bewezen geldt.
- Controller: M5Stack Atom S3 Lite.
- Airco-interface: CN105 op de print van de binnenunit.
- Kabel: 4-pins HY2.0/Grove aan de Atom, 5-pins PAP-05V-S aan CN105.
- CN105 voedt de Atom met 5 V; na installatie is geen USB-voeding nodig.
- UART: GPIO1 TX, GPIO2 RX, 2400 baud. De component configureert 8E1.
- Alle vijf Atoms zijn ook als actieve ESPHome Bluetooth Proxy ingesteld.

## Netwerk en software

- Wifi-SSID: `La Montaña` — inclusief spatie, accent en hoofdletters.
- Het wachtwoord staat uitsluitend in `maset/secrets.yaml`.
- ESPHome native API: TCP-poort 6053, met encryptie.
- Home Assistant: `http://192.168.100.122:8123`
- Home Assistant-integratie was op 28 juli 2026 nog niet afgemaakt.
- Rechtstreekse bediening via de versleutelde ESPHome API is wel getest.

Gedeelde configuratie:

- `maset/common.yaml`
- logger via USB-Serial/JTAG op 115200 baud
- lokale CN105-component uit `components/`
- OTA, fallback access point, API-encryptie en Bluetooth Proxy

De secret-namen die de configuratie verwacht:

- `wifi_ssid`
- `airco_wifi_password`
- `api_encryption_key`
- `ota_password`
- `fallback_ap_password`

## Bewezen werking

- Woonkamer 1 en Woonkamer 2 zijn fysiek op CN105 aangesloten en communiceren
  zonder time-outs of aircofout.
- Beide woonkamerunits zijn rechtstreeks via de ESPHome API succesvol op
  koelen, 22 °C en ventilator Auto gezet.
- Slaapkamer, Lucien en Kantoor zijn geflasht en bereikten wifi plus API.
  Hun CN105-verbinding moet na fysieke installatie nog afzonderlijk worden
  geverifieerd; zie [DEVICES.md](DEVICES.md).

## Belangrijke valkuilen

- De zwarte aansluiting onder `STRIP LENGTH` is de 230V-klem, niet CN105.
- Schakel de airco bij openen en aansluiten spanningsloos.
- Sluit USB niet tegelijk als voeding aan wanneer de Atom al door CN105 wordt
  gevoed.
- `Heatpump did not reply: NOT CONNECTED` is normaal bij een kale Atom aan USB.
  Dezelfde melding is na installatie juist een aanwijzing om kabel, richting,
  connector en CN105 te controleren.
- De Daikin-plafondcassettes op het werk horen niet bij dit CN105-project.
  Die gebruiken waarschijnlijk P1/P2 en vereisen een andere interface.
