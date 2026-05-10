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

igv, Bandage

8. What intermediate steps generate informative output about the assembly? 

?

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

My assembly: 
QUAST
- total length/assembly size: 11239466
- largest contig: 2749357
- N50: 1782991
- GC content: 41.7%
- L50: 3
BUSCO
- complete BUSCOs: 121 (7.5%)
- Fragmented BUSCOs: 5 (0.3%)
- Missing BUSCOs: 1488 (92.2%)

CONTINUE AFTER VALUES OF REFERENCE CHR3 IS FOUND

14. Do you think your assembly is better/worse than the public one?

CONTINUE AFTER VALUES OF REFERENCE CHR3 IS FOUND

**Annotation**

15. What types of features are detected by the software? Would you trust the prediction of some features over others and why? 

BRAKER predicts:
- protein-coding genes
- exons
- introns
- CDS regions
- transcripts (mRNA)
- start/stop codons

Generally, protein-coding genes and exons that are supported by RNA sequences are more trustworthy since the genes have been found twice, both at DNA and RNA levels. Therefore, transcripts that are supported by the genome assembly is more trustworthy. CDS regions also have a higher probability of representing actual functional genes since they contain all necessary parts such as start and stop codons without fragmentation between them. Features that are supported by other homologues found in databases are also a great way of increasing the probability of it being a functional region. 

16. How can you evaluate the quality of the obtained functional annotation?
17. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

**Mapping**

19. What percentage of your reads map back to your contigs? Why do you think that is?
20. What do you interpret from your read coverage differences across the genome?
21. Do you see big differences between replicates? 

**Read counting**

22. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed? 

**Expression analyses**

23. If your expression results differ from those in the published article, why could it be?
24. How do the different samples and replicates cluster together?
25. How did you sort your differential expression results? Why?
26. Do you need a normalization step? What would you normalize against? Does DESeq do it?
27. What would you do to increase the statistical power of your expression analysis?