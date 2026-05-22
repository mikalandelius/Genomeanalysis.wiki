# Completeness assessment

Software: BUSCO

BUSCO is a software used to get information regarding the quality of an assembly by producing metrics of the assembly's completeness. It searches for highly conserved genes that is expected to be present in all organisms within a given group. Since there is no moss specific BUSCO-related database available, the closest group found was land plants (Embryophyta) which was specified for the software with the flag -l embryophyta_odb10. 

When comparing my assembly (both BUSCO and QUAST values) with the reference assembly found in the paper by Zhou et al. it is important to note that I have only assembled chromosome 3 whereas they have the moss's whole genome. Another reason for our assemblies to be different is the fact that I may have preprocessed the data in another way with different softwares, flags etc. Additionally, the parameters for the assembler may have been different. 

As shown in the table below, the BUSCO values of the paper's chromosome 3 assembly indicate a slightly better assembly as the number of complete BUSCOs is larger and missing BUSCOs is smaller. 

| Metric | My Assembly | Paper's chr3 Assembly |
|---|---:|---:|
| **BUSCO** |||
| Complete BUSCOs | 121 (7.5%) | 149 (9.2%) |
| Fragmented BUSCOs | 5 (0.3%) | 8 (0.5%) |
| Missing BUSCOs | 1 488 (92.2%) | 1 457 (90.3%) |

# Quality metrics

Software: QUAST

QUAST evaluates the assembly's continuity by measuring basic structural statistics of the length and fragmentation. The flag -e was used to specify that the evaluation was to be run on an eukaryotic assembly since mosses are eukaryotes. 

The most obvious difference in quality between the two assemblies is the number of contigs where my assembly had 9 contigs and the paper only had one. This means that their assembly was much more complete and contiguous which can also be shown when comparing the values of Largest contig, N50 and L50. However, the GC content is close to identical suggesting similar genomic sequence composition. 

| Metric | My Assembly | Paper's chr3 Assembly |
|---|---:|---:|
| **QUAST** |||
| Total length / Assembly size | 11 239 466 bp | 16 562 260 bp |
| Number of contigs | 9 | 1 |
| Largest contig | 2 749 357 bp | 16 562 260 bp |
| N50 | 1 782 991 bp | 16 562 260 bp |
| GC content | 41.7% | 41.76% |
| L50 | 3 | 1 |

# K-mer validation

Software: Merqury

Merqury was used as a way of evaluating the assembly without any reference genome. Instead, the software fragments the assembly and the raw Illumina short reads that were used to build the assembly into k-mers to build one k-mer profile for the Illumina reads and one for the assembly. The profile consists of information about how many times a unique k-mer is present. Finally, the two k-mer profiles are compared to each other to find if the genetic information from the raw reads are accurately and completely represented in the final assembly. 

Before running Merqury, an appropriate k-value must be found This was done by performing this command that outputs a k-value depending on the assembly's size: 

best_k.sh 11.2m

This gave k = 6.72488 which would be rounded to k = 7. However, as mentioned in the Github page for the software Merqury, k = 21 is the lowest value recommended to use. Therefore, k was set to 21 for further analyses. 

Completeness: 57.99%
QV (quality value): 28.88

A completeness of approximately 58% is relatively low because it means that around 42% of the k-mers that were present in the raw reads are missing in the final assembly. This result suggests that large parts of the assembly have not been assembled successfully. Possible explanations to this could be unsolved repetitive regions and insufficient coverage in certain areas. 

A quality value of 28.88 is on the other hand relatively good because it corresponds to 99.87% base accuracy. The QV bases its score on the total amount of incorrect bases in relation to the total amount of bases. Additionally, Merqury also produces QV for each contig where the highest QV was 35.31 and the lowest 21.26. This rather large span shows that some regions still contain substantial sequencing or assembly errors. 

When observing the first image below, a large peak is found to the left which could represent sequencing errors, incorrect k-mers and possible noise in the data. This is expected in raw sequencing data. There is a large peak at approximately 300x coverage, which shows the true genomic k-mers that are supported by many reads. It can be seen that the red Pilon curve is higher and sharper/concentrated than the gray raw reads curve. This shows that after polishing, the consensus accuracy has improved, which is expected. 

In the second image, a similar plot is shown but it also visualizes that almost the full plot is red. This shows that all k-mers are unique from the raw reads. This means that the genome consists of only one copy which aligns with the fact that mosses are haploid. 

<img width="1800" height="1500" alt="run1 pilon spectra-cn fl" src="https://github.com/user-attachments/assets/d98b0c63-e848-47c9-a3eb-9fda82249d01" />
<img width="1800" height="1500" alt="run1 spectra-asm fl" src="https://github.com/user-attachments/assets/d93da5d7-e8d4-4ec6-ada3-72423adc7854" />