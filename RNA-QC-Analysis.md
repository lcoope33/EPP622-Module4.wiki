## Data Acquisition

Raw FASTQ files were linked from the EPP 620 Module 4 data directory using 
```
ln -s *.fastq.gz /lustre/isaac24/proj/UTK0505/lcoope33/RNAseq/Test3/data
```

## RNA QC

To view QC statistics run the following

SLURM script: 
```bash
#!/bin/bash
#SBATCH --job-name=fastqc
#SBATCH --account=ISAAC-UTK0377
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=4
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=0-2:00:00
#SBATCH --output=fastqc.out
#SBATCH --error=fastqc.err
#SBATCH --mail-type=BEGIN,END,FAILED
#SBATCH --mail-user=lcoope33@vols.utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

# make output dir if it doesn't already exist
mkdir -p fastqc_output

# run fastqc on all files
fastqc --outdir ./fastqc_output -t 4 /lustre/isaac24/proj/UTK0505/lcoope33/RNAseq/Test3/data/*.fastq.gz

# summarize with multiqc
multiqc ./fastqc_output
```

## MultiQC results
```/lustre/isaac24/proj/UTK0505/lcoope33/RNAseq/Test3/Test3_multiqc_report.html```

MultiQC results showed that trimming was not necessary and the reads were suitable for downstream analysis. Sequencing depth ranged from approximately 24.9 to 28.5 million reads per file, with average read lengths of 144–145 bp, a consistent GC content of 46% across all samples, and average Phred scores ranging from 31 to 40.


