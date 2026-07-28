# Installatie- en beheerrunbook

## Veilig aansluiten

1. Zet de betreffende airco spanningsloos.
2. Open de filterklep en verwijder de grote witte frontkap.
3. Open alleen de afscherming van de print die nodig is om CN105 te bereiken.
4. Blijf weg van de 230V-aansluitklem en de drie voedingsdraden.
5. Steek de 5-pins stekker volledig in `CN105`; hij hoort netjes vast te klikken.
6. Steek de 4-pins Grove-stekker in de Atom S3 Lite.
7. Koppel USB-C los voordat de airco weer spanning krijgt.
8. Leg de Atom geïsoleerd en zonder mechanische spanning op kabel of print.
9. Plaats afschermingen en kappen terug en schakel de spanning weer in.

## Configuratie controleren

Voer opdrachten uit vanuit:

```text
/Users/bruggeman/ClaudeProjects/MitsubishiCN105ESPHome
```

Voorbeeld voor Kantoor:

```sh
/Users/bruggeman/.local/bin/esphome config maset/airco-kantoor.yaml
```

## Via USB flashen

De Atom verscheen tijdens deze sessie als `/dev/cu.usbmodem101`. Controleer
altijd opnieuw welk USB-device aanwezig is:

```sh
ls /dev/cu.usbmodem*
```

Flashvoorbeeld:

```sh
/Users/bruggeman/.local/bin/esphome run maset/airco-kantoor.yaml \
  --device /dev/cu.usbmodem101
```

De eerste build per apparaat duurt langer omdat ieder apparaat een eigen
buildmap heeft.

## Netwerk en API controleren

Voorbeeld:

```sh
ping -c 1 airco-kantoor.local
nc -z -w 2 airco-kantoor.local 6053
```

Netwerklogs na installatie:

```sh
/Users/bruggeman/.local/bin/esphome logs maset/airco-kantoor.yaml \
  --device airco-kantoor.local
```

Goede CN105-signalen zijn onder andere:

- succesvolle antwoordcycli zonder timeout
- actuele modus, doeltemperatuur en kamertemperatuur
- foutcode `No Error`
- oplopende verbindings-uptime

Een kale, geflashte Atom aan USB kan wel wifi/API hebben maar logt terecht
`Heatpump did not reply: NOT CONNECTED` zolang CN105 niet is aangesloten.

## OTA bijwerken

Nadat wifi en API werken kan een volgende firmware zonder USB worden geladen:

```sh
/Users/bruggeman/.local/bin/esphome run maset/airco-kantoor.yaml \
  --device airco-kantoor.local
```

Vervang de naam door het gewenste apparaat uit `DEVICES.md`.

## Rechtstreeks bedienen

Bediening hoeft niet op Home Assistant te wachten. De vijf apparaten gebruiken
de versleutelde native ESPHome API op poort 6053. De test is uitgevoerd met de
Python-package `aioesphomeapi` en de sleutel `api_encryption_key` uit het lokale
`maset/secrets.yaml`.

Bij gebruik van `aioesphomeapi`:

- maak `APIClient` met `noise_psk` en `expected_name`
- verbind met `connect(login=True)`
- zoek de `ClimateInfo` via `list_entities_services()`
- stuur de opdracht met `climate_command(...)`
- `climate_command` is synchroon en mag niet met `await` worden aangeroepen
- sluit daarna af met `await client.disconnect()`

Op 28 juli 2026 is hiermee voor beide woonkamerunits bevestigd:

- modus `COOL`
- doeltemperatuur 22 °C
- ventilator `AUTO`

Dit is een historische test, geen garantie van hun latere actuele instelling.

## Home Assistant

- URL: `http://192.168.100.122:8123`
- Integratie: ESPHome
- Apparaten kunnen via hun `.local`-naam of laatst bekende IP worden toegevoegd.
- Gebruik de API-encryptiesleutel uit `maset/secrets.yaml` wanneer HA daarom
  vraagt.
- Wijs na toevoegen elke unit aan de juiste ruimte toe.
