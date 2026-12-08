# Domoticz for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Domoticz](https://github.com/domoticz/domoticz)
— a home automation system to monitor and control
lights, switches and sensors from one web interface —
for TerraMaster NAS devices running TOS 7.0+.

Single container with embedded SQLite, no external
database. Packaged from the official Domoticz container
image, `domoticz/domoticz:2026.4` (stable release).
Configuration and the database live in the TOS data
folder.

## License

Domoticz is licensed under the **GNU General Public
License v3.0**; see `upstream-LICENSE.txt`.

## First run

Open the app from the TOS desktop. A setup wizard
creates the administrator account on first start;
complete it immediately, as there is no default
password. Only the web port is published
(18144 → 8080); the HTTPS and device-sharing ports are
not published, and USB dongles are not passed through.
Plain HTTP: use it only on a trusted LAN, never expose
it to the internet.

## Package contents

The submitted package (`domoticz-fe2131art.tar.gz`,
one per architecture) contains `config.ini`,
`docker-compose.yml`, `domoticz-fe2131art.lang` and
`domoticz-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both packages
deterministically; the resulting sha256 values match
the submitted release assets.

## Links

- Domoticz project:
  https://github.com/domoticz/domoticz
- TerraMaster developer portal:
  https://developer.terra-master.com
