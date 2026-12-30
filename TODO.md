# Remaining work

- Review the manual developer ECO test approach using byte 18 mask 0x08,
  preserving mask 0x10 and all other settings, before implementation.
- Test the derived Target temperature entity and its updates against Airzone.
- Validate Mute/Turbo hardware behavior if their active states are observed.
- Correlate Inverter reported, raw Fan PWM and experimental Raw error code during
  normal operation; do not infer physical meanings from their initial zero values.
- Verify sustained Airzone regulation during active telemetry, including a naturally
  occurring heating cycle; compare AUX power, demands and temperature evolution.
- Revalidate native AUX readouts during heating, including technical temperature meanings.
- Resume log observation during a heating cycle; check timeouts, checksum errors
  and UART dropouts under changing operating conditions.
- Confirm the exact flashed revision before finalizing the 0.2.0 release record.
- Test cooling telemetry in summer.

See [research](research/README.md) for evidence and open questions.
