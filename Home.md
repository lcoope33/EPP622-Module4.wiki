## Project Overview

This project will complete a differential expression workflow on data used in CPK28-NLP7 module integrates cold-induced Ca2+ signal and transcriptional reprogramming in Arabidopsis 

Yanglin Ding et al. ,CPK28-NLP7 module integrates cold-induced Ca2+ signal and transcriptional reprogramming in Arabidopsis.Sci. Adv.8,eabn7901(2022).DOI:[10.1126/sciadv.abn7901](https://doi.org/10.1126/sciadv.abn7901)

Sequences used in this workflow are:

| Sample ID | Treatment/Condition | Replicate | SRA Accession |
|---|---|---:|---|
| Col_0h_rep1 | Col-0, 0 h (baseline/control) | 1 | To verify |
| Col_0h_rep2 | Col-0, 0 h (baseline/control) | 2 | To verify |
| Col_0h_rep3 | Col-0, 0 h (baseline/control) | 3 | To verify |
| Col_3h_rep1 | Col-0, water-pretreated; 4°C for 3 h | 1 | SRX14451099 |
| Col_3h_rep2 | Col-0, water-pretreated; 4°C for 3 h | 2 | SRX14451098 |
| Col_3h_rep3 | Col-0, water-pretreated; 4°C for 3 h | 3 | SRX14451097 |

## Project Objectives

1. Analyze RNAseq quality with fastqc and multiqc
2. Map and count matching reads using STAR

## Environment Set-up

```bash
conda create -n rnaseq multiqc fastqc star
conda activate rnaseq
```

## Data
Data will be in a data directory
```bash
/lustre/isaac24/proj/UTK0505/lcoope33/RNAseq/Test3/data
```