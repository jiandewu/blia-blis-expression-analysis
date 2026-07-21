# BLIA and BLIS Expression Analysis

R workflows for expression profiling of BLIA and BLIS breast cancer subtypes
against adipose reference samples, plus a race-stratified differential
expression workflow.

## Repository layout

- `analysis/blia_vs_adipose.R`: limma comparison of BLIA and adipose samples.
- `analysis/blis_vs_adipose.R`: limma comparison of BLIS and adipose samples.
- `analysis/race_differential_expression.R`: edgeR/limma-voom comparison of
  AA and EA groups.
- `environment.yml`: Conda environment for the R dependencies.

## Data policy

The source expression matrices, phenotype tables, sample metadata, generated
results, and manuscripts are not distributed in this repository. Keep these
files outside version control.

By default, the scripts read inputs from `data/`. The expected filenames are:

```text
data/
├── BLIA_Adipose.txt
├── BLIA_Adipose_pheno.txt
├── BLIA_Adipose_v2.txt
├── BLIS_Adipose.txt
└── BLIS_Adipose_pheno.txt
```

The BLIA and BLIS phenotype tables must contain `sample` and `class`
columns. In `BLIA_Adipose_v2.txt`, the first column contains feature
identifiers, the first data row contains the AA/EA group labels, and the
remaining rows contain counts.

## Environment

```bash
conda env create -f environment.yml
conda activate blia-blis-expression
```

## Configuration

The input and output locations can be changed without editing the scripts:

```bash
export BLIA_BLIS_DATA_DIR=/path/to/input
export BLIA_BLIS_RESULTS_DIR=/path/to/results
```

If unset, they default to `data` and `results`, respectively.

## Run

From the repository root:

```bash
Rscript analysis/blia_vs_adipose.R
Rscript analysis/blis_vs_adipose.R
Rscript analysis/race_differential_expression.R
```

The scripts create the configured results directory when necessary.

## Reproducibility notes

- The BLIA/BLIS-versus-adipose scripts expect exactly two levels in the
  phenotype `class` column.
- The race-stratified workflow expects group levels named `AA` and `EA`.
- Input data are not public in this repository, so numerical results cannot be
  reproduced without independently authorized access to the source datasets.
- The scripts were migrated from exploratory analyses and retain their
  original statistical thresholds and plotting choices.

## Privacy

No patient-level data, controlled sample metadata, manuscripts, or generated
analysis results are included. The Git history was reduced to this project's
source code before publication.
