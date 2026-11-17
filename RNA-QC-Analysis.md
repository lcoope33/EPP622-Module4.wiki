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
fastqc --outdir ./fastqc_output -t 4 /lustre/isaac24/proj/UTK0505/lcoope33/RNAseq/data/*.fastq.gz

# summarize with multiqc
multiqc ./fastqc_output
```

## MultiQC results
```/lustre/isaac24/proj/UTK0505/lcoope33/RNAseq/data/multiqc_report.html```

<img width="1120" height="314" alt="image" src="https://github.com/user-attachments/assets/6475a23d-22a2-4069-991f-dce491a67246" />
<img width="1125" height="423" alt="image" src="https://github.com/user-attachments/assets/c1e9e416-c53a-4dcf-905e-37feec44b109" />
<img width="1122" height="604" alt="image" src="https://github.com/user-attachments/assets/684df180-ad0f-42c0-add4-161b290fcbba" />
<img width="1120" height="604" alt="image" src="https://github.com/user-attachments/assets/0c0a179a-3d71-4cfe-afc7-d26c0951c503" />
<img width="1112" height="508" alt="image" src="https://github.com/user-attachments/assets/8bd44300-2c0e-496e-aa49-0e529cb4b810" />
<img width="1132" height="615" alt="image" src="https://github.com/user-attachments/assets/99245a3c-d14d-408b-9928-c93630f80887" />
<img width="1125" height="493" alt="image" src="https://github.com/user-attachments/assets/75d1221f-3c46-4ee1-88c2-6bbbef7f6719" />
<img width="1160" height="726" alt="image" src="https://github.com/user-attachments/assets/b0bae934-5301-491f-b67f-fd62fea52500" />
<img width="1112" height="512" alt="image" src="https://github.com/user-attachments/assets/ef6cd814-68ed-43e4-bdd6-0bca538f4025" />
<img width="1150" height="369" alt="image" src="https://github.com/user-attachments/assets/93091a21-1f19-4bec-a82a-34b5aefeb6a4" />

