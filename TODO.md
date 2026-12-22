# Remaining work

- Declare the PAC as a separate ESPHome device named **De Dietrich Clim’Up**,
  with `relation: via` through **De Dietrich Clim’Up gateway**, following the
  Aldes convention. Attach PAC entities with `device_id`; keep connectivity,
  firmware and gateway diagnostics on the main device.

- Capture the PAC output passively and verify baud rate, parity and signal identity.
- Compare sanitized captures with AUX framing before considering component reuse.
- Verify that Airzone operation remains unaffected during passive capture.

See [research](research/README.md) for evidence and open questions.
