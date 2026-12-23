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

The prepared default hostname is `dedietrich-climupgateway`. Automatic MAC
suffixing is disabled because it also appends a suffix to the display name.
The installed 0.1.0 hostname still has its MAC suffix until OTA deployment; use
the current device IP for the upload.
The gateway display name is **De Dietrich Clim’Up gateway**.
`esphome.devices` declares the separate PAC **De Dietrich Clim’Up** with
`relation: via`. The internal AUX climate and both nested temperature sensors
explicitly use `device_id: pac_equipment`. Firmware, connectivity and gateway
diagnostics remain on the main device. Any future PAC entity must also set
that device ID; nested component entities do not implicitly inherit it.

## Wiring and initial USB flash

The pin table and its uncertainty are in [research](../research/README.md).
Prepared 0.2.0 uses black to GPIO4 RX and red to GPIO5 TX through separate
level-shifter channels. Installed 0.1.0 still leaves GPIO5 unused. Yellow stays
disconnected and insulated. No wiring change is requested.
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
docker compose run --rm -T esphome logs dedietrich-climup-gateway.local.yaml --device DEVICE_IP > captures/uart.log 2>&1
```

## Prepared 0.2.0 telemetry

The shared entry point includes `packages/aux.yaml`. The upstream external
component uses the repository default branch (currently master), with no ref
specified and `refresh: 0s` so validation/builds check for upstream changes.
Record the downloaded revision for each reviewed build; later builds may differ.
No fork or component modification is used.

The component consumes RX bytes; the debugger uses `dummy_receiver: false`
and logs both directions. Chunks end at 64 bytes or 50 ms idle, which are not
guaranteed packet boundaries. Software UART and Wi-Fi can lose bytes.

GPIO4 RX and GPIO5 TX use 4800 8E1. The logger remains on separate GPIO1 UART0;
it does not use either PAC signal. The component answers pings and polls small
and big status every 7 seconds. Indoor/outdoor temperature sensors are exposed.
The climate entity is internal, with optimistic reporting disabled. Do not add
control actions: the component has no general read-only command lock.

Do not deploy until the prepared changes and build results have been reviewed
and OTA deployment explicitly authorized. All subsequent flashing is OTA using
the local YAML and Docker commands above. Compilation does not prove PAC
compatibility. First acceptance requires valid state replies, plausible readings
and unchanged Airzone operation; keep raw logs private.

For rollback preparation, replace the shared package include `aux` with
`passive_uart: !include packages/passive-uart.yaml`, validate both entry points
and compile the local entry point before OTA. Keep a private copy of the known
passive binary before compiling 0.2.0; do not overwrite it with active firmware.
Only minimal reviewed protocol excerpts belong in `research/`.
