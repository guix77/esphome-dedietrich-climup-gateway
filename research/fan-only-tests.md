# Owner-reported fan-only tests through Airzone

Later owner-operated MUTE/TURBO and heating/SLEEP experiments, along with
December 23–30 capture analysis, are recorded in the
[power-limitation follow-up](power-limitation.md). They supplement the historical
fan-only evidence below and do not change the shared firmware's telemetry scope.

## Provenance and scope

The owner reported tests on the De Dietrich Clim’Up installation in fan-only
operation, controlled through Airzone, followed by heating mode with no demand.
The owner also reported the new derived read-only entity states. The gateway
observed AUX telemetry;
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

## Derived read-only entity observations

The owner subsequently supplied these observations for Requested fan speed,
Selected mode and Power. The controls remained Airzone-side; no gateway control
command or firmware change was made as part of documenting these results.

| Operating condition | Selected mode | Power |
| --- | --- | --- |
| Ventilation active | Fan only | ON |
| Switch to heating with no demand | Heating | OFF |

| Airzone Q-Adapt setting or transition | Requested fan speed | Actual fan speed |
| --- | --- | --- |
| Minimum | Low | 33% |
| Silent (Silencieux) | Medium | 67% |
| Standard | Medium | 67% |
| Power (Puissance) | High | 100% |
| Maximum | High | 100% |
| Return to Minimum | Low | Not separately reported for this return transition |

**Requested fan speed, Selected mode and Power are functionally validated for
these reported conditions and transitions.** The fan observations corroborate
the basic Low/Medium/High mapping against the three running levels. Selected
mode changes from Fan only to Heating while Power changes from ON to OFF,
confirming that the derived selected mode remains visible when power is off.
This does not validate all possible mode codes or heating under actual demand.
Power is the AUX on/off field, not a direct measurement of compressor activity
or electrical consumption. No actual RPM were measured.

**Target temperature remains to be tested as a derived entity.** The earlier
18 °C raw-packet interpretation was corroborated against the wired Airzone
controller, but that is distinct from functional validation of the newly added
Target temperature entity and its updates.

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
power. Test the derived Target temperature entity and its updates. Fan-only
validation of actual/requested speed, selected mode and power is retained as a
completed result within the reported conditions; other telemetry
and behavior in other operating conditions still require observation.
