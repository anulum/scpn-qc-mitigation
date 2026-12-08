<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-MITIGATION — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of SCPN QC Mitigation is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Calibrate.** A calibration is taken with its supplier, epoch and bit order.
2. **Check.** The technique's assumptions are checked against the calibration and the data.
3. **Mitigate.** The corrected estimate is computed with its uncertainty, beside the raw value.
4. **Abstain.** If an assumption cannot be checked, the technique abstains with the reason.

## Ownership

**This project owns** the planned SCPN QC Mitigation records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| execution results | SCPN QC HAL |
| error correction | SCPN QC QEC |
| independent verification of mitigation | Mitigation Witness |

## Interpretation

- **Raw beside corrected.** A correction is never shown without the value it corrected.
- **Abstention is a result.** An unchecked assumption ends in abstention, not a number.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
