# Bioinformatics-Public-dataset-analysis-Tumour-vs-normal-lung-gene-
Lung Tumour vs Normal Gene Expression
Biological question

Which genes differ in expression between lung tumour and adjacent normal tissue in non-smoking women?

# Data

NCBI GEO GSE19804: paired tumour and normal lung samples from non-smoking female patients in Taiwan (Affymetrix U133 Plus 2.0). Lu et al., 2010.

# How to run
- pip install -r requirements.txt
- python analysis.py

# Method
- Download the data and probe annotation.
- Pair each patient's tumour and normal samples.
- Remove incomplete probes and the lowest-expressed 25%.
- Paired t-test for every probe.
- Benjamini-Hochberg correction (FDR 0.05).
- Report probes with q < 0.05 and at least a 2-fold change.
# Outputs (in results/)

summary.txt, all_probes.csv, volcano.png

# Results and interpretation
- 60 patient pairs and 41,006 probes tested.
- 24,841 probes had q < 0.05.
- 1,934 were also at least 2-fold different: 574 higher and 1,360 lower in tumour (1,385 named genes).

# Volcano plot

- Higher in tumour (examples): SPP1, COL10A1, COL11A1, MMP1, MMP12. The collagen and MMP genes are linked to the tissue matrix around cells, which may reflect tissue remodelling in tumours.

- Lower in tumour (examples): AGER, CLDN18, CA4, GPM6A, FABP4. Several are associated with normal lung cell types such as alveolar or blood vessel cells, so their decrease may partly reflect losing those cells.

- Conclusion: tumour and adjacent normal tissue differ widely in expression. This is an association in bulk tissue. It does not show that any gene causes cancer or is a useful diagnostic marker. These examples would need independent validation.

## Limitations and confounders
- Tumour and normal tissue contain different mixes of cell types, so a difference may not come from cancer cells.
- Adjacent "normal" tissue may already be affected by the tumour.
- Pairing controls for patient traits such as age and genetics, but not for differences between the two tissue samples.
- Batch or sample handling effects were not examined.
- Only non-smoking women from one population, so results may not apply to others.
- Tumour stage and subtype were not analysed separately.
- Results are per probe; one gene can have several probes.
- A difference in expression is an association, not proof of cause.
