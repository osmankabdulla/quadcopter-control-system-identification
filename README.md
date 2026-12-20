# Quadcopter Controller Forensics and System Identification

Recovered linear feedback gains from logged states and fit revised dynamics by least squares.

## Approach
- Reconstructed an LQR controller using a discrete Riccati equation.
- Estimated actual feedback gains from state-action logs.
- Fit state-transition matrices from next-state observations.

## Recorded results
- Recorded logged-action fit RMSE ≈ 1.98×10⁻¹⁶; design matrix rank 4.

## Limitations
Near-zero fit reflects simulated data, not real-world flight-control validation.

## Files and reproduction
- [.gitignore](.gitignore)
- [README.md](README.md)
- [controller_identification.ipynb](controller_identification.ipynb)
- [requirements.txt](requirements.txt)

Install dependencies into an isolated Python environment:

    python -m pip install -r requirements.txt
    python -m pip install jupyterlab
    jupyter lab


Supply model-A.tsv, model-B.tsv, cost-Q.tsv, cost-R.tsv, qc-log.tsv and qc-train.tsv from DX704 project 7.

## Provenance and disclosure
Boston University M.S. Data Science coursework. Portfolio presentation reorganized with AI assistance; original implementation and recorded analysis retained where available. Notebook-specific AI-use acknowledgments are preserved where present. Results checked against saved artifacts; notebooks not rerun end-to-end. Confirm sharing rights for coursework, course starter code, team work, and data before public distribution.

### Original course references

- https://github.com/bu-cds-dx704/dx704-project-07
- https://github.com/bu-cds-omds/dx601-examples
- https://github.com/bu-cds-omds/dx602-examples
- https://github.com/bu-cds-omds/dx603-examples
- https://github.com/bu-cds-omds/dx704-examples
