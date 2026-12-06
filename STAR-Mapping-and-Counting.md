## Star Scripts

Set up a star index for the genome using the following SLURM script:

```bash
#!/bin/bash
#SBATCH --job-name=star_index
#SBATCH --account=ISAAC-UTK0377
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=10
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=0-2:00:00
#SBATCH --output=star_index.out
#SBATCH --error=star_index.err
#SBATCH --mail-type=BEGIN,END,FAILED
#SBATCH --mail-user=lcoope33@vols.utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

mkdir -p Star_index

STAR \
--runMode genomeGenerate \
--genomeDir ./Star_index \
--genomeFastaFiles /lustre/isaac24/proj/UTK0505/lcoope33/RNAseq/Test3/data/*.fna \
--runThreadN 8 \
--genomeSAindexNbases 12 \
--sjdbGTFfile /lustre/isaac24/proj/UTK0505/lcoope33/RNAseq/Test3/data/*.gff \
--sjdbGTFtagExonParentTranscript Parent \
--sjdbOverhang 149
```
Flag meanings:
| Flag | Meanings |
|---|---|
| runMode | genomeGenerate mode directs STAR to run genome indices generation job |
| genomeDir | path to genome directory |
| genomeFastaFiles | path to RNAseq reads directory |
| runThreadN | number of threads program will run on |
|genomeSAindexNbases | number of bases of the SA pre-indexing string; smaller for smaller genomes |
| sjdbGTFtagExonParentTranscript | Parent: GFF3 formatted annotation file |
|sjdbOverhang | the length of the genomic sequence around the annotated junction to be used in constructing the splice junctions database. This length should be equal to the ReadLength-1, where ReadLength is the length of the reads. |

Now run STAR:

```bash
#!/bin/bash
#SBATCH --job-name=star
#SBATCH --account=ISAAC-UTK0377
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=10
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=0-2:00:00
#SBATCH --output=star.out
#SBATCH --error=star.err
#SBATCH --mail-type=BEGIN,END,FAILED
#SBATCH --mail-user=lcoope33@vols.utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

# Run star on each of the sequence sets
for R1 in /lustre/isaac24/proj/UTK0505/lcoope33/RNAseq/Test3/data/*1.fastq.gz
do
    # Get R2 name by switching the _1 with _2, retaining the full path
    R2="${R1/_1.fastq/_2.fastq}"

    # Build a short sample name.
    # Step 1: ${VAR##*/} removes everything up to and including the last "/", i.e. remove path
    # Step 2: ${VAR%pattern} removes "pattern" from the END, leaving just the sample name
    SAMPLE="${R1##*/}"
    SAMPLE="${SAMPLE%_1.fastq.gz}"

    echo "$R1 $R2 $SAMPLE"

    STAR \
     --quantMode GeneCounts \
     --genomeDir ./Star_index \
     --readFilesIn $R1 $R2 \
     --readFilesCommand zcat \
     --outFileNamePrefix ${SAMPLE}. \
     --outSAMtype BAM SortedByCoordinate \
     --runThreadN 8 \
     --outTmpDir ./tmp_${SAMPLE}

done
```

Flag meanings:
| Flag | Meanings |
|---|---|
| quantMode | GeneCounts = STAR will count number reads per gene while mapping |
| genomeDir | Directory of genome index |
|readFilesIn | RNAseq files |
|readFilesCommand | unzip zipped files |
|outFileNamePrefix | prefix for all output files |
|outSAMtype | output filetype (.sam or .bam) |
|runThreadN | number of threads the program uses |
|outTmpDir | temporary directory to be used by the program |

##FeatureCount Scripts

```bash
#!/bin/bash
#SBATCH --job-name=featurecounts
#SBATCH --account=ISAAC-UTK0377
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=10
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=0-2:00:00
#SBATCH --output=counts.out
#SBATCH --error=counts.err
#SBATCH --mail-type=BEGIN,END,FAILED
#SBATCH --mail-user=lcoope33@vols.utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate rnaseq

# Run star on each of the sequence sets
for BAM in /lustre/isaac24/proj/UTK0505/YOURUSERID/rnaseq/2_star/*bam
do

    # Build a short sample name. ../02_star/Col_0h_rep1Aligned.sortedByCoord.out.bam
    # Step 1: ${VAR##*/} removes everything up to and including the last "/", i.e. remove path
    # Step 2: ${VAR%pattern} removes "pattern" from the END, leaving just the sample name
    SAMPLE="${BAM##*/}"
    SAMPLE="${SAMPLE%Aligned.sortedByCoord.out.bam}"

    echo "$BAM $SAMPLE"

    featureCounts \
    -p \
    -s 2 \
    -T 8 \
    -t gene \
    -g ID \
    -F GTF \
    -a /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/genomic_modified.gff \
    -o ${SAMPLE}.counts.txt \
    $BAM
done
```

## Outputs
Mapping stats per sample can be found in 
```
/lustre/isaac24/proj/UTK0505/lcoope33/RNAseq/Test3/star/*.Log.final.out 
```

Counting stats in 
```
/lustre/isaac24/proj/UTK0505/lcoope33/RNAseq/Test3/star/*.ReadsPerGene.out.tab
```

## Stats
Run samtools stats and aggregate results with multiqc
```
mkdir -p stats

for bamfile in *sorted.bam
do
    # Remove .sorted.bam from the filename to get the sample ID
    SAMPLE=${bamfile%.sorted.bam}
    echo $SAMPLE

    samtools stats -@ 2 "$bamfile" > "stats/${SAMPLE}.stats.txt"
    samtools flagstat -@ 2 "$bamfile" > "stats/${SAMPLE}.flagstat.txt"
    samtools coverage "$bamfile" > "stats/${SAMPLE}.coverage.txt"

done

multiqc stats -o stats

```
MultiQC results at 
```
/lustre/isaac24/proj/UTK0505/lcoope33/RNAseq/Test3/star/stats/STAR_multiqc_report.html
```

The results showed:

| Sample      | Total Reads | Uniquely Mapped Reads (%) | Multimapped Reads (%)                  | Unmapped Reads (%)              |
|-------------|-------------|---------------------------|----------------------------------------|---------------------------------|
| Col_0h_rep1 | 52.0M       | ≈51.1M (100.0% reported)  | 7,341 MQ0 (~0.014%; reported as 0.0%)  | 0.0% reported; count not stated |
| Col_0h_rep2 | 52.8M       | ≈51.9M (100.0% reported)  | 7,468 MQ0 (~0.014%; reported as 0.0%)  | 0.0% reported; count not stated |
| Col_0h_rep3 | 49.7M       | ≈48.9M (100.0% reported)  | 7,039 MQ0 (~0.014%; reported as 0.0%)  | 0.0% reported; count not stated |
| Col_3h_rep1 | 53.8M       | ≈52.9M (100.0% reported)  | 7,595 MQ0 (~0.014%; reported as 0.0%)  | 0.0% reported; count not stated |
| Col_3h_rep2 | 57.0M       | ≈56.1M (100.0% reported)  | 8,090 MQ0 (~0.014%; reported as 0.0%)  | 0.0% reported; count not stated |
| Col_3h_rep3 | 50.2M       | ≈49.3M (100.0% reported)  | 7,089 MQ0 (~0.014%; reported as 0.0%)  | 0.0% reported; count not stated |