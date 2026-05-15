**Reads quality control**
1. How is the quality of your data? 

When looking at the FastQC report, it can be seen that Nanopore long reads initially had a low overall "Per base sequence quality". Therefore, during trimming the flag -q 10 was used to filter the reads with Phred quality scores lower than 10. This corresponds to a threshold of 90% base call accuracy which is reasonable for Nanopore with higher error rates than short read sequencing technologies. 
The "Sequence length distribution" showed a substantial proportion of very short reads, so the flag -l 500 was added to remove any reads shorter than 500 basepairs. The removed short reads are less informative than longer reads in the assembly and can also cause confusion during assembly since additional incorrect possibilities of assembly will be included. If for example, a read shorter which represents only a fragment of a particular repetitive region is present during assembly, it is hard for the software to decide in what copy of the repetitive region the fragment belongs to. 

Finally, there was a lot of noise in the first 10 positions which made it reasonable to crop the start by adding the flag -headcrop 10. It is expected for Nanopore to show worse quality than Illumina due to the longer reads but I still seemed it fit to try a little bit of trimming on the long reads to investigate if the quality could improve without a lot of information getting lost. 

However, the Illumina short reads och Hi-C reads already showed relatively high quality. This could be shown for example in the beginning where it looked like the adapters had already been trimmed and also since both had high "per base sequence quality" since all reads were in the green zone above Q20. The GC content graph followed a normal distribution, the adapter content was at 0 and the "per base sequence content" graph showed relative balance between the four nucleotides. These are all indications of good quality. Thereby the decision was made to not trim because trimming is not always better. Too much trimming can lead to important information being removed where for example the coverage decreases. 

2. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses? 

A failed "Per base sequence quality" can be due to the fact that Nanopore naturally has lower Phred scores than for example Illumina because of the longer produced reads. This means that incorrect base calls can be made which in turn lead to assembly errors. To decrease this risk, the low-quality reads are filtered out. 

If the "Per sequence quality scores" fails, it can be due to Nanopore generally having a wide distribution of read qualities. This can lead to decreased assembly quality if reads with low Q values are not filtered out. 

The "Per sequence GC content" fails if the distribution is not within the normal range. Generally, this can differ but if multiple peaks appear in the graph, it is suggested that contamination has been introduced during sampling. 

The "Sequence Duplication Levels" fail if there are for example amplification artifacts from PCR (if not PCR-free) where identical or nearly identical reads are all kept for the sequencing step. Furthermore, if a genome has a high content of repetitive regions, which is possible for N. Japonicum since it is a eukaryote, these may be incorrectly interpreted as duplications of the same sequence. 

A failed "Adapter content" suggests that adapters are still present in the ends of the reads. The adapters are added during library preparation and expected to be removed during pre-processing of the reads. If they are not removed, that can cause severe effects on the assembly since sequences in reads that in reality are not part of the genome will interfere with the quality of the assembly. It will be much harder to assemble if the adapters, that are not supposed to be there, are included. 

**Reads preprocessing**

3. How many reads have been discarded after trimming? 

Before trimming: 1068862 reads
After trimming: 350562 reads
718300 reads (67%) have been removed which is a relatively large amount. This may be an issue if too much information was lost. However, since the lower end of the sequence length has gone from 40 to 500 and the higher end has not changed significantly, it is suggested that many shorter reads were discarded. 

4. How can this affect your future analyses and results? 

In this case of a high amount of discarded reads, future analyses may be affected with lower coverage and thereby worse genome assembly. However, since the assembly of Nanopore long reads is later polished with Illumina short reads that have lower error rates than the long reads, hopefully the final assembly still reaches relatively high quality. 

5. How is the quality of your data after trimming? 

When observing the FastQC report post-trimming for the Nanopore long reads, it is clear that the overall quality of the reads has improved. It seemed as the headcrop flag affected the quality the most. This was shown in the "Per base sequence quality" graph where the starting reads quality went from around 10 to 16. 

6. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why? 

Answered in question 1. 

**Genome and Metagenome Assembly**

7. What information can you get from the plots and reports given by the assembler (if you get any)? 

Assembly statistics: 
- contigs: 9
- largest contig: 2746011 bp

The coverage for 8 of the contains is around 400x and 1 of them has a coverage of 85x. These are all good numbers in terms of coverage and makes the assembly reliable. The longest contig is shown as circular which might be because the assembler found a repeat in both ends and thereby put them together. 

Bandage: 
- nodes: 34
- edges: 15 
- total length: 16 419 384

Small nodes in the graph are possibly repeats or transposon elements, such as the ones in the bottom of the page and the ones between longer nodes. Several nodes have edges showing possible connection paths. The connected nodes contain parts of the same reads but the assembler does not have enough information on how to properly connect them. 

The bandage graph shows two nodes longer than the longest contig. In the final output, perhaps these nodes have been split into multiple contigs or removed completely which would be two possible reasons to why no contigs that large are found. 

When looking at the graph colored by depth, almost all nodes have the same nuance of red indicating an even coverage and thereby a stable assembly. However one node is black and has significantly lower coverage than the rest at 112x. This region thereby shows signs of under expression, it increasing the risk of sequence errors and bias in this specific part of the data. With a coverage too low, these parts might not be able to connect and stay in fragments or full genes will be completely missed. On the other hand, if a region would be biased by overrepresentation, multiple copies of the same sequence may be flagged as one sequence when it in reality is a repeat region. 

8. What intermediate steps generate informative output about the assembly? 

QUAST shows structural statistics and BUSCO evaluates the genome by looking at the completeness of individual genes. Flye gives an output file with basic information regarding the assembly and its contigs. Pilon gives output of how much the assembly has improved with polishing by showing for example base accuracy. Merqury give information about the quality of the assembly without the need of a reference genome. 

9. How many contigs do you expect? How many do you obtain? 

An ideal output from the genome assembly would be one contig for each chromosome, which in this case should result in one contig since we are only working with chromosome 3. However, that scenario might not be completely reasonable because of repetitive regions, sequencing errors and uneven coverage. If a repetitive region is longer than a read, it is hard to assemble because the repetitive regions may collapse into one read assuming the region is not repetitive. The uneven coverage can occur due to a pCR amplification bias where some regions of the genome is more heavily sequenced. 

My assembly obtained nine contigs which with relatively large sizes, resulting in a rather good assembly. 

10. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is? 

When using different assemblers on the same sequencing data, different results are expected. The difference is due to for example variation in algorithms and methods to correct errors and detect repeats. There also may be differences in how softwares prioritize for example accuracy versus computational speed. 

I did only try Flye to assemble but I assume that differences I would detect between different softwares would be the number of contigs, value of N50 and size of assembly. 

The expected difference in outputs also applies to when using the same assembler several times since the softwares do not run analyses that produce deterministic results. For example, Flye uses multithreading where the unpredictable order of a task being completed between threads can lead to different algorithmic decisions. This causes small variations in how the assembly graph is built and finally resolved. 

11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer? 

K-mers are fragments of length k that are taken from sequencing reads. The are used by genome assemblers by for example finding overlap patterns and create assembly graphs. A small k will have an easier time detecting overlap and is better used on assemblies with low coverage. However, when the fragments are so small, it is. harder to detect and resolve repeats. A large k on the other hand will have better resolution of the repetitive regions and result in more specific overlap detection. Though, a large k requires a higher sequencing coverage and is more sensitive to sequencing errors. 

12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing? 

These assemblers are trying with varying algorithms to correct the sequence reads they are given to create the assembly from. This step is important especially for long reads from for example Nanopore since the error rate is generally much larger than short reads. The software attempts to identify the errors in the sequence that was made by the sequencing machine and correct them before the actual assembly process begins. This is done by looking at the redundant reads or reads that overlap with each other and get a consensus in which variants are actually right versus sequencing errors. With a great performed read-correction by the assembler software, the amount of assembly errors is reduced. Furthermore, the correct overlaps are detected more easily and the assembly contiguity is increased. 

**Assembly evaluation**

13. How does your assembly compare with the reference assembly? What could have caused the differences? 

When comparing my assembly with the reference assembly found in the paper by Zhou et al. it is important to note that I have only assembled chromosome 3 whereas they have the moss's whole genome. Another reason for our assemblies to be different is the fact that I may have preprocessed the data in another way with different softwares, flags etc. Additionally, the parameters for the assembler may have been different. 

| Metric | My Assembly | Paper's chr3 Assembly |
|---|---:|---:|
| **QUAST** |||
| Total length / Assembly size | 11 239 466 bp | 16 562 260 bp |
| Largest contig | 2 749 357 bp | 16 562 260 bp |
| N50 | 1 782 991 bp | 16 562 260 bp |
| GC content | 41.7% | 41.76% |
| L50 | 3 | 1 |
| **BUSCO** |||
| Complete BUSCOs | 121 (7.5%) | 149 (9.2%) |
| Fragmented BUSCOs | 5 (0.3%) | 8 (0.5%) |
| Missing BUSCOs | 1 488 (92.2%) | 1 457 (90.3%) |

14. Do you think your assembly is better/worse than the public one?

The most obvious difference in quality between the two assemblies is the number of contigs where my assembly had 9 contigs and the paper only had one. This means that their assembly was much more complete and contiguous which can also be shown when comparing the values of Largest contig, N50 and L50. However, the GC content is close to identical suggesting similar genomic sequence composition. The BUSCO values of the paper's chromosome 3 assembly indicate a slightly better assembly as the number of complete BUSCOs is larger and missing BUSCOs is smaller. 

**Annotation**

15. What types of features are detected by the software? Would you trust the prediction of some features over others and why? 

BRAKER3 predicts:
- protein-coding genes
- exons
- introns
- CDS regions
- transcripts (mRNA)
- start/stop codons

Generally, protein-coding genes and exons that are supported by RNA sequences are more trustworthy since the genes have been found twice, both at DNA and RNA levels. Therefore, transcripts that are supported by the genome assembly is more trustworthy. CDS regions also have a higher probability of representing actual functional genes since they contain all necessary parts such as start and stop codons without fragmentation between them. Features that are supported by other homologues found in databases are also a great way of increasing the probability of it being a functional region. 

eggNOG-mapper predicts for each gene predicted by BRAKER: 
- functional descriptions
- orthologs
- Gene Ontology (GO) terms
- KEGG metabolic pathways
- protein family classifications

Annotations with high sequence similarity are found by looking for low E-values and are generally for trustworthy because the predicted gene is similar to a previously annotated gene. Furthermore, orthologs have similar functions which mens that if a gene has many orthologs, it is of higher probability that the gene is predicted correctly with the right function. Additionally, a gene within a conserved domain is a sign that the predicted function is correct. 

16. How can you evaluate the quality of the obtained functional annotation? 

BRAKER: 
- predicted genes: 1775
- transcripts: 2083
- CDS: 14019
- exons: 14019

eggNOG-mapper: 
- Annotated genes: 1290
- Uncharacterized genes: 1
- GO terms: 601
- KEGG annotations: 667
- PFAM domains: 1165

When looking at a small sample, small E-values such as 2.05e-157 were found which indicate confidence in sequence similarity with other already known proteins. The high PFAM value shows strong support from conserved protein domains. 1290 of 1775 genes are annotated which corresponds to 485 genes (73%). XX (%) of the annotated genes have PFAM domains which is a relatively high share. This is good since conserved protein regions make the predictions more confident. 

Ratio1: Genome size (bp) / number of genes
- paper: 191 608 406 / 26 898 = 7 123 519 
- analysis with my genome size: 11 239 466 / 1775 = 6 332 0935 
- analysis with paper's chr3 size: 16 562 260 / 1775 = 9 330,851
Ratio2: Gene density (genes/100 kb)
- paper: 14.39
- analysis with my genome size: 1775 / 112 = 15.8
- analysis with paper's chr3 size: 1775 / 166 = 10.7

When comparing with the paper by Zhou et al., the ratios 1 and 2 found above are similar which indicates a good amount of predicted genes. Depending on which genome size is used for calculating the ratio, the values are different but both still relatively close to the paper's value. The ratios calculated with my own genome size are a little bit closer than the ones calculated with the paper's chr3 size. 

17. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ? 

| Feature | My Assembly | Paper's chr3 Assembly |
|---|---:|---:|
| Predicted genes | 1 775 | 2 580 |
| Transcripts | 2 083 | 2 787 |
| CDS | 14 019 | 14 364 |
| Exons | 14 019 | 0 |

Overall, my assembly detects fewer genomic features than the public assembly, especially for predicted genes and transcripts. This difference is likely due to the lower completeness and higher fragmentation of my assembly, which may have caused some genes to be partially assembled or missed entirely during annotation. The CDS counts are more similar between the two assemblies, suggesting that many coding regions were still recovered even though the overall gene models were less complete. 

The reason my assembly has the same number of exons and CDS regions is likely because the annotation pipeline predicted only coding exons. This results in identical counts. The paper reporting 0 exons does most likely not mean that the chromosome lacks exons. Instead, exon features were probably not included in the annotation file or were not counted during feature extraction. 

18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

No hypothetical proteins were found but one was classified as uncharacterized. This means that almost all of the predicted proteins had either detected homologs or conserved domains in the searched databases. This could in turn mean that chromosome 3 is highly conserved as a whole and perhaps also that predicted proteins are linked to biological functions and protein families. In order to characterize the last gene, one could compare that gene directly with a closely related moss species or expand the reference databases with more genomes. 

**Mapping**

19. What percentage of your reads map back to your contigs? Why do you think that is? 

| Condition | Sample | Uniquely Mapped Reads | Unmapped Reads |
|---|---|---:|---:|
| **Control** | Sample 1 | 6.21% | 93.22% |
|  | Sample 2 | 5.07% | 94.47% |
|  | Sample 3 | 5.17% | 94.28% |
|  | **Average** | **5.48%** | **93.99%** |
| **Heat** | Sample 1 | 5.57% | 93.85% |
|  | Sample 2 | 5.77% | 93.70% |
|  | Sample 3 | 5.70% | 93.76% |
|  | **Average** | **5.68%** | **93.77%** |
| **Total Average** | All Samples | **5.58%** | **93.88%** |

A low percentage of mapped reads is expected since the RNA sequences are from the whole genome whereas my assembly that it maps to consists of only chromosome 3. Therefore, a large amount of the RNA reads will not be able to be mapped since they are transcribed from another chromosome. 

20. What do you interpret from your read coverage differences across the genome? 

When visualizing the coverage in igv by aligning the RNA-seq reads to my assembly, the coverage throughout the whole chromosome is found to vary. There are certain peaks where the gene expression is high and there are also other areas where the gene expression is non-existent. This is expected as not all genes on a chromosome are expressed at the same time. When comparing the control samples with the heat treated samples, the coverage patterns of their tracks look very similar with only several parts where they differ. This thereby suggests that the gene expression is not affected very much by the heat but until those kinds of conclusions can be drawn, further analyses are to be made where more clear statistics can be presented and compared between the two conditions. 

<img width="1150" height="702" alt="coverage_igv" src="https://github.com/user-attachments/assets/db854fae-344c-47d8-96fc-6beb676e7c16" />

21. Do you see big differences between replicates? 

As visualized in the igv plot, the replicates show overall similar coverage patterns across chromosome 3, indicating good consistency between samples. However, Heat_treated_2 seems to have a generally lower expression throughout the whole chromosome when comparing with the other replicates within the condition but also with the control condition samples. 

**Read counting**

22. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed? 

As shown in the histogram below, a large pole to the left is shown that visualizes how there is a large number of genes that are not expressed or expressed very weakly. This is expected since the RNA-sequence reads are from the whole genome which means that the expressed genes that are not detected on my assembly of chromosome 3 will end up in that pole to the left. In the area of the x-axis going from approximately 2.5 to 4, there is a relatively large number of genes expressed. This means that around 300 to 10 000 counts are found for each of these genes. 

Metrics: 
- Expressed genes (>10 counts): 1 334 
- Total genes: 1 775 
- Percentage expressed: 75.15%

I have chosen 10 counts as cutoff value which means that all genes with 10 or higher counts are interpreted as expressed. This value was chosen because it is the same value that was used for creating the filtration step when running DESeq2. As mentioned above, approximately 75% of all genes on chromosome 3 were expressed in at least one of the samples. 

<img width="1000" height="800" alt="counts_histogram" src="https://github.com/user-attachments/assets/9f4db536-6e6a-498f-915a-8dd4b57033be" />

**Expression analyses**

23. If your expression results differ from those in the published article, why could it be? 

The most obvious reason why the results would differ is the fact that theirs is built on an assembly of the whole genome whereas mine only consists of chromosome 3. However, the RNA-seq data used for both mine and the paper's analyses is the same. Therefore, this mismatch of the RNA-seq data and assembly indicates that the exact same patterns has a very little probability of occurring. Furthermore, differences in sequence coverage, preprocessing such as trimming, reference annotation or choices of flags and their values for RNA mapping are all reasons for the expression results may differ. 

24. How do the different samples and replicates cluster together? 

As visualized in the PCA plot, the heat treated samples clearly cluster together in the bottom right corner. However, only two of the control samples cluster together in the bottom left corner whereas the third one is an outlier far away from both clusters in the top. This outlier could be due to biological or technical variation, but also because the RNA-seq data was only mapped to chromosome 3. Since the two clusters in the bottom separate clearly along the x-axis, the conclusion can be drawn that the gene expressions differ significantly between the two conditions. This means that the applied heat affects gene expression. Additionally, the tight cluster of heat treated samples show high consistency and good reproducibility which indicate real and significant results. 

<img width="2400" height="1800" alt="PCA_plot" src="https://github.com/user-attachments/assets/27ee6afc-7299-44b9-a3b5-e390c448b5e7" />

25. How did you sort your differential expression results? Why? 

The results were sorted by adjusted p-value (padj). This was chosen because it prioritizes the genes with the highest statistical significance while also checking for the false discovery rate when doing multiple tests as in this case with multiple groups. That is done by taking into account that when something is tested multiple times, the chance of that individual sample performing well randomly is higher with multiple tries. 

26. Do you need a normalization step? What would you normalize against? Does DESeq do it? 

A normalization step is required in order to make any inferences regarding the counts from the samples. Just because one sample had more reads than another, it does not directly mean that it in reality had a higher expression rate. It could as well be due to the machine in the first case just being more thorough and careful. Additionally, if one gene in a sample is highly active, it can "steal" space from other genes so it looks like they are not as active as in reality. 

The reads are normalized against the samples' own library size which makes up the total number of reads for the sample. One example is if gene A in sample 1 has 10 reads and library size 100 and gene A in sample 2 has 100 reads and library size 1000. If the read counts were to be compared directly, one could infer that sample 2 has a 10-fold gene A activity. This is however not correct since both samples' gene A take up 10% of the total space and they thereby have similar activity levels. During normalization, this is taken into account so that correct comparisons can be made between samples. 

DESeq automatically performs the normalization step in the background. It calculates the size factor for each sample to rescale them into the right format so that they are comparable against each other. 

27. What would you do to increase the statistical power of your expression analysis? 

In order to increase the statistical power, I would ask for more samples than only three per condition, control and heat treated. This would reduce the variance and thereby improve the detection of the true differential expressions. An increased sequencing depth for the number of RNA reads would result in reduced technical noise and improve the sensitivity since the reads with low activity will have a higher number of reads. This decreases the risk of them being missed or overlooked. 
