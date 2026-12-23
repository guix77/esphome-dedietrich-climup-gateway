# Owner-reported fan-only tests through Airzone

## Provenance and scope

The owner reported tests on the De Dietrich Clim’Up installation in fan-only
operation, controlled through Airzone. The gateway observed native AUX telemetry;
no gateway control command is reported for these tests. Test date, exact flashed
revision, raw UART captures and measured fan RPM were not supplied.

These are owner-reported hardware observations. Regime changes were corroborated
audibly by the owner, not independently measured by the software agent. This
record documents observations only; no firmware change was made for it.

## Actual fan speed observations

| Condition or Airzone setting | Actual fan speed |
| --- | --- |
| Stopped | 0% |
| Ventilation activated | 33% |
| Second zone activated | Remains at 33% |
| Q-Adapt Minimum | 33% |
| Q-Adapt Silent (Silencieux) | 67% |
| Q-Adapt Standard | 67% |
| Q-Adapt Power (Puissance) | 100% |
| Q-Adapt Maximum | 100% |

The owner heard the corresponding regime changes. **Actual fan speed is
functionally validated on this installation for the three observed running
levels, 33%, 67% and 100%, and for the stopped indication, 0%.**

The component presents discrete speed codes as percentages. These observations
do not establish actual RPM, percentage of maximum RPM, airflow, electrical
power or the internal Q-Adapt algorithm. The second-zone result is limited to
the tested condition; it does not establish a general zone-count rule. Shared
readings for two Q-Adapt settings do not prove those settings are equivalent.
The results are specific to the reported fan-only tests, not heating or cooling.

## Other telemetry during these tests

| Entity | Owner-reported observation |
| --- | --- |
| Inverter level | Remains at 0% |
| Defrost | Remains inactive |
| Inbound temperature | Unchanged at -32 °C |
| Outbound temperature | Unchanged at 0 °C |
| Compressor temperature | Unchanged at 0 °C |

No new physical meaning, availability status or sensor location is assigned to
these unchanged fields. Inverter level is the AUX percentage readout, not a
measurement of electrical consumption. These tests do not validate inverter
activity, defrost behavior or technical temperature decoding during heating.

## Remaining validation

Observe a heating cycle to compare AUX, Airzone and independently measured
power. Fan-only validation is retained as a completed result; other telemetry
and behavior in other operating conditions still require observation.
