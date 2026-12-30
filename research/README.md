# Hardware and protocol research

## December 23–30, 2026 follow-up

The [power-limitation research record](power-limitation.md) integrates the owner's
desktop ChatGPT conversation, heating/MUTE/TURBO/SLEEP reports, seven-day UART
inventory, reported power-cycle analysis, upstream source checks and controller,
application and firmware leads. Limited offline checks reproduce the status-frame
counts and constant technical bytes. Power-analysis filtering and timestamp
alignment remain unresolved; cycle statistics are attributed to the prior
analysis. No native power cap is demonstrated and no firmware or wiring changed.

Later evidence establishes received `01 2C` status frames and one logged `21 02`
experimental transmission. Earlier evidence boundaries below describe the initial
excerpts; they do not summarize the full December capture.

## Evidence status

The owner supplied a first passive UART excerpt while the gateway was installed
and powered by the PAC. It matches a valid AUX ping. See [frame analysis](aux-ping.md).
A subsequent owner-supplied [active exchange](aux-active-exchange.md) confirms
small/big AUX status retrieval. The owner corroborated the target and selected
mode against Airzone and reported plausible temperatures and an idle/no-demand
state. The owner reports stable 3-second pings and 7-second status polling through
11:47:22, with no visible errors; idle-state monitoring has stopped. Exact probe
meanings, long-term reliability and sustained coexistence with
Airzone still require corroboration.
The owner subsequently [tested fan-only operation through Airzone](fan-only-tests.md).
Actual fan speed is functionally corroborated at 0%, 33%, 67% and 100%, with
audible regime changes and no RPM measurement. The owner also functionally
validated Requested fan speed (Low/Medium/High), Selected mode (Fan only/Heating)
and Power (ON/OFF) in these tests, including heating selected without demand.
The derived Target temperature entity remains to be tested. Other reported
telemetry remained unchanged; no new interpretation is assigned to those fields.

Reported measurements below come from the owner, not independent measurements
by the software agent. Constant multimeter readings do not establish pin function.

## Owner-reported installation and measurements

- De Dietrich Clim’Up EMSG 50; indoor UGEC 50; outdoor MOSCE 50.
- PCB 7727544, silkscreen `FG1-DC-R5F100LE-V2.2`.
- Optional official Wi-Fi module EH987 (7740711) is not installed.
- Existing Airzone regulation must remain in service.
- Gateway: D1 Mini ESP8266, D-SUN 12 V to 5 V buck measured at 5.022 V,
  bidirectional BSS138 level shifter.

WIFI connector positions follow the owner's cable numbering; orientation has
not been independently established. Wire colors are specific to this cable.

| Position | Wire | Reported observation | Function status | Gateway wiring (prepared 0.2.0) |
| --- | --- | --- | --- | --- |
| 1 | Red | Constant 5.021 V | PAC RX hypothesized | Level shifter to GPIO5 / D1; TX enabled in prepared 0.2.0; unused in installed 0.1.0 |
| 2 | Black | Fluctuating around 5.029 V | PAC TX hypothesized | Level shifter to GPIO4 / D2; RX only |
| 3 | Absent | No pin | Owner confirmed | None |
| 4 | Yellow | Constant 5.029 V | Unknown signal | Disconnected and insulated |
| 5 | Green | Ground identified | Owner confirmed | Common GND |
| 6 | White | 12 V identified | Owner confirmed | Buck input |

HV on the level shifter uses the regulated 5 V rail; LV uses 3.3 V.
The owner explicitly chose permanent red-wire connection for a single installation.
The BSS138 circuit adds pull-up loading even with the ESP pin unused. With two
10 kΩ pull-ups at 5 V and 3.3 V, a driven low sinks approximately 0.83 mA from
the added resistors. This is generally modest for an ordinary UART output, but
neither resistor values nor the red pin's circuit have been independently verified.
A 5 V reading alone does not establish the pin's electrical function.

## Source-confirmed observations

### Aldes repository conventions

Reviewed the public [Aldes repository](https://github.com/guix77/esphome-aldes-usb-gateway)
and the owner's local checkout at commit `f391d8510d3082e10457dd73b36c5a9f87c4d009`:
`AGENTS.md`, `compose.yaml`, `packages/base.yaml`, root device configurations,
`.gitignore`, `secrets.yaml.example`, compile script and development guide.

Reused the small applicable subset: local YAML packages, pinned ESPHome Docker
CLI, ignored private secrets and local overrides, separate documentation/research,
VERSION and changelog. Product-specific packages, website, CI, C++ infrastructure
and release tooling were not carried over.

### AUX component

Reviewed upstream commit `11b9d4fd7616b7e807d3165cca486bde584a11af`
through a temporary reference checkout. Version 0.2.0 now uses the unmodified
upstream component as a dependency; it is not a fork.

- The [simple example](https://github.com/GrKoR/esphome_aux_ac_component/blob/11b9d4fd7616b7e807d3165cca486bde584a11af/examples/simple/aux_ac_simple.yaml)
  configures 4800 baud, 8 data bits, even parity, 1 stop bit.
- The [implementation](https://github.com/GrKoR/esphome_aux_ac_component/blob/11b9d4fd7616b7e807d3165cca486bde584a11af/components/aux_ac/aux_ac.h)
  defines a `0xBB` start byte, an 8-byte header with body length at offset 6,
  followed by a variable body and a two-byte check field. It includes ping reply
  generation and UART transmission; integrating it is not passive by default.
- The [hardware guide](https://github.com/GrKoR/esphome_aux_ac_component/blob/11b9d4fd7616b7e807d3165cca486bde584a11af/docs/HARDWARE-EN.md)
  describes several connector variants, including 5 V logic and a separate supply.
  These are community reports for other hardware, not this six-position connector.
- The [tested models list](https://github.com/GrKoR/esphome_aux_ac_component/blob/11b9d4fd7616b7e807d3165cca486bde584a11af/docs/AC_TESTED.md)
  does not name this De Dietrich installation. Similar electrical characteristics
  and UART settings do not establish compatibility.

### ESPHome and level shifting

- [ESPHome UART documentation](https://esphome.io/components/uart/#debugging):
  RX-only debug direction, dummy receiver and default hexadecimal logging.
  The repository pins ESPHome 2026.11.0; current online documentation can differ.
- The pinned container's `uart_component_esp8266.cpp` selects software serial for
  GPIO4 and passes an absent TX pin to its setup. `esp8266/core.cpp` only performs
  early GPIO initialization when enabled; this project explicitly disables it.
  The 0.1.0 generated firmware must contain no GPIO5 configuration or UART TX registration.
  These receive-only checks describe 0.1.0; prepared 0.2.0 deliberately registers
  GPIO5 TX. Source inspection is not an oscilloscope measurement of power-up transients.
- [NXP AN10441, section 2.1.1](https://cdn-shop.adafruit.com/datasheets/AN10441.pdf)
  explains the bidirectional MOSFET/pull-up circuit. It supports the loading
  explanation above, not identification of the PAC pin.

## Hypotheses and next evidence

1. The owner-supplied successful status exchange supports black as PAC TX and
   red as PAC RX through the existing level shifter.
2. The owner reports successful reception at 4800 8E1, with repeated valid AUX
   pings. This is hardware evidence reported by the owner, not an independent
   electrical measurement by the agent.
3. AUX reuse may be possible. Compare observed framing and lengths with upstream;
   the ping and both status responses now match. Physical sensor meanings and
   long-term behavior remain to be validated. The owner supplied active logs;
   the agent has performed no OTA deployment.
4. The supplied excerpt demonstrates unsolicited ping traffic without the official
   Wi-Fi module. Other unsolicited packet types have not been established.
5. Airzone should continue unchanged, but coexistence must be checked on the actual
   installation. Its transport and relation to this connector are unknown.

Only minimal sanitized protocol excerpts and owner-reported test summaries are
retained in research; raw logs remain private.

## Abandoned 21 02 investigation

The owner abandoned this direction. The experimental transmission interface and
capture code were removed; no additional packet variant is enabled. No hardware
result was supplied. See the [brief research record](aux-2102-experiment.md).
