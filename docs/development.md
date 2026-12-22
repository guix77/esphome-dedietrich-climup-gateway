# Installation and development

## Local environment and secrets

Use the repository's Docker Compose ESPHome CLI, pinned to **2026.11.0**.
The checkout is mounted at `/config`; build artifacts go to `build/climup/`,
working data to `.esphome/`, and downloaded toolchains to a named Docker volume.
No host ESPHome installation is required.

Copy `secrets.yaml.example` to `secrets.yaml` for a new installation. Fill in
Wi-Fi credentials and a unique API encryption key (32 random bytes, base64
encoded). OTA uses `encryption:` and inherits that same key; no OTA password is
needed. Keep this file private: Git ignores it.
Review the private file before flashing.

Use `dedietrich-climup-gateway.local.yaml` for the owner's device. This ignored
file includes the shared `dedietrich-climup-gateway.yaml`, so common changes stay
synchronized without duplicating settings. Keep personal overrides in the local
file and maintain both entry points. Never commit the local file.

```yaml
packages:
  device: !include dedietrich-climup-gateway.yaml
```

Run from the repository root:

```sh
docker compose run --rm esphome config dedietrich-climup-gateway.yaml
docker compose run --rm esphome config dedietrich-climup-gateway.local.yaml
docker compose run --rm esphome compile dedietrich-climup-gateway.local.yaml
```

Configuration output, generated C++ and firmware images can contain secrets;
keep them private. Do not commit `build/`, `.esphome/` or `secrets.yaml`.

The default hostname is `dedietrich-climupgateway-<last-six-MAC-hex-digits>`.
The gateway display name is **De Dietrich Clim’Up gateway**.

## Wiring and initial USB flash

The definitive pin table and its uncertainty are in [research](../research/README.md).
The red wire may remain connected through the level shifter to GPIO5 (D1): this
firmware leaves that pin unused. Black reaches RX-only GPIO4 (D2) through a
separate level-shifter channel. Yellow stays disconnected and insulated.
Connect level-shifter HV to regulated 5 V, LV to the board's 3.3 V, and use a
common ground. PAC 12 V feeds the buck input, never a GPIO or the 5 V rail directly.
The buck's measured output is 5.022 V; that measurement does not establish its
behavior under load. Preserve the existing Airzone wiring and configuration.

For the initial bench flash, use USB power with the PAC supply disconnected;
avoid connecting USB power and buck output simultaneously without power isolation.
The firmware logs on USB UART0 (GPIO1), separate from the PAC connector.

After validation and compilation, the initial host-only exception is:

```sh
esptool --chip esp8266 --port /dev/cu.usbserial-10 --baud 460800 write-flash 0x0 build/climup/.pioenvs/dedietrich-climupgateway/firmware.bin
```

This path assumes the default device name. If it is overridden, use the matching
`.pioenvs/DEVICE_NAME/firmware.bin`. No full-chip erase is required for a normal flash.

## Subsequent operation through Docker

After installation in the PAC, use OTA and network logging exclusively through
the container. Use the actual IP if mDNS discovery does not work from Docker:

```sh
docker compose run --rm esphome upload dedietrich-climup-gateway.local.yaml --device DEVICE_IP
docker compose run --rm esphome logs dedietrich-climup-gateway.local.yaml --device DEVICE_IP
```

Compile before uploading when configuration changes. Home Assistant uses the
ESPHome API encryption key from the private secrets file.

For a private capture:

```sh
mkdir -p captures
docker compose run --rm -T esphome logs dedietrich-climup-gateway.local.yaml --device DEVICE_IP > captures/passive.log 2>&1
```

The built-in UART debugger consumes incoming bytes without a device component
(`dummy_receiver: true`) and logs hexadecimal chunks at DEBUG level. A chunk ends
after 64 bytes or 50 ms without a received byte; these are **not established PAC
frame boundaries**. No traffic produces no UART lines. Software UART, logging
and Wi-Fi can lose bytes; this is not a lossless logic analyzer. Silence does not
prove incompatibility: pin identity, framing and unsolicited traffic remain unverified.

Keep raw logs private. Publish only minimal reviewed excerpts with provenance,
the firmware version, UART settings and capture conditions in `research/`.
