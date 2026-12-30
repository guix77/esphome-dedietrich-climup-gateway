# Changelog

## 0.2.0

- Record the owner's failed enabled-30% native limit test: TX byte 21 0x9E,
  matching ACK checksum D51F, immediate and persistent RX 0x11 byte 21 0x00.
  Remove the developer experiment's buttons, script, opt-in and specific logs;
  preserve native diagnostics and ordinary developer UART logging.
- Correct the inherited Smart Clim ECO mapping from the owner's newer
  disassembly report: byte 18 mask 0x08 is hasEco; mask 0x10 is hasElectHeat.
- Close the developer ECO experiment: the owner reports matching ACKs but no
  active ECO readback with heating selected, PAC OFF or ON. Record final disable
  and preservation of the ElectHeat bit; cooling remains untested. Remove all
  ECO buttons, script, volatile state, opt-in and specific logs while preserving
  existing diagnostics and ordinary UART debugging. No compilation or OTA as
  part of cleanup.

- Add disabled-by-default PAC diagnostics Inverter reported, raw Fan PWM and
  experimental Raw error code from existing checksum-valid 0x21 responses.
  Preserve standard polling and 0x11 decoding; hardware meanings are unvalidated.

- Add diagnostic Mute/Turbo readbacks from existing small-status byte 14 bits
  7/6, disabled by default and attached to the PAC. Both are zero in available
  captures; hardware compatibility is unvalidated. No new requests or controls.

- Keep only shared and owner-local firmware entry points; move the optional
  additive developer overlay under `packages/developer.yaml`.

- Abandon the 21 02 packet-variant investigation and remove its experimental
  button, scripts and capture code; retain normal developer logging.

- Correct the developer configuration to an additive optional package: it does
  not include the shared model; local configuration explicitly includes both.

- Record functional owner validation of derived Requested fan speed, Selected
  mode and Power during Airzone fan-only/no-demand tests; Target temperature
  entity validation remains pending.

- Clarify PAC entity icons, including a gauge for inverter level, distinct indoor
  and target thermometers, HVAC mode, display and technical readouts.

- Categorize seven daily PAC readouts as normal and fifteen as diagnostic, preserving
  the eight-enabled/fourteen-disabled defaults and PAC device assignments.

- Enable eight everyday PAC readouts by default and leave fourteen technical or
  secondary readouts disabled by default; keep the climate internal.

- Add gateway Wi-Fi RSSI as a diagnostic sensor disabled by default, and Restart
  as a normal control button; both are included in the standard base package.

- Add four read-only state entities for target temperature, selected mode, power
  and requested fan speed, preserving the selected mode while power is off.
- Decode existing RX small-status packets with an inline YAML callback; keep the
  upstream climate internal, without fork, extra polling or control commands.
- Retain silent RX observation in normal/local profiles; raw logging is optional.

- Record owner-reported fan-only tests through Airzone: Actual fan speed responds
  at 0/33/67/100%, with audible corroboration and no RPM measurement; other
  reported telemetry remains unchanged without further interpretation.

- Move DEBUG/USB logging and active UART hex debugging into the optional developer
  package; retain native telemetry in the normal INFO network-log configuration.
- Include base and developer packages separately in the owner local entry point,
  with clean-log overrides.

- Separate **De Dietrich Clim’Up** from **De Dietrich Clim’Up gateway** with
  `relation: via`; assign the AUX climate and temperature sensors to the PAC.
- Preserve automatic MAC suffixing for the gateway hostname and display name.

- Prepare bidirectional AUX telemetry using the unmodified upstream default branch.
- Enable GPIO5 TX alongside GPIO4 RX at 4800 8E1; log both directions.
- Keep climate internal, disable optimistic reporting and expose all 13 native AUX
  readouts from existing status packets; add no ir_timer decoder or control actions.
- Document the owner-reported valid AUX ping and the source-derived handshake.
- Record the owner-reported successful small/big AUX status exchange; physical
  sensor meanings, sustained reliability and Airzone coexistence remain unverified.
- Document the stable idle observation through 11:47:22 and the unexposed
  small-status minute-counter field; resume observation during heating.
- Record owner cross-checks against Airzone and temperature references, separating
  selected fan speed, physical activity and idle/no-demand observations.

## 0.1.0

- Initialize local YAML packages and pinned Docker Compose development environment.
- Add Wi-Fi, encrypted API, encrypted OTA and receive-only UART hex logging.
- Document reported hardware measurements, wiring hypotheses and AUX research.
