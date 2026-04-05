Welcome to the Genomeanalysis wiki!

Questions for grade 4

Reads quality control
1. How is the quality of your data?
2. What can generate the “fails” in FastQC that you observe in your data? Can these
cause any problems during subsequent analyses?
Reads preprocessing
3. How many reads have been discarded after trimming?
4. How can this affect your future analyses and results?
5. How is the quality of your data after trimming?
6. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?
Genome and Metagenome Assembly
7. What information can you get from the plots and reports given by the assembler (if
you get any)?
8. What intermediate steps generate informative output about the assembly?
9. How many contigs do you expect? How many do you obtain?
10. Do you expect the same result between different assemblers, for the same data? If
you tried different assemblers, what differences do you see in the result and why do you
think that is?
11. What are the k-mers? What are the problems and benefits of choosing a small or a large
k-mer?
12. Some assemblers can include a read-correction step before doing the assembly. What is
this step doing?
Assembly evaluation
13. How does your assembly compare with the reference assembly? What could have
caused the differences?
14. Do you think your assembly is better/worse than the public one?
Annotation
15. What types of features are detected by the software? Would you trust the prediction
of some features over others and why?
16. How can you evaluate the quality of the obtained functional annotation?
17. How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?
18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
Mapping
19. What percentage of your reads map back to your contigs? Why do you think that is?
20. What do you interpret from your read coverage differences across the genome?
21. Do you see big differences between replicates?
Read counting
22. What is the distribution of the counts per gene (plot a histogram of read counts per
gene)? Are most genes expressed? How many counts would indicate that a gene is
expressed?
Expression analyses
23. If your expression results differ from those in the published article, why could it be?
24. How do the different samples and replicates cluster together?
25. How did you sort your differential expression results? Why?
26. Do you need a normalization step? What would you normalize against? Does DESeq
do it?
27. What would you do to increase the statistical power of your expression analysis?