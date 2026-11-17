## Project Overview

This project will complete a differential expression workflow on my own data set of RNA seq reads of soybean foliar pathogen *Septoria glycines*. I only have one rep of data and three time points. The reference genome and annotation used will be from Cooper et al. (2026).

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
/lustre/isaac24/proj/UTK0505/lcoope33/RNAseq/data
```