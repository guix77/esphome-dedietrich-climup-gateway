# Remaining work

- Declare the PAC as a separate ESPHome device named **De Dietrich Clim’Up**,
  with `relation: via` through **De Dietrich Clim’Up gateway**, following the
  Aldes convention. Attach PAC entities with `device_id`; keep connectivity,
  firmware and gateway diagnostics on the main device.

- Review 0.2.0 changes and software validation before authorizing OTA deployment.
- Validate ping reply acceptance and small/big AUX status responses on hardware.
- Check temperature plausibility and Airzone operation during active telemetry.
- Confirm the red wire is PAC RX through a successful bidirectional exchange.

See [research](research/README.md) for evidence and open questions.
