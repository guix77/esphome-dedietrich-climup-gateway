# Agent guidelines

- Keep firmware YAML-only and strictly passive in 0.1.0: GPIO4 RX only, no PAC TX pin, UART writes, polling, AUX component or custom C++.
- Version 0.2.0 uses the unmodified upstream AUX component from its default branch: GPIO4 RX, GPIO5 TX, 4800 8E1. Keep climate internal, expose telemetry only, and add no setting commands or control automations. Preserve Airzone; do not change its wiring or regulation.
- Prepare and validate firmware before deployment. OTA deployment requires explicit authorization; all subsequent updates and logs use Docker Compose over the network.
- Use the repository Docker Compose ESPHome CLI for validation, compilation, OTA and network logs. Host esptool is allowed for initial USB flashing only.
- Validate both YAML entry points after shared changes, but do not compile the owner’s local YAML; the owner handles that compilation.
- Keep the main ESPHome device named **De Dietrich Clim’Up gateway** and the separate PAC device named **De Dietrich Clim’Up**, with `relation: via`. Keep automatic MAC suffixing enabled; do not disable it to adjust display names. Assign every PAC entity (including nested AUX sensors) to `device_id: pac_equipment`; keep firmware, connectivity and gateway diagnostics on the main device.
- Keep DEBUG logging, USB serial logs and active UART hex debugging in optional `packages/developer.yaml`. The developer file is an additive optional package and must not include or replace the shared model. The owner’s local YAML must include both the shared model and that developer package, with local overrides for clean INFO network logs and a silent RX observer. Do not remove the RX observation hook needed by the read-only state entities. Preserve all native telemetry in the normal shared configuration.
- Put all experiments in `packages/developer.yaml`. Never create a separate package for an experiment. Experimental actions must remain manual and opt-in, with no automatic activation at startup or automatic resending.
- Keep changes focused. No website, CI, component fork or speculative abstractions.
- Write documentation, code, comments and logs in English.
- Maintain both YAML entry points: dedietrich-climup-gateway.yaml is the shared model; ignored dedietrich-climup-gateway.local.yaml includes it and is the configuration used for the owner's device. Preserve local overrides and validate both after shared changes. Never commit the local file.
- Keep credentials in ignored secrets.yaml and personal overrides in ignored *.local.yaml. Never print or commit secrets or private captures.
- README.md introduces the project; docs/ describes current usage; research/ owns evidence, sources, hypotheses and protocol observations; TODO.md contains only remaining actions; CHANGELOG.md records release changes.
- Distinguish user-reported measurements, source-confirmed facts, hypotheses, software validation and hardware validation. Compilation does not prove PAC compatibility.
- Retain only minimal sanitized protocol excerpts with provenance in research/ when evidence is available. Keep raw captures private in captures/.
- Run proportionate checks after changes. Keep VERSION and ESPHome project.version aligned.
- Do not post external messages without explicit authorization.
