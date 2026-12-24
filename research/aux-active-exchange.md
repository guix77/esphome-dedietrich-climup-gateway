# First owner-reported bidirectional AUX exchange

## Provenance and confirmed scope

The owner supplied an RX/TX excerpt spanning 11:44:37.218–11:44:44.847 after
preparing the 0.2.0 AUX integration. Capture date, exact flashed revision and
independent temperature references were not supplied. These are owner-reported
hardware observations, not a live capture or deployment performed by the agent.
Keep the full logs private; only one sanitized exchange is retained below.

## Minimal exchange and software verification

```text
PAC -> gateway: BB 00 01 00 00 00 00 00 43 FF
Gateway -> PAC: BB 00 01 80 01 00 08 00 1C 27 00 00 00 00 00 00 1E 58
Gateway -> PAC: BB 00 06 80 00 00 02 00 11 01 2B 7E
PAC -> gateway: BB 00 07 00 00 00 0F 00 01 11 57 E0 16 60 00 80 00 00 00 00 00 00 00 BF 2D
Gateway -> PAC: BB 00 06 80 00 00 02 00 21 01 1B 7E
PAC -> gateway: BB 00 07 00 00 00 18 00 01 21 C0 84 00 00 00 33 00 00 00 00 29 20 20 00 00 00 00 00 00 00 00 24 1A E2
```

All six packet lengths and checksums match AUX framing. The small response is
25 bytes (15-byte body); the big response is 34 bytes (24-byte body). Software
checksum recalculation excludes the trailing check field and zero-pads the odd
23-byte small-response header/body before summing 16-bit words.

The observed type 07 responses with body prefixes 01 11 and 01 21 demonstrate
successful small/big status retrieval. Repeated pings receive the expected
reply; subsequent status polling starts again near the end of the excerpt.
The installation's bidirectional RX/TX path is therefore operational for this
exchange, supporting the red wire's identification as PAC RX. An isolated ping
reply acknowledgement is not shown; success of the following status exchange
supports the implemented handshake. Long-term reliability is not established.

No parameter-setting command (type 06, body command 01) appears in this excerpt.
That observation alone does not establish all traffic outside the excerpt or
prove absence of any effect on Airzone regulation.

## Source-derived decoding, pending physical corroboration

Decode against the inspected upstream revision
[11b9d4fd7616b7e807d3165cca486bde584a11af](https://github.com/GrKoR/esphome_aux_ac_component/blob/11b9d4fd7616b7e807d3165cca486bde584a11af/components/aux_ac/aux_ac.h),
using packet_small_info_body_t, packet_big_info_body_t and the status parser.
Offsets below are relative to the body, starting at zero.

| Field | Bytes and calculation | Component interpretation |
| --- | --- | --- |
| Indoor temperature | Big[7]=33; Big[23]=24; 51-32+(4/10) | 19.4 °C |
| Outdoor-labelled temperature | Big[12]=29; 41-32 | 9 °C |
| Target temperature | Small[2]=57; (87 >> 3)+8; Small[14]=00 | 18 °C |
| Selected mode | Small[7]=80; mask E0 | Heating selected |
| Power flag | Small[10]=00; mask 20 | Off |
| Requested fan speed | Small[5]=60; mask E0 | Low |
| Inbound-labelled temperature | Big[9]=00; 0-32 | -32 °C |
| Outbound-labelled temperature | Big[13]=20; 32-32 | 0 °C |
| Compressor-labelled temperature | Big[14]=20; 32-32 | 0 °C |
| Inverter power | Big[16]=00 | 0 in the component's percentage field |

The reported power flag and selected mode are distinct: a stored heating mode
does not show that the machine is actively heating. Likewise, the 18 °C field
is not established to be an Airzone zone setpoint.

The upstream parser itself describes the outdoor-labelled field as an uncertain
outdoor-unit temperature, possibly an evaporator temperature. A plausible 9 °C
value alone does not prove that it measures outdoor ambient air on this PAC.
The -32 °C and zero technical temperatures may be unsupported, inactive or use
model-specific encoding; do not treat them as physical measurements yet.

## Owner-reported cross-checks

After reviewing the decoded exchange, the owner supplied these observations and
a Home Assistant screenshot. Reference readings are not demonstrated to be
precisely simultaneous or taken at the same sensor location as the PAC probes.
Only sanitized values are recorded; location and sensor identifiers are omitted.

| AUX interpretation | Owner reference | Evidence assessment |
| --- | --- | --- |
| Target 18 °C | Wired Airzone controller shows 18 °C; owner says it reflects the PAC setpoint | Corroborates the PAC target value; does not establish a separate setpoint for each zone |
| Indoor 19.4 °C | Main living zone 19.7 °C; bedroom 18.8 °C | Plausible; not proof of probe location or calibration |
| Outdoor-labelled 9 °C | Screenshot includes weather reference 7.4 °C, another sensor 7.5 °C and an outdoor-labelled equipment sensor 8.0 °C | Plausible outdoor-range reading; 1.0–1.6 °C above these references; exact probe meaning still unconfirmed |
| Heating selected | Airzone reports heating mode | Selected mode corroborated |
| AUX power flag off | Both Airzone zones report hvac_action: idle | Consistent with no active heating/cooling demand; idle alone does not independently verify the AUX on/off flag |
| Requested fan speed low | Air demand, hot-air demand and cold-air demand are off for both zones | No-demand condition corroborated; selected low speed is not independently verified and is not evidence that the fan is physically rotating |

The owner subsequently reported approximately **7 W residual electrical power**,
measured using a clamp meter. This low residual draw supports a standby/no-active-
heating interpretation alongside the idle/no-demand observations. It is not zero
consumption. Measurement timing, instrument accuracy, active-power measurement
method and circuit coverage were not supplied; no metrological accuracy or
precisely synchronized correlation with the UART excerpt is claimed. This is
owner-reported electrical evidence, separate from the AUX inverter-power field,
which is decoded by the component as a percentage rather than watts.

Other screenshot temperatures lack enough location context to identify them as
outdoor references. No screenshot or private entity identifiers are copied into
the repository. The owner considers the indoor/outdoor readings plausible and
the operating state consistent with Airzone. These checks do not yet establish
long-duration active coexistence or regulation behavior during an actual demand.

## Extended constant-state observation through 11:47:22

The owner reports continuing observation through 11:47:22, approximately
2 minutes 45 seconds after the beginning of the supplied excerpt. This extension
was supplied as a summary rather than a full raw capture. Reported observations:

- Heartbeats repeat every 3 seconds.
- Small/big status acquisition repeats every 7 seconds.
- No visible timeout, error or additional packet family appears.
- All big status (01 21) responses remain byte-for-byte identical.
- Only absolute packet offset 12 in small status (01 11) changes progressively:
  16 -> 17 -> 18 -> 19, with checksums BF2D -> BE2D -> BD2D -> BC2D.

This supports short-term stability in the observed idle state; it does not
establish lossless acquisition, absence of unlogged faults or behavior while
heating. Constant-state log monitoring is now stopped at the owner's request.
Resume during a heating cycle to compare AUX, Airzone and measured electrical
power. No additional idle-state capture is requested.

### Meaning and current use of absolute offset 12

The 8-byte header makes absolute offset 12 equal body offset 4. In the reviewed
upstream aux_ac.h, packet_small_info_body_t splits that byte into:

| Bits | Field | Source interpretation |
| --- | --- | --- |
| 0–5 | ir_timer | Six-bit counter; adjacent commented mask describes minutes since the last command |
| 6 | reserv126 | Reserved/unknown |
| 7 | target_temp_frac_bool | Legacy half-degree target-temperature indicator |

For all four observed byte values, bits 6 and 7 remain zero. Only ir_timer
changes, from decimal 22 through 25. The code names the field ir_timer, but this
excerpt does not establish which command sources reset it, exact increment
instants, or wrap/reset behavior on this PAC. The minute-counter interpretation
comes from upstream comments, not an independently measured timing correlation.

The component does not actively read or publish ir_timer. A source-wide search
finds its declaration only. The 3F minute-counter mask and the proposed reset
operation are commented out; the author explicitly says the normal Wi-Fi module
does not reset the minute counter. The whole byte is nevertheless retained with
the raw small-status packet and included in checksum calculation/verification.
Thus it is carried and integrity-checked, but not exposed as telemetry.

Bit 7 also has no active role in received target decoding at this revision:
the old half-degree formula is commented out. The current parser uses
body offset 14 (absolute offset 22), target_temp_frac_dec / 10, for the fractional
part. This counter progression therefore does not change the decoded 18 °C target.

Software verification of the supplied original small response and the three
reported byte substitutions reproduces all four checksums. Absolute offset 12
is the high byte of a checksum word, so each +1 increment adds 0100 to the sum
and subtracts 0100 from its complement: BF2D, BE2D, BD2D, BC2D.

## Next evidence

- Observe the next naturally occurring heating cycle without issuing gateway
  control commands. Compare mode, demand, AUX power and temperature evolution.
- During heating, check for checksum/timeouts, dropouts and plausible changes;
  confirm Airzone continues normal regulation over time.
- Check whether the outdoor-labelled field tracks ambient air or an exchanger
  during operation before treating its physical sensor identity as confirmed.
- Revalidate all exposed native readouts during heating; revise names or decoding
  assumptions if observations contradict the upstream interpretation.

## Native entity expansion

The owner authorized exposing all 13 native AUX readouts now and revalidating
their interpretations during changing operating conditions. The initial idle
values are observations, not a prerequisite for withholding an entity. See the
[readout inventory](../docs/development.md#native-aux-readouts) for names and limits.
Only YAML options supported by upstream are enabled; the same status packets and
7-second acquisition are used. No ir_timer decoder or entity is implemented.
The internal climate and all readouts are assigned to the PAC sub-device.

Software validation of this expansion: both shared and owner-local YAML entry
points passed `docker compose run --rm -T esphome config`. Expanded outputs
remain private in ignored logs. No compilation or OTA was performed for this
expansion; earlier compilation results refer to the earlier two-sensor build.

## Optional developer logging profile

Debug logging was separated into `packages/developer.yaml`,
which includes the normal shared model. It enables DEBUG logs, separate GPIO1
USB logging and RX/TX UART hex debugging. Native telemetry and protocol polling
remain in the shared model. The ignored owner-local entry point includes this
developer package, then overrides logging to INFO / baud_rate: 0 and removes
UART debugging for clean normal-operation logs.

Docker Compose configuration validation passed for shared, developer and local
entry points. Inspection of expanded configurations confirmed the expected log
levels, serial baud rates, developer-only UART debugger, and all 14 PAC entity
assignments (13 readouts plus internal climate). The local file remains ignored.
No compilation, OTA or hardware test was performed for this restructuring.

## Subsequent fan-only validation

The owner subsequently tested fan-only operation through Airzone. Actual fan
speed is functionally validated at the three running levels (33%, 67%, 100%)
and at stop (0%), with audible corroboration but no RPM measurement. Inverter
level, defrost and technical temperatures remained unchanged. See the
[fan-only test record](fan-only-tests.md) for all settings and limitations.

## Four additional read-only state entities

The owner authorized target temperature, selected mode, power and requested fan
speed as separate read-only entities, keeping the upstream climate internal and
without a fork. Source review confirms its public climate mode is forced to off
when the power flag is off; the selected raw mode has no public getter. A direct
climate mirror would therefore lose the stored Heating selection in the supplied
idle capture.

The project now observes existing RX bytes with the public UART debug callback
API and a small inline YAML lambda in `packages/read-only-state.yaml`. It accepts
only complete checksum-valid small status responses and applies the same four
field mappings as upstream. All four entities are publish-only and attached to
the PAC. There are no extra requests, writes or control actions. The basic
requested fan setting is separate from real fan speed and turbo/mute modifiers.
No ir_timer decoding is added. Unknown speed/mode codes are labelled Unknown;
no readings are published before a matching valid response.

Normal and clean-local profiles keep the UART observation hook with an empty
logging sequence. The developer profile adds raw logging; the local profile
continues to include it with developer_uart_logging set to false, disabling
the raw logging action while retaining silent RX observation. Removing the
entire debug block would disable the public callback API required by the readouts.
Earlier statements about removing the debugger describe the preceding profile.

Validation for this addition: shared, developer and owner-local YAML configurations
passed Docker Compose ESPHome config validation. Expanded configurations contain
18 PAC assignments (13 native readouts, four read-only additions and the internal
climate) and the RX callback. Raw logging is absent in shared, enabled by a true
condition in developer and disabled by a false condition in local. The supplied
small idle packet independently reproduces 18 °C, Heating, power off and Low
requested speed at the documented offsets. The callback was reviewed for absence
of write/control/polling calls. No C++ or firmware compilation, OTA or hardware
validation was performed for this addition; the inline lambda remains uncompiled
until the owner's next build.

## Developer overlay composition correction

The developer file was initially implemented as a standalone entry point that
included the shared model. That composition was incorrect for the requested
Aldes-style package arrangement. It is now an additive optional overlay only:
it does not include the base. The owner-local entry point explicitly includes
`dedietrich-climup-gateway.yaml` and `packages/developer.yaml`
separately, retaining clean INFO/network-only logging, developer_uart_logging
false, and silent RX observation. The base remains usable without the overlay.
Earlier standalone developer validation results describe the superseded layout;
the overlay must now be validated together with the shared model.

Validation after this correction: Docker Compose ESPHome config passed for the
shared model alone, a temporary ignored configuration composing base plus developer
without quiet overrides, and the owner's actual local configuration. Expanded
outputs confirmed a single set of 18 PAC assignments, DEBUG/115200 serial logs
only in the developer composition, INFO/network-only logs in shared/local, local
raw logging disabled and silent RX observation retained. The temporary composition
was removed; the owner local file remains ignored. No compilation or OTA occurred.

## Mute and Turbo read-only flags

Two diagnostic binary sensors, disabled by default and attached to
`pac_equipment`, now use the same checksum-validated small-status response path:
Mute is `(frame[14] & 0x80) != 0`; Turbo is `(frame[14] & 0x40) != 0`. Offset 14
is absolute and zero-based (body offset 6). These masks match upstream
AC_FANMUTE_MASK and AC_FANTURBO_MASK at the reviewed revision.

Both bits are zero in the available owner-supplied captures. This confirms only
the observed inactive bit values; hardware compatibility, active-state meaning
and effects on this PAC are unvalidated. No control entity, UART request, timer,
polling change or command is added. Neither flag is inferred from Requested or
Actual fan speed. The entities remain unknown until a valid small response and
then use the existing last-value behavior. No compilation or OTA is authorized
for this addition.

Validation for Mute/Turbo: both shared and owner-local YAML configurations passed
Docker Compose ESPHome config validation. Expanded metadata confirms diagnostic,
disabled-by-default PAC assignment for both flags (20 PAC assignments including
the internal climate). Offline checks confirm both flags are false in the retained
small-status excerpt and the masks distinguish independent active bits. These
checks do not validate physical behavior or compile the inline lambda. No new
UART request, command, compilation or OTA was performed.

## Additional big-status diagnostics: source evidence and limits

Inspected GrKoR aux_ac.h at revision
`11b9d4fd7616b7e807d3165cca486bde584a11af`, especially packet_big_info_body_t,
the big-status parser and sq_controlBigStatus. Absolute offsets are zero-based:

| Entity | Body offset | Packet offset | Source evidence and chosen decoding |
| --- | --- | --- | --- |
| Inverter reported | 2 | 10 | is_inverter bit 5, mask 20; periodic-inverter bit 2 is separate |
| Fan PWM | 6 | 14 | reserved bit 0 plus fanPWM bits 1–7; expose the entire raw byte as requested |
| Raw error code | 21 | 29 | Source names it zero15 and comments always 00; error meaning is experimental |

Fan PWM deliberately does not extract `(frame[14] >> 1) & 0x7F` and does not add
units or scaling. Raw error code remains a raw byte, without a fault table or
an assertion that zero means no error. Inverter reported is a reported bit, not
independent confirmation of hardware type or a compressor-running indicator.

The retained big response has C0/00/00 at these packet offsets, yielding false,
0 and 0 respectively in offline decoding. No functional hardware validation is
claimed. All three entities are diagnostic, disabled by default and attached to
pac_equipment. They publish only after the existing RX assembler and checksum
check accept type 07, prefix 01 21, and body length 18 or 19 hex (24/25 bytes),
matching lengths accepted by upstream. The 25-byte variant is source-supported
but has not been captured on this PAC. Existing 01 11 readbacks remain separate;
0x2C and unsupported lengths/types do not publish these new derived diagnostics.
No extra UART request, command, dependency, compilation or OTA is part of this
addition.

Validation for this addition: shared and owner-local YAML configurations passed
Docker Compose ESPHome config validation. Expanded metadata confirms all three
new entities are diagnostic, disabled by default and PAC-assigned; numeric raw
fields have no unit or device class. Offline checks verified retained 0x11/0x21
checksums and values, exercised the actual dispatch predicates for 24- and
synthetic 25-byte big bodies, checked old small-status dispatch and unsupported
type/length/subtype rejection, and detected a deliberately corrupt checksum.
Mask checks distinguish inverter bit 20 from periodic bit 04. This is arithmetic,
configuration and predicate validation, not execution or compilation of the C++
RX lambda. No new dependencies, UART queries, commands, compilation, OTA or
hardware validation were performed.
