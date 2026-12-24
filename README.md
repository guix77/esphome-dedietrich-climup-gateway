# ESPHome De Dietrich Clim’Up gateway

Version **0.2.0** prepares an experimental AUX telemetry gateway for a D1 Mini
ESP8266 connected to a De Dietrich Clim’Up EMSG 50 / UGEC 50 / MOSCE 50.
It provides Wi-Fi, encrypted ESPHome API and OTA, and INFO network logs.
The optional developer package adds DEBUG/USB logs and UART hex traces.
The shared entry point is `dedietrich-climup-gateway.yaml`. The owner's device
uses ignored `dedietrich-climup-gateway.local.yaml`, which includes both the shared
model and optional `packages/developer.yaml` as separate packages.
The developer package is an additive overlay; it does not include the base. Local overrides keep INFO network logs and disable raw UART logging while
retaining silent RX observation for state readouts.
The hostname adds the last six MAC hex digits to `dedietrich-climupgateway`.
Automatic MAC suffixing remains enabled; ESPHome also appends it to the gateway
display name.
The gateway display name is **De Dietrich Clim’Up gateway**.
The PAC is a separate device named **De Dietrich Clim’Up**, reached through
the gateway using `relation: via`. AUX entities belong to the PAC; firmware,
connectivity and gateway diagnostics belong to the gateway.

The owner reports successful passive reception powered by the PAC. The received
10-byte frame matches an AUX ping, including its checksum and approximate 3-second
cadence. A subsequent owner-supplied exchange confirms bidirectional small/big
status retrieval. Physical sensor meanings and Airzone coexistence remain to be
validated. See [active exchange analysis](research/aux-active-exchange.md).

The prepared firmware uses the unmodified upstream AUX component from its default
branch, without a pinned ref or fork. GPIO4 (D2) receives and GPIO5 (D1) transmits
at 4800 8E1 through the existing level shifter. It automatically answers pings and
requests status every 7 seconds. All 13 native AUX readouts are exposed, including
temperatures, inverter level, fan speed and status indicators. Nine additional
read-only entities expose target temperature, selected mode, power, requested
fan speed, Mute and Turbo from small status packets, plus Inverter reported,
Fan PWM and Raw error code from big status packets. The latter five are diagnostic
and disabled by default; their hardware interpretations remain unvalidated.
The climate entity is internal to avoid direct Home Assistant control. This is
not a protocol-level read-only lock. No control actions are configured.
Existing Airzone wiring and regulation must remain unchanged.

The owner has supplied logs from active AUX firmware; its exact flashed revision
was not supplied. No OTA deployment has been performed by the agent.
All subsequent deployment must use OTA after review and explicit authorization.
The receive-only package is retained for rollback preparation.

- [Installation and development](docs/development.md)
- [Hardware observations and protocol sources](research/README.md)
- [Remaining work](TODO.md)

Project configuration is entirely YAML; the external AUX implementation is C++. Development uses
the pinned Docker Compose ESPHome CLI, following the local packages and secrets
conventions of [the Aldes project](https://github.com/guix77/esphome-aldes-usb-gateway).
