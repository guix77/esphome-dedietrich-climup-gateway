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
file includes the shared `dedietrich-climup-gateway.yaml` and the optional
`packages/developer.yaml` as separate packages. The developer
file only adds debugging settings; it does not include or replace the base. Keep personal overrides in the local
file and maintain both entry points. Never commit the local file.

```yaml
packages:
  device: !include dedietrich-climup-gateway.yaml
  developer: !include packages/developer.yaml

substitutions:
  developer_uart_logging: "false"

logger:
  level: INFO
  baud_rate: 0

uart:
  - id: !extend pac_uart
    debug:
      direction: RX
```

For normal operation, include only the shared model. Add the developer package
alongside it when needed, as in the local example above. The developer overlay
is not a standalone device entry point and must not be validated or flashed alone.

Run from the repository root:

```sh
docker compose run --rm esphome config dedietrich-climup-gateway.yaml
docker compose run --rm esphome config dedietrich-climup-gateway.local.yaml
docker compose run --rm esphome compile dedietrich-climup-gateway.local.yaml
```

Configuration output, generated C++ and firmware images can contain secrets;
keep them private. Do not commit `build/`, `.esphome/` or `secrets.yaml`.

The default hostname is `dedietrich-climupgateway-<last-six-MAC-hex-digits>`.
Automatic MAC suffixing remains enabled, including ESPHome’s suffix on the
gateway display name. Use the current device IP for OTA upload.
The gateway display name is **De Dietrich Clim’Up gateway**.
`esphome.devices` declares the separate PAC **De Dietrich Clim’Up** with
`relation: via`. The internal AUX climate, all 13 native readouts and nine read-only state entities
explicitly use `device_id: pac_equipment`. Firmware, connectivity and gateway
diagnostics remain on the main device. Any future PAC entity must also set
that device ID; nested component entities do not implicitly inherit it.

The standard base package includes gateway Wi-Fi RSSI (dBm, diagnostic, disabled
by default, updated every 60 seconds) and Restart (a normal control button, with
no entity category). Neither sets `device_id`, so both belong to the gateway
rather than the PAC. They are available without the developer package.

## Wiring and initial USB flash

The pin table and its uncertainty are in [research](../research/README.md).
Prepared 0.2.0 uses black to GPIO4 RX and red to GPIO5 TX through separate
level-shifter channels. Historical 0.1.0 leaves GPIO5 unused; the owner has since reported an active
exchange from AUX firmware. Yellow stays
disconnected and insulated. No wiring change is requested.
Connect level-shifter HV to regulated 5 V, LV to the board's 3.3 V, and use a
common ground. PAC 12 V feeds the buck input, never a GPIO or the 5 V rail directly.
The buck's measured output is 5.022 V; that measurement does not establish its
behavior under load. Preserve the existing Airzone wiring and configuration.

For the initial bench flash, use USB power with the PAC supply disconnected;
avoid connecting USB power and buck output simultaneously without power isolation.
Only the developer configuration enables USB UART0 logging on GPIO1, separate
from the PAC connector. Normal and clean-local configurations use network logs.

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

The component consumes RX bytes. Normal operation has INFO network logs and a silent UART RX observation hook
for the nine read-only state entities. The optional `packages/developer.yaml` adds DEBUG
logs, USB logging on UART0 GPIO1 and the UART debugger (`dummy_receiver: false`)
for both directions. Chunks end at 64 bytes or 50 ms idle, which are not guaranteed
packet boundaries. Software UART and Wi-Fi can lose bytes.

The owner's local YAML deliberately includes both base and developer packages but
locally overrides the logger to INFO / baud_rate: 0 and keeps only silent RX
observation with `!extend pac_uart`, `direction: RX` and the local substitution
`developer_uart_logging: "false"`. To capture raw UART again, temporarily
remove the local logger/UART overrides and set `developer_uart_logging: "true"` and rebuild/upload using the local YAML.
Runtime log verbosity alone cannot enable the compile-time-disabled raw logging action.
Do not remove `uart.debug`: it enables the callback API used by state readouts. Native
telemetry remains available with either profile; no polling or control behavior
is changed by selecting the developer profile.

GPIO4 RX and GPIO5 TX use 4800 8E1. Developer serial logging uses separate
GPIO1 UART0 and neither PAC signal. The component answers pings and polls small
and big status every 7 seconds. All 13 native AUX readout entities are exposed.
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

## Developer experiments

All experiments belong in `packages/developer.yaml`; do not create an experiment
package. The native 30% power-limit experiment has been removed after the owner
reported a matching ACK followed by immediate and persistent zero readback.
The [research record](../research/power-limitation.md#manual-enabled-30-limit-test-owner-reported)
retains the evidence and its limits. Existing diagnostics, the shared RX observer
and ordinary developer UART logging remain available.

The ECO experiment is also closed and removed. The owner reported matching
ACKs but no active ECO readback with heating selected, whether PAC power was
OFF or ON. Final disable was acknowledged with ECO clear; cooling was not tested.
See the [ECO results](../research/power-limitation.md#manual-eco-test-owner-reported).
Neither experiment's buttons, scripts, state, opt-ins or specific logs remain.
Source cleanup does not update firmware already running on the gateway.

## Native AUX readouts

All readouts below belong to `pac_equipment`. They use upstream decoding and
are published from the already-requested small/big status packets; enabling
them does not add requests, change polling frequency or send setting commands.
Names use upstream interpretations pending revalidation during operation.

| YAML key | Entity name | Interpretation / limitation |
| --- | --- | --- |
| indoor_temperature | Indoor temperature | Plausible against owner room references |
| outdoor_temperature | Outdoor temperature | Plausible; ambient vs exchanger probe unresolved |
| inbound_temperature | Inbound temperature | Provisional probe meaning; idle capture decodes to -32 °C |
| outbound_temperature | Outbound temperature | Provisional probe meaning; idle capture decodes to 0 °C |
| compressor_temperature | Compressor temperature | Provisional probe meaning; idle capture decodes to 0 °C |
| inverter_power | Inverter level | Upstream percentage field, not electrical watts |
| actual_fan_speed | Actual fan speed | Fan-only levels 0/33/67/100% functionally validated by owner; mapped codes, not measured RPM |
| defrost_state | Defrost | Upstream status bit; revalidate when applicable |
| inverter_power_limit_value | Inverter power limit | Readback percentage, not a control |
| inverter_power_limit_state | Inverter power limit enabled | Readback flag, not a switch |
| vlouver_state | Vertical louver position | Upstream frontend mapping; relevance on this ducted PAC unresolved |
| display_state | Display | Upstream flag; relevance on this PAC unresolved |
| preset_reporter | Preset | Upstream derived preset text, not a selector |

No fork or ir_timer entity is added. The climate stays internal. Native AUX
options do not separately publish target/mode/power; the nine additional state
entities below use a small RX-only decoder in YAML. Revalidate the exposed readouts during a heating cycle and correct
interpretations when evidence warrants it. Invalid-looking values remain visible
for observation rather than being silently replaced or filtered.

Both YAML entry points must be validated after changes. The owner compiles the
local configuration; no compilation or OTA is part of this readout expansion.

## Nine read-only state entities

`packages/read-only-state.yaml` adds these publish-only entities to the PAC:

| Entity | Status source (absolute packet offsets, zero-based) |
| --- | --- |
| Target temperature | 0x11: 8 + (byte 10 >> 3) + byte 22 / 10 °C |
| Selected mode | 0x11: Byte 15 masked by E0; independent of the power flag |
| Power | 0x11: Byte 18, bit 5; not the heating activity or Airzone demand |
| Requested fan speed | 0x11: Byte 13 masked by E0; basic Low/Medium/High/Auto setting |
| Mute | 0x11: Byte 14 masked by 80; diagnostic, disabled by default |
| Turbo | 0x11: Byte 14 masked by 40; diagnostic, disabled by default |
| Inverter reported | 0x21: Byte 10 masked by 20; not the periodic-inverter bit 04 |
| Fan PWM | 0x21: Entire raw byte 14, without a unit or scaling |
| Raw error code | 0x21: Entire raw byte 29; error interpretation experimental |

Requested fan speed is distinct from Actual fan speed. It reports the basic
setting, not turbo/mute modifiers or physical airflow. Unknown mode/speed codes
publish Unknown rather than being presented as a recognized value.
Mute and Turbo are independent flags, not commands. Both bits are zero in the
available captures; their hardware compatibility and active states are unvalidated.

The upstream climate's public mode becomes off when its power flag is off and
its raw selected mode is private. To preserve Heating while Power is off, these
nine entities observe existing RX bytes through the public UART callback API.
The inline YAML lambda reassembles packets (bounded to 35 bytes), resets partial
packets after 200 ms without a received byte, verifies length and checksum, and
publishes the six small-status readouts only from type 07 / 15-byte body / 01 11
responses. The three big-status diagnostics accept type 07 / 24- or 25-byte body /
01 21 responses, using the same checksum validation. Other status subtypes
(including 0x2C) do not update these derived entities. It adds no UART
reads, writes or polling, and never invokes climate control methods. The upstream
component is unmodified. No ir_timer extraction is added.

Entities remain unknown until the first matching valid response, then retain
the last received values; no separate staleness timeout is implemented. Both
normal and clean-local profiles retain a silent RX hook. Developer raw logging
is optional and independent of state publication. Configuration validation does
not compile the inline lambda or establish hardware correctness.

## Default Home Assistant entity visibility

Eight PAC entities are enabled by default: Indoor temperature, Outdoor
temperature, Target temperature, Selected mode, Power, Actual fan speed,
Inverter level and Defrost.

Fourteen remain available but disabled by default: Requested fan speed, Inbound
temperature, Outbound temperature, Compressor temperature, Inverter power limit,
Inverter power limit enabled, Vertical louver position, Display, Preset, Mute,
Turbo, Inverter reported, Fan PWM and Raw error code.
Enable them in Home Assistant when needed for observation. The climate remains
internal. These defaults affect discovery visibility, not UART polling or field
decoding. Home Assistant may preserve existing user-selected enable/disable
settings instead of applying changed firmware defaults to existing entities.

## PAC entity categories

Normal entities are Indoor temperature, Outdoor temperature, Target temperature,
Selected mode, Power, Actual fan speed and Defrost. All seven are enabled by default.

Diagnostic entities are Inverter level (enabled by default), Requested fan speed,
Inbound temperature, Outbound temperature, Compressor temperature, Inverter power
limit, Inverter power limit enabled, Vertical louver position, Display, Preset,
Mute, Turbo, Inverter reported, Fan PWM and Raw error code.
The latter fourteen are disabled by default. Inverter level is a percentage indicator,
not measured electrical power. All PAC entities remain on `pac_equipment`, and
the climate remains internal. Gateway Wi-Fi RSSI is diagnostic/disabled by default;
Restart remains an enabled normal gateway control.

## PAC icons

Indoor temperature uses `mdi:home-thermometer`, Outdoor/Inbound/Outbound use
`mdi:thermometer`, Target temperature uses `mdi:thermometer-check`, and Compressor
temperature uses `mdi:heat-pump`. Selected mode uses `mdi:hvac`; Power retains
its device-class icon. Actual/requested fan speed use `mdi:fan` and Defrost uses
`mdi:snowflake-melt`. Inverter level uses `mdi:gauge`, both inverter-limit readouts
use `mdi:speedometer`, Vertical louver position uses `mdi:air-conditioner`, Display
uses `mdi:monitor` and Preset uses `mdi:tune`. These are presentation choices,
not additional validation of the fields' physical meanings.

## Derived entity hardware test status

The owner functionally validated Requested fan speed (Low/Medium/High against
33/67/100% Actual fan speed), Selected mode (Fan only while ventilating, Heating
without demand) and Power (ON during ventilation, OFF with heating selected but
no demand). Returning Q-Adapt to Minimum restored Requested fan speed to Low.
These are reported test conditions, not validation of all modes or compressor
activity. The derived Target temperature entity remains to be tested; the prior
18 °C raw-field corroboration is a separate result. See the
[fan-only test record](../research/fan-only-tests.md) for the full observations.

## Experimental big-status diagnostics

Offsets and masks were checked against GrKoR packet_big_info_body_t and its
parser at the reviewed revision recorded in research. Inverter reported exposes
byte 10 bit 5 (0x20), which upstream reads as is_inverter. Bit 2 (0x04) is the
separate is_inverter_periodic field. A false reported flag is not proof that the
physical machine lacks an inverter and does not indicate compressor activity.

GrKoR splits byte 14 into reserved bit 0 and a seven-bit fanPWM field in bits 1–7.
As requested, Fan PWM exposes the **entire raw byte**, 0–255, without a unit,
shift, mask or percentage conversion. The upstream bitfield alone would be
`(byte >> 1) & 0x7F`; that normalized value is not what this entity publishes.
Neither RPM, duty cycle nor airflow has been established on this installation.

GrKoR calls byte 29 zero15, with a comment that it is always zero in its evidence.
The name Raw error code is an experimental interpretation only. Publish the raw
0–255 byte without a fault dictionary, unit, device class or severity mapping;
zero must not be presented as confirmed absence of errors.

In the retained 0x21 capture, byte 10 is C0, byte 14 is 00 and byte 29 is 00:
Inverter reported decodes false, Fan PWM to 0 and Raw error code to 0. These are
offline readings of supplied bytes, not functional hardware validation of the
new entities. All three are PAC diagnostics disabled by default and remain
unknown until a matching valid response. No new query, command or dependency is
added. Observe them during normal operation before assigning physical meanings.
