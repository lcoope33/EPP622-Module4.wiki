## Reflection

> Within your list of top DEGs, what is the log 2 fold expression between normal and cold stress for COR and CBF? (See figure 9 in the paper) Are the COR and CBF up or down regulated in the cold stressed samples?

When the differentially expressed genes were sorted by adjusted p-value (padj), the top 200 genes were selected. Within this list, I identified four genes associated with COR and CBF: COR47, CBF2, COR78, and CBF3. All four genes had positive log2 fold-change values, indicating that they were upregulated in the cold-stressed samples compared with the normal-temperature samples.

| Name | gene | gene_name | symbol | log2FoldChange | padj | Regulation |
|---|---|---|---|---:|---:|---|
| AT1G20440 | gene-AT1G20440 | AtCOR47; COR47; RD17 | AtCOR47; COR47; RD17 | 2.215527 | 0 | Upregulated |
| AT4G25470 | gene-AT4G25470 | ATCBF2; CBF2; DREB1C; FTQ4 | ATCBF2; CBF2; DREB1C; FTQ4 | 9.487003 | 0 | Upregulated |
| AT5G52310 | gene-AT5G52310 | COR78; LTI140; LTI78; RD29A | COR78; LTI140; LTI78; RD29A | 1.855024 | 1.39E-112 | Upregulated |
| AT4G25480 | gene-AT4G25480 | ATCBF3; CBF3; DREB1A | ATCBF3; CBF3; DREB1A | 9.627673 | 1.57E-109 | Upregulated |

The CBF genes had the largest expression changes, with CBF2 and CBF3 showing log2 fold changes of approximately 9.49 and 9.63, respectively. COR47 and COR78 had smaller increases of approximately 2.22 and 1.86. These results suggest that cold stress strongly induced the expression of the CBF transcription factors, along with downstream cold-responsive genes.
<br><br>
> Walk through your mapping qc and featureCounts output. What fraction of reads mapped uniquely? Is anything in those numbers a red flag, and how would you know? What percent of reads are unmapped, multimapping and no feature? What do each of these categories mean? Is anything in those numbers a red flag, and how would you know?

The RNA-seq reads were successfully mapped to the reference genome using STAR. Across the six samples, the total number of reads ranged from approximately 49.7 million to 57.0 million, with approximately 48.9 million to 56.1 million mapped reads per sample. The mapping results reported almost 100% uniquely mapped reads. The samtools stats results also showed between 7,039 and 8,090 MQ0 reads per sample, representing approximately 0.014% of the reads. MQ0 reads have a mapping quality of zero and should not be interpreted as equivalent to STAR's multimapped-read category.

The MultiQC report showed generally good sequencing quality across the 12 FASTQ files. Each file contained approximately 24.86–28.47 million reads, with an average read length of 144–145 bp and an average GC content of 46%. Per-base sequence quality remained high, reaching approximately Q39–Q40 through most of the reads. Adapter contamination was low, with a maximum of approximately 0.24%, and N content remained below 0.01%. However, duplication levels were relatively high, ranging from 51.57–56.45% in the first read files and 67.54–69.14% in the second read files. Elevated duplication can occur in RNA-seq datasets because highly expressed transcripts generate many reads with identical sequences, so this result does not necessarily indicate poor sequencing quality.

FeatureCounts was used to assign mapped reads to annotated genes. The following table summarizes the read counts:
| Sample | Assigned | Multimapping | No Features | Ambiguous |
|---|---:|---:|---:|---:|
| Col_0h_rep1 | 50,121,985 | 1,423,029 | 296,437 | 143,334 |
| Col_0h_rep2 | 50,917,433 | 1,428,510 | 293,529 | 148,351 |
| Col_0h_rep3 | 47,976,867 | 1,371,563 | 264,180 | 134,022 |
| Col_3h_rep1 | 51,823,262 | 1,431,592 | 382,630 | 144,229 |
| Col_3h_rep2 | 54,961,394 | 1,433,007 | 407,537 | 149,958 |
| Col_3h_rep3 | 48,247,435 | 1,418,732 | 362,385 | 132,741 |

The majority of reads were successfully assigned to genes. Multimapping reads aligned to multiple locations in the reference genome and could not be confidently assigned to one location. Reads classified as No Features mapped to the genome but did not overlap any annotated genes, while Ambiguous reads overlapped multiple annotated features and could not be assigned to a single gene.
<br><br>
> Look at your PCA or sample-distance plot. Do the samples group by treatment? If a replicate misbehaves in an RNASeq analysis, what would you do about it in a real project and what are the consequences of dropping it?

The samples were clearly grouped by treatment in the PCA plot outputted from DESeq2. With the treatments separated by a variance of 96% by PC 1. This indicates that treatment was the primary source of variation among the samples.
<br><br>
<img width="674" height="218" alt="image" src="https://github.com/user-attachments/assets/f77ece6d-b740-40ab-b336-837e8d7d01ab" />


If one replicate falls far away from the other replicates in its treatment group, it may indicate biological variability, technical variation, or a sample-processing issue. If a replicate behaved unexpectedly in a real RNA-seq project, I would first investigate its sequencing quality, mapping statistics, sample identity, and biological metadata. I would also examine whether the replicate consistently separates from the other samples across PCA, sample-distance plots, and gene-expression patterns. I would not immediately remove the replicate simply because it does not cluster with the others. Removing a replicate could introduce bias if the sample represents genuine biological variation, so they should only be removed when there is a clear technical or experimental justification, and the analysis should be documented with and without the sample.
<br><br>
> Counting reads per gene requires an annotation. Name one specific way your annotation choice (its completeness, how it handles isoforms, how reads on feature boundaries are assigned) could change which genes come out significant.

The reference genome annotation used during featureCounts can influence which genes are identified as differentially expressed. For example, an incomplete annotation may be missing certain exons or entire genes. Reads that map to these regions may not be assigned to a gene, resulting in lower read counts or genes being excluded from the analysis.

Also, if multiple transcript isoforms belong to the same gene, the annotation determines how reads overlapping their shared or unique exons are assigned. If reads are assigned to individual transcripts rather than combined at the gene level, expression estimates may differ from a gene-level analysis. This could change the estimated fold changes and adjusted p-values, potentially affecting which genes are considered significant.

Additionally, reads that overlap multiple annotated genes or feature boundaries may be classified as ambiguous and excluded from gene counts. This can reduce the number of reads assigned to certain genes and potentially affect their calculated expression levels and statistical significance.