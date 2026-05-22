# Short reads mapping

Software: BWA

BWA was used to map the Illumina short reads to the assembly produced with Nanopore long reads by the assembler Flye. Since short reads generally have lower error rate than long reads, they are in the next step with Pilon used to polish the assembly by removing small scale errors in the nucleotide sequence. 

# Polishing

Software: Pilon

When the short reads had been mapped to the assembly, Pilon performed the polishing by scanning each position in the assembly. With the help of the high-accuracy Illumina short reads, the polisher corrected mismatches and indels to output a final assembly with higher quality. 

An ideal output from the genome assembly would be one contig for each chromosome, which in this case should result in one contig since we are only working with chromosome 3. However, that scenario might not be completely reasonable because of repetitive regions, sequencing errors and uneven coverage. If a repetitive region is longer than a read, it is hard to assemble because the repetitive regions may collapse into one read assuming the region is not repetitive. The uneven coverage can occur due to a pCR amplification bias where some regions of the genome is more heavily sequenced. My assembly obtained nine contigs which with relatively large sizes, resulting in a rather good assembly.

The Pilon assembly was evaluated using QUAST, BUSCO and Merqury. Find more information about that under the tab _Annotation_. 

# Genome masking

Software: RepeatMasker

RepaetModeler and RepeatMasker ere used together to mask the polished genome. Firstly, a database was created for my assembly so that RepeatModeler could perform de novo repeat discovery. It went through the assembly and found repetitive sequences. The flag -LTRStruct was used specifically to search for Long Terminal Repeat (LTR) retrotransposons since they are very common in moss species. A library of the assembly's repeat families was created and used by RepeatMasker to mask the specific regions in the assembly. Softmasking was used by adding the flag -xsmall because then the masked regions would still be visible but in lowercase. It was important to keep the whole assembly because masked regions can carry crucial information that is needed in later steps, for example they can give hints on where a gene ends because we know where a repetitive region starts. Finally, approximately 15% of the genome was masked and the different types of identified repetitive regions are found in the image below. 

<img width="1254" height="1254" alt="repeat_plot" src="https://github.com/user-attachments/assets/7422a73a-df17-4799-bfda-86d52d4b9fdb" />