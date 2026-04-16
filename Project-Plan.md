# Introduction & Aim
The project's aim is to reproduce parts of the results from Zhou et al. (2023) with a focus on genome assembly of chromosome 3 and gene expression analysis of the moss species N. japonicum. 

The gene expression data will be compared between groups exposed to heat stress versus controls	to evaluate the heat tolerance and find possible heat tolerance gene groups. Furthermore, more questions regarding softwares and analyses will be answered in seperate documents Questions for grade 4 and Questions for grade 5 located in in the Wiki.

The project uses different types of data, including Nanopore long reads, Illumina short reads, Illumina Hi-C reads and RNA-seq reads.

# Workflow
The workflow of the project is divided into the following parts:
- Preprocessing: the raw reads are preprocessed by removing possible adapters of Illumina short reads or removing shorter reads from Nanopore long reads. This is done to gain higher quality of the reads before assembling. 
- Genome assembly: Nanopore long reads are assembled to create the backbone of the final genome assembly. 
- Assembly polishing: the created genome assembly is polished by aligning the Illumina short reads. Furthermore, several softwares are used to correct errors and identify repetitive DNA sequences to mask them. 
- Quality evaluation: to evaluate the polished genome assembly, several softwares are used to get multiple quality evaluation values. 
- Annotation: specific genes and genomic features are identified in the genome assembly. 
- Expression analysis: the RNA-seq reads are mapped to the genome assembly to compare gene expression levels across various conditions. 

# Softwares & Time Management
The softwares, their usage, start date, expected time to run the analysis and number of cores needed are presented in the following table: 

| Software | Analysis | Start date | Expected time | cores |
| :--- | :--- | :--- | :--- | :--- |
| FastQC | quality control | 9/4, 11/4 | 10 min | 1 |
| Trimmomatic | trimming sequences | 10/4 | 1h/file | 1 |
| Flye | DNA assembly | 12/4 | 48h | 1 |
| BWA | short read mapping | 17/4 | 1h | 2 |
| Pilon | polishing | 18/4 | 24h | 2 |
| RepeatMasker | genome masking | 22/4 | 8h | 2 |
| BUSCO | completeness assessment | 25/4 | 4h | 2 |
| QUAST | quality metrics | 26/4 | 15min | 1 |
| Merqury | k-mer validation | 27/4 | 4h | 2 |
| BRAKER3 | structural annotation | 2/5 | 24h + 8h | 1 |
| eggNOG-mapper | functional annotation | 3/5 | 18h | 1 |
| YaHS | Hi-C scaffolding | 13/4 | 1h | 4 |
| STAR | RNA mapping | 9/5 | 30min | 8 |
| featureCounts | reads counting | 11/5 | 12h | 1 |
| DESeq2 | differential expression | 12/5 | few min | – |

The last analysis has 12/5 as its start date and is expected to be run quickly. Therefore, if starting to analyze the data 13/5, I will have sufficient time before 22/5 when the Wiki is to be handed in and 26/5 when the presentations are held. If larger analyses such as Flye, Pilon, BRAKER3 or eggNOG-mapper take more time than expected due to issues with the SLURM scripts etc, there is still sufficient time since I have a large buffer. Between the set due date and when the Wiki is to be handed in, there are nine days which means that there is more than enough time to analyze the data. 

The project plan is visualised down below. There, all parts are divided into seperate colours and will be followed in the order shown on the left-hand side. In each node, the software is named along with the type of analysis, expected time, number of cores and due date if relevant. 

# Folder Structure
The project is structured into the following folders:
- data: contains raw sequencing data.
- results: is divided into subfolders, one for each project part listed above. Each subfolder contains one folder for each software used with results from its corresponding analyses. 
- scripts: has the same structure as the results folder where each software subfolder contains scripts used to run the analyses. 

```
Genomeanalysis/
  data/
    Illumina_HiC_reads/
    Illumina_short_reads/
    Merqury/
    Nanopore_long_reads/
    RNAseq_reads/
  results/
    1_preprocessing/
      Illumina_HiC_reads/
        fastQC_pre/
      Illumina_short_reads/
        fastQC_pre/
      Nanopore_long_reads/
        fastQC_pre/
        nanofilt/
        fastQC_post/
      RNAseq_reads/
        fastQC_pre/
    2_genome_assembly/
        flye/
        yahs/
    3_assembly_polishing/
        bwa/
        pilon/
        repeatmasker/
    4_quality_evaluation/
        busco/
        quast/
        merqury/
    5_annotation/
        braker3/
        eggnogmapper/
    6_expression analysis/
        star/
        featurecounts/
        deseq2/
  scripts/
    1_preprocessing/
      Illumina_HiC_reads/
        fastQC_pre/
      Illumina_short_reads/
        fastQC_pre/
      Nanopore_long_reads/
        fastQC_pre/
        nanofilt/
        fastQC_post/
      RNAseq_reads/
        fastQC_pre/
    2_genome_assembly/
        flye/
        yahs/
    3_assembly_polishing/
        bwa/
        pilon/
        repeatmasker/
    4_quality_evaluation/
        busco/
        quast/
        merqury/
    5_annotation/
        braker3/
        eggnogmapper/
    6_expression analysis/
        star/
        featurecounts/
        deseq2/
```

# Data Management
In order to manage the data storage, the storage of my home directory will be checked after each analysis. If it starts to reach the limit amount of storage space, I will delete unused files. If that is not sufficient, I will also compress large BAM files to save up more space. 


<img width="1342" height="2979" alt="Flowchart" src="https://github.com/user-attachments/assets/1fe5b5f5-7e9f-4364-ac4f-04a534927b78" />