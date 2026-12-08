<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-MITIGATION — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- raw measurement results;
- calibration data and its supplier;
- technique settings.

They grant no authority to:

- use a calibration from another epoch;
- hide the raw value;
- present mitigation as error correction.

**Comments and embedded text are data.** Notes and comments arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Restricted domain data, target data and secret-bearing material never enter this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| A swapped bit order in the calibration | Bit order is part of the calibration record; a mismatch is refused |
| A missing calibration supplier | The technique refuses or abstains explicitly |
| Bias hidden by reporting only successful runs | Comparisons include failures on untouched measurements |

## Residuals named, not removed

- **Model error.** A technique is only as good as its noise assumptions; the assumptions are reported, not removed.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
