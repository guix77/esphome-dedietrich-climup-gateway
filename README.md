# ESPHome De Dietrich Clim’Up gateway

Version **0.1.0** is an experimental, receive-only UART logger for a D1 Mini
ESP8266 connected to a De Dietrich Clim’Up EMSG 50 / UGEC 50 / MOSCE 50.
It provides Wi-Fi, encrypted ESPHome API, encrypted OTA and raw hex logs.
The shared entry point is `dedietrich-climup-gateway.yaml`. The owner's device
uses ignored `dedietrich-climup-gateway.local.yaml`, which includes it. The hostname
adds the last six MAC hex digits to `dedietrich-climupgateway`.
The gateway display name is **De Dietrich Clim’Up gateway**.
It does not control the PAC. Existing Airzone regulation remains in place.

PAC protocol compatibility is **unconfirmed**. No AUX component is integrated.
The current hypothesis is software UART at 4800 baud, 8E1 on GPIO4 (D2).
The red wire stays connected through the level shifter to unused GPIO5 (D1).
Only the yellow wire stays disconnected and insulated.

- [Installation and development](docs/development.md)
- [Hardware observations and protocol sources](research/README.md)
- [Remaining work](TODO.md)

Firmware is entirely YAML using built-in ESPHome components. Development uses
the pinned Docker Compose ESPHome CLI, following the local packages and secrets
conventions of [the Aldes project](https://github.com/guix77/esphome-aldes-usb-gateway).
