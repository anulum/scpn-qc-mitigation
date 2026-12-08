<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-MITIGATION — repository foundation
-->

# Decision: keep error mitigation and its assumptions in SCPN QC Mitigation

## Context

Mitigated values are easy to overstate: a correction applied with the wrong calibration or bit order looks like an improvement. Keeping the techniques together with their assumptions and calibration identity makes each correction checkable and lets the method abstain when it should.

## Decision

**What SCPN QC Mitigation owns:**

- technique;
- calibration input;
- mitigated estimate;
- assumption record;
- abstention.

**What it imports:** only SCPN QC Core and SCPN QC HAL, for primitives and execution results.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| execution results | SCPN QC HAL |
| error correction | SCPN QC QEC |
| independent verification of mitigation | Mitigation Witness |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, checks or records.

**Architectural consequences:**

- Every estimate records its calibration and checked assumptions.
- Independent verification lives in Mitigation Witness, not here.
- A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.
