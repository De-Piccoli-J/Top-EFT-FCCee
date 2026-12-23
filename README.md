# Top-EFT-FCCee — Covariance Matrices

This repository provides the EFT covariance matrices used in the FCC-ee top-quark pair production study to combine constraints across datasets/projections, stored in JSON format with explicit coefficient ordering (`coeffs`).

## Contents & Bases

The matrices are organized across two coefficient bases (with the Wilson coefficients listed verbatim as `coeffs` keys in the JSON files, without additional operator definitions in this repository):

1. **FCC-ee study basis (10 coefficients)** — `COV-FCC-ee-GEN` and `COV-FCC-ee-RECO`
   * `coeffs`: `cpQM`, `cpt`, `ctW`, `ctZ`, `ctWI`, `ctZI`, `cQlM1`, `cQe1`, `ctl1`, `cte1`
   * Includes both the **GEN-level** (`COV-FCC-ee-GEN`) and **RECO-level** (`COV-FCC-ee-RECO`) covariance matrices from our study.

2. **Reference / HL-LHC projection basis (9 coefficients)** — `COV-SMEFIT` and `COV-IFICS`
   * `coeffs`: `cQe1`, `cte1`, `ctl1`, `cQlM1`, `cpt`, `cpQM`, `cpQ3`, `ctW`, `ctZ`
   * Both baseline projection matrices share this 9-coefficient basis, including `cpQ3` and omitting `ctWI` and `ctZI`.

* Always read the `coeffs` array alongside each matrix before inverting, diagonalizing, or marginalizing, since the basis ordering differs between the two sets.

## Regularization Notes

### `COV-SMEFIT`
In `COV-SMEFIT`, `cte1` and `ctl1` are absent from the original fit/constraint set. To regularize the matrix while keeping the coefficient ordering aligned with the 9-parameter basis, very loose diagonal entries (`1e6`, with zero off-diagonal couplings) are placed on `cte1` and `ctl1`.

* Treat those diagonal entries purely as numerical/regularization placeholders, **not** as physical constraints or meaningful uncertainties on `cte1` and `ctl1`.

### `COV-IFICS`
`COV-IFICS` was reconstructed from the published correlation matrix. Due to limited numerical precision in the source entries, the resulting covariance matrix exhibited small negative eigenvalues. It was regularized to be positive-definite by replacing the negative eigenvalues with their **absolute values**; replacing them with very small positive values instead yields very similar results.

## JSON Schema

Each JSON file/entry follows:

```json
{
  "coeffs": ["..."],
  "<MATRIX_NAME>": [[...]]
}
