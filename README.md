# Programs and Data for arXiv:2606.04424 [gr-qc]

This directory contains the programs and numerical data associated with the arXiv preprint [*Real Part Emergence in Purely Imaginary Quasinormal Modes in Perturbed de Sitter Braneworlds*, arXiv:2606.04424 [gr-qc]](https://arxiv.org/abs/2606.04424). The complete package is made publicly available to support transparency, reproducibility, and further research.

If these programs, numerical data, or computational procedures are useful for your research, please cite our article:

> Hai-Long Jia, Wen-Di Guo, Yun-Tao Gu, and Yu-Xiao Liu, *Real Part Emergence in Purely Imaginary Quasinormal Modes in Perturbed de Sitter Braneworlds*, arXiv:2606.04424 [gr-qc] (2026), https://doi.org/10.48550/arXiv.2606.04424.

## Directory overview

- `01_Einstein_Scalar_Reconstruction`: reconstruction of the Einstein--scalar-field background and related quantities, including the warp factor, scalar field, energy density, and perturbative corrections.
- `02_Frequency_Domain`: frequency-domain calculations of quasinormal modes using the Bernstein spectral method and direct integration (shooting), together with effective-potential and dual-effective-potential calculations and representative parameter scans.
- `03_Time_Domain`: time-domain evolution programs and output data for the original and dual effective potentials, including waveform plotting, fitting, and scans over the parameter `p`.
- `04_Error_analysis`: comparisons between the two independent frequency-domain methods and convergence tests for spectral order, working precision, and the integration cutoff position.

## File types

- `.nb`: Wolfram Mathematica notebooks containing the calculations and plotting procedures.
- `.dat` and `.txt`: numerical input or output data used by the notebooks and figures.
- `.eps`: exported figures from the numerical error analysis.

The directory hierarchy follows the organization of the calculations in the paper. In this English release, directory names, file names, notebook headings, comments, plot labels, and stored diagnostic text have been translated into English. The numerical data, mathematical expressions, computational parameters, and executable program statements have otherwise been retained from the research version.

## Notes on use

Open the `.nb` files with Wolfram Mathematica. Some notebooks may depend on data files in the same directory or a nearby subdirectory, so retaining the present directory structure is recommended. Before running a notebook on another computer, review any import or export paths and adjust them to your local copy if necessary.

For questions concerning the calculations or data, please refer to the article and its author contact information.
