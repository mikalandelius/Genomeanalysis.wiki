# Quality control

Software: FastQC

A quality control using FastQC was done on all given raw reads: Nanopore long reads, Illumina short reads, Illumina Hi-C reads and RNA-seq reads. 

When looking at the FastQC report for Nanopore, the long reads initially had a low overall "Per base sequence quality". The "Sequence length distribution" showed a substantial proportion of very short reads. Finally, there was a lot of noise in the first 10 positions.   It is expected for Nanopore to show worse quality than Illumina due to the longer reads but it still seemed fit to try a little bit of trimming on the long reads to investigate if the quality could improve without a lot of information getting lost. 

<img width="447" height="323" alt="Skärmavbild 2026-05-22 kl  14 52 51" src="https://github.com/user-attachments/assets/607076fa-9eaf-43ba-8c93-4f2d7560248e" />

However, the Illumina short reads, Hi-C reads and RNA-seq reads already showed relatively high quality. This could be shown for example in the beginning where it looked like the adapters had already been trimmed and also since both had high "per base sequence quality" since all reads were in the green zone above Q20. The GC content graph followed a normal distribution, the adapter content was at 0 and the "per base sequence content" graph showed relative balance between the four nucleotides. These are all indications of good quality. For the RNA-seq data, some of the samples showed in the "Per base sequence content" plot rather noisy results in the first 10 positions. However, I did not want to trim them with the risk of removing too much important information and reduce the coverage. 

<img width="797" height="595" alt="Skärmavbild 2026-05-20 kl  16 52 12" src="https://github.com/user-attachments/assets/5001333e-f7ae-4ec7-84b2-b83b1bf12629" />

Figure 1: Per base sequence quality plot from FastQC report on Illumina short reads R1. 

<img width="799" height="572" alt="Skärmavbild 2026-05-22 kl  15 07 43" src="https://github.com/user-attachments/assets/6c83a5d6-e538-4736-8e76-5fb13582e646" />

Figure 2: Per base sequence quality plot from FastQC report on Illumina Control 1 f1 RNA-seq reads. 

# Trimming

Software: Nanofilt

Nanopore
Due to the overall low "Per base sequence quality", during trimming the flag -q 10 was used to filter the reads with Phred quality scores lower than 10. This corresponds to a threshold of 90% base call accuracy which is reasonable for Nanopore with higher error rates than short read sequencing technologies. Since the "Sequence length distribution" showed many very short reads, the flag -l 500 was added to remove any reads shorter than 500 basepairs. Due to the loud noise in the first 10 base pairs, it was reasonable to crop the start by adding the flag -headcrop 10. 

Because the Illumina short reads, Hi-C reads and RNA-sequences reads showed overall high quality, the decision was made to not trim because trimming is not always better. Too much trimming can lead to important information being removed where for example the coverage decreases. 

# Quality control

Software: FastQC 

After trimming, a FastQC report was produced for the Nanopore long reads again. It showed that 718300 reads (67%) had been removed which is a relatively large amount. This may be an issue if too much information was lost. However, since the lower end of the sequence length has gone from 40 to 500 and the higher end has not changed significantly, it is suggested that many shorter reads were discarded. 

Furthermore, it is clear that the overall quality of the reads has improved. It seemed as the headcrop flag affected the quality the most. This was shown in the "Per base sequence quality" graph where the starting reads quality went from around 10 to 16. 

<img width="582" height="312" alt="Skärmavbild 2026-05-22 kl  14 53 24" src="https://github.com/user-attachments/assets/5a785dae-41b1-4b55-8a45-62ebc6f427ce" />