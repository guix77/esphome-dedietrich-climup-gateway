# Power limitation: December 2026 evidence and research leads

## Provenance and evidence levels

Source: the owner's private ChatGPT conversation
[Bridage de la PAC](https://chatgpt.com/c/6b2d1814-09e4-83eb-bacd-1cd87aca32d8),
read through the desktop app's `read_thread` tool on 2026-12-30, including older
turns and attachment references. This record distinguishes owner reports, prior
assistant analysis, offline verification here, and unverified research leads.

The two private attachments were available for limited offline checks. These
compressed-file SHA-256 fingerprints identify the evidence without retaining raw
logs, private entity names, addresses, credentials or board serial numbers:

| Attachment | SHA-256 |
| --- | --- |
| `climup-20261223-153248.log.gz` | `20c55504c4fef91452ebf090172c235f183aca2ae0642558e3d17e1ef8683403` |
| `history.csv.gz` | `3b6a9041bd4b7d76a05a72d039fffded92adab44b712c293aac82653510b85ad` |

The reported capture period is December 23–30, 2026. Exact flashed revisions and
power-meter accuracy were not established. Historical setting commands document
the owner's experiments; they are not features or authorization to add controls
to the shared telemetry-only firmware. No live PAC access was performed here.

## UART inventory independently checked offline

A line-by-line scan extracted RX/TX hexadecimal UART records, required the AUX
length `10 + header[6]`, and verified the trailing two-byte one's-complement
checksum over big-endian words, padding an odd final byte with zero and folding
the carry as in the repository RX observer.

There are 710,270 matching UART lines: 144 fail the complete-frame length check,
one complete frame fails the checksum, and 710,125 pass both checks. The earlier
analysis reported 710,126 frames with valid checksums. The one-frame discrepancy
must not be silently promoted to a verified result. This scan does not reassemble
split log lines or establish lossless capture.

| Direction | Header type | Body prefix | Checksum-valid frames |
| --- | --- | --- | ---: |
| RX | `01` | Empty heartbeat | 176,935 |
| RX | `07` | `01 11` small status | 88,833 |
| RX | `07` | `01 21` big status | 89,218 |
| RX | `07` | `01 2C` additional status | 526 |
| RX | `07` | `01 01` command acknowledgement | 17 |
| TX | `01` | `1C 27` heartbeat reply | 176,911 |
| TX | `06` | `11 01` small-status request | 88,844 |
| TX | `06` | `21 01` big-status request | 88,823 |
| TX | `06` | `01 01` setting command | 17 |
| TX | `06` | `21 02` experimental request | 1 |

The prior analysis describes `0x2C` as unsolicited status approximately every
20 minutes, with the same useful fields as `0x21`. Its presence is independently
confirmed here; timing, unsolicited origin and full payload equivalence were not
reproduced. Current derived big-status entities accept `01 21`, not `01 2C`.

Across all 89,744 complete RX big-status/`0x2C` frames of 34 bytes, the following
absolute, zero-based packet offsets are constant:

| Offset | Raw value | Interpretation and limit |
| --- | --- | --- |
| 10 | `C0` | Inverter bit `20` clear; not proof of non-inverter hardware |
| 14 | `00` | Raw fan PWM field |
| 17 | `00` | Upstream inbound-labelled temperature decodes to −32 °C |
| 21–22 | `20 20` | Outbound/compressor-labelled temperatures decode to 0 °C |
| 24 | `00` | Upstream inverter-level field; not electrical watts |
| 25–27 | `00 00 00` | Additional raw technical bytes |
| 29 | `00` | Raw diagnostic byte; zero is not a validated absence-of-fault code |

All 88,833 RX small-status frames have `00` at absolute offset 21: limitation
enable and value are both zero. Constant unsupported-looking fields must not be
treated as physical temperatures or compressor inactivity. The conversation
includes owner-reported heating while these fields remain zero.

The prior analysis reports resets of the small-status hour/minute counter during
ESPHome commands, despite upstream's comment about normal Wi-Fi commands not
resetting minutes. This was not independently checked here. A reset is not yet a
reliable way to attribute an event to Airzone, IR or the gateway.

One `21 02` TX record supplements the
[abandoned experiment record](aux-2102-experiment.md). It does not identify a
dedicated response, prove a successful experiment or justify adding the request.

## Owner experiments: MUTE, TURBO and SLEEP

The owner reports MUTE giving the same physical fan regime as LOW, and TURBO the
same as HIGH; corresponding diagnostic flags change to ON when selected. This
is functional observation without RPM or airflow measurement. It does not make
Q-Adapt Silent equivalent to AUX MUTE: the earlier
[Airzone fan-only tests](fan-only-tests.md) map Silent to Medium.

The prior analysis reports 17 acknowledged setting commands and confirms SLEEP
through small-status packet offset 15 changing `80` to `84` (mask `04`), with
target 20 °C and LOW ventilation unchanged. MUTE uses offset 14 mask `80`, TURBO
offset 14 mask `40`. Readback demonstrates protocol acceptance, not an effect on
compressor power or long-term coexistence with Airzone.

The later power-correlation analysis gives this December 24 sequence:

| Event | Reported time |
| --- | --- |
| MUTE enabled | 16:45:30 |
| MUTE disabled | 16:47:20 |
| SLEEP enabled | 16:47:46 |
| Peak electrical power during SLEEP | 2,527 W |
| SLEEP disabled | 16:49:27 |

Earlier UART discussion places SLEEP activation at **15:47:46**, one hour earlier.
A UTC/local-time difference is possible but unestablished. Reconcile these times
before using exact event alignment as evidence.

The owner directly reported approximately 1.9 kW after activating MUTE; the
assistant subsequently reported 2,147 W. The correlated analysis says neither
MUTE nor SLEEP interrupted the startup rise. This does not demonstrate an
immediate low-power cap. The short trials do not exclude a delayed SLEEP effect
or quantify a smaller effect against a matched control cycle. No supported
40–50% compressor cap follows from these tests.

The conversation reports TX limitation byte `1E` during setting commands, with
the enable bit clear, followed by RX `00`. That is **not an enabled 30% limit
test**. This per-command observation was not independently reproduced here.

## Manual enabled 30% limit test (owner-reported)

Provenance: the owner's direct report in this development session, after running
the temporary developer-only test. No raw capture was supplied for independent
verification of this result. The minimal reported protocol observations are:

| Step | Reported observation |
| --- | --- |
| TX setting command 0x01 | Absolute zero-based byte 21 = `9E`: 30%, enabled |
| RX command acknowledgement | Matches the transmitted command checksum `D51F` |
| RX small status 0x11 | Absolute byte 21 = `00`, immediately and persistently |

Unlike the earlier `1E` writes, this test did request an enabled limit. The
matching ACK indicates acknowledgement of the command, but the subsequent
readback does not confirm an active limitation. The owner reports the test as
failed. This does not establish that every native limiting mechanism is
unsupported, or whether the field was ignored, rejected or immediately reset.
No electrical power trace or numerical effect was supplied with this result;
do not infer an electrical cap or a measured absence of effect from ACK alone.

The developer-only buttons, command script, opt-in and specific TX/ACK/readback
logs have been removed from the source and local configuration. Existing native
power-limit diagnostics and other telemetry remain unchanged. Source removal
does not update the running firmware; no compilation or OTA accompanied cleanup.

## Manual ECO test (owner-reported)

Provenance: the owner's direct closure report in this development session after
running the temporary developer ECO test. No raw capture or binary disassembly
was supplied here for independent verification. Retain the following distinction
between the reported software finding and the reported hardware observations.

The newer disassembly of Baxi Smart Clim 2.0.8's `libBLAuxParse.so` confirms ECO
mapping in both directions, according to the owner: `parseAuxInfo()` reads
`hasEco`, `controlAux()` and `controlAuxBySub()` write it, and `AuxInfo_frame()`
encodes it at absolute zero-based byte 18 with mask `0x08` (bit 3).
`hasElectHeat` uses mask `0x10` (bit 4) at that same byte. This corrects the older
inherited ECO mask `0x10` claim. Software confirmation is owner-reported; it does
not establish support by this PAC in every operating mode.

All TX/RX values below refer to absolute byte 18: TX setting command `0x01`, RX
small-status response `0x11`. ACK values identify the echoed command checksum.

| Test condition / action | TX byte 18 | Matching ACK checksum | RX byte 18 |
| --- | --- | --- | --- |
| Heating selected, PAC OFF: enable ECO | `08` | `BEBD` | `00` |
| Heating selected, PAC ON: enable ECO | `28` | `93BD` | `20` |
| Final explicit disable | `20` | `9ABD` | `20` |

The owner reports that the ElectHeat bit was preserved throughout all tests;
mask `0x10` is clear in every listed TX/RX value. Power mask `0x20` distinguishes
the OFF and ON observations. Both enable attempts transmit ECO mask `0x08` set,
but it is clear in the subsequent RX values. Final disable was acknowledged and
read back with ECO clear.

Conclusion: the PAC reported no ECO activation with heating selected, whether
powered OFF or ON. Matching ACKs alone do not demonstrate activation. Cooling
operation was not tested; do not extend this conclusion to cooling. No numerical
electrical effect is established by these protocol observations.

The ECO buttons, script, volatile globals, opt-in and specific TX/ACK/RX logs
have been removed from `packages/developer.yaml`; its local opt-in was also
removed. Existing diagnostics, the shared RX observer and ordinary developer
UART debugging are unchanged. Cleanup included YAML validation only, with no
compilation or OTA; it does not change the firmware already running.

## Electrical power and regulation: prior analysis, not reproduced here

The power attachment contains 134,485 data rows: 134,481 numeric states and four
non-numeric states. Numeric values span 0–2,675.19. The prior analysis reports
using 123,886 power measurements; filtering, deduplication and time-window rules
are unavailable. The row-count difference is unresolved. The following cycle
statistics are retained as reported results, not independently recalculated.

### Startup and small target error

For 19 heating cycles longer than 20 minutes, the prior analysis reports:

- All cross 1,000 W between 4 min 40 s and 4 min 55 s after inferred compressor
  start; median crossing 4 min 50 s.
- 18 of 19 cross 1,500 W around minute five; median crossing 5 min 10 s.
- Median electrical power: 318 W at minute 0, 496 W at minute 1, 700 W at minute 3,
  867 W at minute 4, 1,705 W at minute 5 and 2,124 W at minute 7.
- Power generally settles towards 1.1–1.4 kW after the initial peak.

A programmed startup ramp is a hypothesis consistent with repeatability, not
proof obtained from firmware or a compressor-frequency measurement.

At a reported PAC target of 16 °C and return-air reading of 15.5 °C:

| Start, December 2026 | Reported peak |
| --- | ---: |
| 26, 03:09 | 2,311 W |
| 26, 08:58 | 2,279 W |
| 27, 10:03 | 2,272 W |
| 28, 05:47 | 2,153 W |
| 29, 04:48 | 2,159 W |
| 30, 08:33 | 2,226 W |

This weakens the assumption that a small target/return-air gap alone prevents
the startup peak; it does not isolate outdoor temperature or other control inputs.

The UART-only analysis reports indoor-fan start at target minus 0.5 °C on ten
cycles, sometimes hours after AUX Power became ON. With a larger target gap,
fan start reportedly follows after 90–100 seconds. This suggests an internal
thermostat in addition to Airzone demand, but fan start is not compressor start
and the data do not isolate the controllers' respective decisions.

### Low-power modulation and indirect activity indicators

On December 30, after approximately 23 minutes of operation, a target change from
20 to 19 °C reportedly accompanied minute-average powers of 735, 691 and 683 W
at 15:15–15:17, returning to 1,236 W at 15:19. The prior analysis identifies this
as its longest continuous interval below 800 W after excluding each cycle's first
15 minutes, approximately three minutes. Sustained operation near 680 W and
causation from the target change alone are not demonstrated.

Reported median powers are 6.6 W with AUX Power OFF/fan stopped, 7.4 W with AUX
Power ON/fan stopped, and 1,286 W with AUX Power ON/normal fan operation. These
are sample summaries, not a classifier: the same analysis places significant
compressor consumption 60–80 seconds before indoor-fan start. No reliable defrost
signature was established. Power, selected mode and fan speed individually are
not direct compressor-running indicators.

## Source-confirmed upstream behavior

The local upstream checkout is revision
[`11b9d4fd7616b7e807d3165cca486bde584a11af`](https://github.com/GrKoR/esphome_aux_ac_component/blob/11b9d4fd7616b7e807d3165cca486bde584a11af/components/aux_ac/aux_ac.h).
The following details were independently inspected for this integration:

- Small-status body offset 13, packet offset 21, holds limitation value bits
  `7F` and enable bit `80`. Upstream normalizes its setting range to 30–100%.
  This protocol percentage is not calibrated electrical watts or compressor
  frequency on this PAC.
- Public power-limitation sequences return without queuing a command when
  `_is_inverter` is false. Big-status bit 5 supplies that classification. A clear
  bit explains a software restriction, not whether PAC firmware accepts a limit.
- In the non-inverter action branch, upstream uses ambient minus inbound
  temperature. With an ordinary running fan, delta above 2 °C gives COOLING,
  below −2 °C HEATING, otherwise FAN. OFF, idle and drying have additional
  fan/power conditions. An unusable inbound reading of −32 °C can explain the
  owner-reported `hvac_action: cooling` with heating selected; it is not evidence
  of physical cooling. Selected mode remains distinct from activity.

The shared component stays unmodified and its climate internal. These findings
do not implement a replacement action calculation or bypass the inverter guard.

## Application, controller and firmware leads

The following are inherited research results, not fresh source/binary verification.

In this session the owner reports newer disassembly of Baxi Smart Clim 2.0.8's
`libBLAuxParse.so`: `parseAuxInfo()` reads `hasEco`, `controlAux()` and
`controlAuxBySub()` write it, and `AuxInfo_frame()` encodes it at absolute byte 18
with mask `0x08` (bit 3). Mask `0x10` instead represents `hasElectHeat` and must
remain unchanged in an ECO experiment. This supersedes the earlier inherited
ECO mask `0x10` claim. No binary or disassembly excerpt was inspected here;
this is an owner-reported software finding, not ECO hardware validation.

| Lead | Reported finding | Evidence boundary |
| --- | --- | --- |
| Smart Clim 2.0.8, `com.broadlink.baxi` | `libBLAuxParse.so` maps `charge`/`charge_percent` to offset 21, masks `80`/`7F`; newer owner-reported disassembly maps `hasEco` to offset 18 mask `08`, and `hasElectHeat` to mask `10` | Offset 21 agrees with inspected upstream; binary disassembly not reproduced here; the earlier ECO mask `10` claim is superseded |
| Smart Clim compressor fields | `compressorFQ`, `compressorElectricity`, `compressorVoltage`, `outDoorExpansionValve` mapped to offsets 24–27 of extended status | Raw bytes verified zero here; units and binary mapping remain inherited claims |
| Smart Clim call sites | No direct Java references found for `charge`, `charge_percent`, `parseAcComInfo` or energy methods | SDK declaration does not establish UI use; indirect calls not excluded |
| Separate energy protocol | SDK contains an `A5 A5 5A 5A` protocol distinct from AUX `BB` framing | No compatibility or successful exchange established; not a new polling request |
| AC Freedom 3.5.0 | Nine of 13 hardware profiles expose `pwrlimitswitch`, `pwrlimit` (1–100, step 1), and separate `ecomode` | Profiles labelled AUX wall units; no demonstrated mapping to this gainable |
| AC Freedom device scripts | No decoded device-script result obtained | No new UART mapping or PAC compatibility follows |
| XK-06 | `Energy Consumption Limit` reportedly offers 30–100%; V13 dated 2022-12-12 mentioned | No binary, compatible controller test or working limit on this installation |
| XK-04 / De Dietrich 7768215 | ECO reported in controller documentation; owner has original controller | Heating support and compressor cap unproven; no reconnection here |
| DISPLAY | Owner confirmed seven pins after an earlier six-pin assumption | Pinout, voltage/interface and protocol unknown; IR/direct logic is a hypothesis |
| Indoor/outdoor link | RS485 investigation discussed | Owner explicitly declined intervention; no sniffing or wiring change authorized |

The board-label discussion identifies AUX part `11222541000049`, PCB
`FG1-DC-R5F100LE-V2.2`, and label `DYTY-R-DC02-E1(SY)`, with `X03` and `181230`.
The latter is interpreted as a possible 2018-12-30 manufacturing date. These are
conversation/photo-derived identifiers; the label is not independently proven to
be an exact firmware version. A QR code was interpreted as production traceability,
not a download URL; its full unique identifier is omitted.

Ballu BLC_D-18/24/36/48/60HN1 spare-board listings reportedly share part
`11222541000049`. E2/E3 and `SX-FGJ-DC-R5F100LE-V5` references are related search
leads, not interchangeable hardware or firmware. No usable matching firmware
binary was obtained. Specialized-programmer claims did not establish safe,
complete extraction from this board; no extraction was performed here.

AUX Service's `adpapi.aux-global.com` reportedly returned HTTP 401; AC Freedom's
consumer firmware API reportedly returned an expired-session response. Neither
establishes access to indoor/outdoor MCU or XK-06 firmware rather than Wi-Fi
module updates. The owner declined contacting vendors; no external message is
authorized by these leads.

Public references retained from the conversation for later verification:

- [GrKoR AUX protocol documentation](https://github.com/GrKoR/AUX_HVAC_Protocol).
- [AUX LCAC 2017 manual](https://mir-klimata.info/wp-content/uploads/2022/11/AUX_LCAC_Inverter_Technical__manual_2017-03-22.pdf):
  reported SLEEP behavior changes heating target over hours, without a documented
  compressor-frequency cap.
- [AUX LCAC R32 2020 manual](https://aux.com.ro/wp-content/uploads/2022/05/AUX_Brand_Technical_Service_Manual_2.2_LCAC_EU_DCI_Series_T1_R32_2020.pdf):
  XK-04, ECO, IR and board-family documentation leads.
- [AUX LCAC R32 2023 manual](https://aux-air.ru/erc/2023/09/12/1c41fdbc121ec3baacced6b54ce605e92e9f226e.pdf):
  ALMD/ALCO DISPLAY diagrams, with model-specific connector differences.
- [De Dietrich Clim'Up technical leaflet](https://www.dedietrich-heating.com/index.php/content/download/278604/4811588/version/2/file/Technical%2Bleaflet%2BCLIM%2BUP.pdf):
  reported wired-controller ECO feature.
- [Ballu spare-board listing](https://airflower.ru/catalog/plata_upravleniya_blc_d_18_24_36_48_60hn1_11222541000049/):
  part-reference lead only; historical price/stock are not current facts.

## Current conclusion and unresolved evidence

No working native power cap has been demonstrated on this installation. The
reported startup pattern and short low-power interval are useful evidence for
future analysis, not a validated control strategy. Artificial short cycling is
not a research conclusion or an automation to implement.

Reproduction needs power-data selection rules, timestamp/timezone alignment,
cycle-start definition and matched comparisons for mode effects. Controller and
firmware leads still require exact-model compatibility evidence. No YAML,
component, control automation, compilation, OTA, network log session or wiring
change was made for this documentation integration.
