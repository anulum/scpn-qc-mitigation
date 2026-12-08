<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-MITIGATION — repository foundation
-->

<p align="center">
  <img src="docs/assets/scpn_qc_mitigation_header.png" width="1280" alt="SCPN QC Mitigation — calibration connects raw observations to corrected estimates and their uncertainty">
</p>

# SCPN QC Mitigation

[![Repository correctness](https://github.com/anulum/scpn-qc-mitigation/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-qc-mitigation/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24981624.svg)](https://doi.org/10.5281/zenodo.24981624)

SCPN QC Mitigation is being built as the error-mitigation library of the SCPN quantum computing repositories: methods that estimate and reduce measurement and execution error, each with its explicit assumptions and uncertainty. It covers:

- the taxonomy of mitigation techniques and the assumptions each one makes;
- calibration inputs with their supplier, epoch and bit order;
- mitigated estimates reported with their uncertainty and the raw value beside them;
- explicit abstention when an assumption cannot be checked.

SCPN QC Mitigation is part of the **SCPN Quantum Computing Systems** group (SCPN-QUANTUM-COMPUTING-SYSTEMS). The [group and project map](https://github.com/anulum/scpn-quantum-control/blob/main/docs/ecosystem.md) shows the group's repositories, their dependencies and where this repository sits.

**What this checkout holds:** repository validation tooling and documentation only. Full foundation qualification is in progress.

There is no mitigate or calibrate command, no registered record format, and no mitigated estimate or calibration.

**What does not exist yet:**

- a mitigation technique or its CI;
- a calibration input or mitigated estimate;
- an abstention record;
- a registered record schema;
- any source moved from SCPN Quantum Control.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Technique | One mitigation method and the assumptions it makes |
| Calibration input | The calibration a technique uses, with its supplier, epoch and bit order |
| Mitigated estimate | A corrected value with its uncertainty and the raw value |
| Assumption record | Which assumptions were checked for one estimate, and how |
| Abstention | A refusal to mitigate when an assumption cannot be checked |

**Static imports:** only SCPN QC Core and SCPN QC HAL, for primitives and execution results. A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

**Records read without importing their code:**

| Source | Records consumed |
|---|---|
| SCPN Quantum Control releases | existing mitigated estimates at a pinned release, by digest, for parity checks |

**Downstream:** experimenters on noisy devices and SCPN QC Bench read its estimates; Mitigation Witness checks them independently.

**Explicit non-claims and operating boundaries:**

- A missing calibration supplier or a swapped bit order leads to refusal or abstention, never to a silent correction.
- Every mitigated estimate is reported beside its raw value and uncertainty.
- Mitigation is not error correction and is not presented as such.
- Source moves here from SCPN Quantum Control only through a reviewed, history-preserving extraction with a written rollback plan.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every technique will be compared on untouched measurements, failures included, for bias and uncertainty, and every estimate will carry the calibration it used and the assumptions that were checked.

None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

Every release's source archive is deposited on Zenodo under the concept DOI [10.5281/zenodo.24981624](https://doi.org/10.5281/zenodo.24981624), which resolves to the newest version.

**Not claimed:**

- a hosted service or a released package;
- a public CI status;
- a mitigated estimate, a calibration or an abstention.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-12-02. Requests for permission: contact the
rightsholder through the contact listed in this repository.
