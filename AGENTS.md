# Agent guidelines

- Keep firmware YAML-only and strictly passive in 0.1.0: GPIO4 RX only, no PAC TX pin, UART writes, polling, AUX component or custom C++.
- Keep GPIO5 unused (red wire remains physically connected through the level shifter). Preserve Airzone; do not change its wiring or regulation.
- Use the repository Docker Compose ESPHome CLI for validation, compilation, OTA and network logs. Host esptool is allowed for initial USB flashing only.
- Keep changes focused. No website, CI, component fork or speculative abstractions.
- Write documentation, code, comments and logs in English.
- Maintain both YAML entry points: dedietrich-climup-gateway.yaml is the shared model; ignored dedietrich-climup-gateway.local.yaml includes it and is the configuration used for the owner's device. Preserve local overrides and validate both after shared changes. Never commit the local file.
- Keep credentials in ignored secrets.yaml and personal overrides in ignored *.local.yaml. Never print or commit secrets or private captures.
- README.md introduces the project; docs/ describes current usage; research/ owns evidence, sources, hypotheses and protocol observations; TODO.md contains only remaining actions; CHANGELOG.md records release changes.
- Distinguish user-reported measurements, source-confirmed facts, hypotheses, software validation and hardware validation. Compilation does not prove PAC compatibility.
- Retain only minimal sanitized protocol excerpts with provenance in research/ when evidence is available. Keep raw captures private in captures/.
- Run proportionate checks after changes. Keep VERSION and ESPHome project.version aligned.
- Do not post external messages without explicit authorization.
