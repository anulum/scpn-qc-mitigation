<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-MITIGATION — repository construction preview
-->
# Architecture

Methods for estimating and reducing measurement and execution error, with explicit assumptions and uncertainty.

Source layout: `src/scpn_qc_mitigation`. Planned direct package dependencies: SCPN-QC-CORE, SCPN-QC-HAL.

Consume raw counts and independently fitted calibration. Return raw and corrected estimates, uncertainty, cost and calibration identity together.

See [boundary decision](docs/adr/0001-repository-boundary.md).
