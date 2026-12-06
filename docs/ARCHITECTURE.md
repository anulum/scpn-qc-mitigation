<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-MITIGATION — repository foundation
-->

# Repository architecture

## Current executable tooling

**What it contains:** the repository's metadata, source-provenance, workflow, dependency-alignment, documentation, inventory and preflight controls.

**What each control does:** it inspects its fixed, declared local scope.

**What received metadata cannot do:** select another acceptance policy or grant domain authority.

Foundation qualification is in progress.

## Intended domain boundaries

| Record | Responsibility | Required evidence |
| --- | --- | --- |
| Technique | One mitigation method and the assumptions it makes | Assumptions listed with the method |
| Calibration input | The calibration a technique uses, with its supplier, epoch and bit order | Supplier, epoch and bit order |
| Mitigated estimate | A corrected value with its uncertainty and the raw value | Raw value, correction and uncertainty |
| Assumption record | Which assumptions were checked for one estimate, and how | The check of each assumption |
| Abstention | A refusal to mitigate when an assumption cannot be checked | The unchecked assumption |

## Isolation

- **Calibration identity.** A calibration from another epoch or supplier cannot be used silently.
- **Dependencies.** A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

## Planned record schemas

- `scpn_qc_mitigation.technique.v1`
- `scpn_qc_mitigation.calibration_input.v1`
- `scpn_qc_mitigation.mitigated_estimate.v1`
- `scpn_qc_mitigation.assumption_record.v1`
- `scpn_qc_mitigation.abstention.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
