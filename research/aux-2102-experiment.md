# Abandoned AUX 21 02 investigation

The owner abandoned this direction. The experimental button, one-shot queueing
logic, globals and dedicated UART capture were removed from the developer
package. Normal developer logging and the standard 21 01 polling remain unchanged.
There is no remaining action to transmit 21 02 in project YAML.

## Source observations retained

Reviewed upstream revision `11b9d4fd7616b7e807d3165cca486bde584a11af`:
[aux_ac.h](https://github.com/GrKoR/esphome_aux_ac_component/blob/11b9d4fd7616b7e807d3165cca486bde584a11af/components/aux_ac/aux_ac.h).
The normal technical-status request uses body 21 01. The meaning of the second
byte and the effect of replacing it with 02 were not established. The upstream
public sendTestPacket method queues arbitrary packets and calculates their
checksum; it does not establish semantic safety or wait for a dedicated response.
The offline checksum for the proposed 12-byte variant was 1B7D.

## Evidence boundary

Preparation reached YAML validation and offline checks. The owner reported a
C++ compilation failure caused by ambiguous empty-vector initialization; the
initializer was corrected before this approach was abandoned. No successful
21 02 exchange or hardware result was supplied, and the agent performed no
firmware upload or experimental UART transmission. No conclusion about missing
inverter data, alternative data pages or read-only behavior follows from this work.

## Later capture evidence, integrated 2026-12-30

The private December 23–30 UART attachment supplied in the owner's
[power-limitation conversation](power-limitation.md) contains one complete,
checksum-valid TX request with body `21 02`. This is later evidence beyond the
initial record above: an experimental transmission is logged, although no
dedicated response or successful retrieval of an alternative page is established.
The agent performed only offline inspection and no transmission or deployment.
The experiment remains abandoned and absent from current project YAML.
