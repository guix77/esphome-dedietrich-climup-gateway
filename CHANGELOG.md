# Changelog

## 0.2.0

- Separate **De Dietrich Clim’Up** from **De Dietrich Clim’Up gateway** with
  `relation: via`; assign the AUX climate and temperature sensors to the PAC.
- Disable automatic MAC suffixing to keep the exact gateway display name; the
  default hostname becomes `dedietrich-climupgateway`.

- Prepare bidirectional AUX telemetry using the unmodified upstream default branch.
- Enable GPIO5 TX alongside GPIO4 RX at 4800 8E1; log both directions.
- Keep climate internal, disable optimistic reporting and expose indoor/outdoor temperatures.
- Document the owner-reported valid AUX ping and the source-derived handshake.
- Hardware acceptance and Airzone coexistence remain unverified; OTA not deployed.

## 0.1.0

- Initialize local YAML packages and pinned Docker Compose development environment.
- Add Wi-Fi, encrypted API, encrypted OTA and receive-only UART hex logging.
- Document reported hardware measurements, wiring hypotheses and AUX research.
