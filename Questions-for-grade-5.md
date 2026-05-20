**Assembly with Hi-C Data**
1. What major limitation of short reads does Nanopore overcome? 

Short reads are generally less informative than longer reads when creating the foundation of an assembly. They can also cause confusion during assembling since additional incorrect possibilities of assembly will be included. If for example, a read shorter which represents only a fragment of a particular repetitive region is present during assembly, it is hard for the software to decide in what copy of the repetitive region the fragment belongs to. However Nanopore's long reads may span full repetitive regions and can connect distant parts of the genome at a much larger extent than short reads. This allows for a more contiguous assembly with solved repetitive regions. 

2. How can you tell from Hi-C data if two parts of a chromosome have been joined together? 

By visualizing the results in a Hi-C heatmap, two correctly joined regions will show a strong interaction signal along the diagnonal because the diagonal shows where the assembly aligns with itself. Furthermore, it will show a smooth decay the further away you go because a correctly assembled genome will show that the larger the distance between two parts of the genome, the less contacts are detected between them. However, if the software has assembled incorrectly, it will be visualized in the heatmap by showing an abrupt drop or a complete gap in the interaction signal directly on the diagonal and also strong dots far away from the diagonal. This could be for example if two very distant parts without any Hi-C connections have been joined together or if two parts had strong interactions but ended up far away from each other. 

3. What if you try to assemble a scaffold using Hi-C data alone? 

Generally, Hi-C data are not ideal for assembling a full scaffold. This is due to that it only gives information about spatial proximity and nothing clear and reliable about any nucleotide overlap. Therefore, Hi-C scaffolding is a better option to use when contigs are already made and they are to be scaffolded so that the Hi-C scaffolder does not have to be responsible for the genome sequence. 

4. What is the size of the largest contig in your assembly with Hi-C data? How does it compare to your assembly without Hi-C data? 

As shown in the table below, the overall quality of the assembly increased in terms of structural annotation. This is due to that the largest contig after utilizing the Hi-C data is larger, N50 value is larger and L50 is smaller. As expected, the GC-content is unchanged. However, the total length has increased with 400 basepairs. This length increase can be explained by how the YaHS handles non-overlapping contigs. When YaHS determines that two contigs belong together but lack an overlapping sequence, it bridges them by inserting a gap composed of placeholder base pairs ('N's), as the exact intervening sequence remains unknown. By default, YaHS inserts 100 'N's per merge. This aligns perfectly with the results: the initial 9 contigs were scaffolded into 5 final sequences, requiring exactly 4 merges (\(4 \times 100 = 400\text{ bp}\)), which accounts for the total length difference. 

| Metric | Without Hi-C | With Hi-C |
|---|---:|---:|
| Total length / Assembly size | 11 239 466 bp | 11 239 866 bp |
| Largest contig | 2 749 357 bp | 5 520 096 bp |
| N50 | 1 782 991 bp | 2 749 357 bp |
| GC content | 41.7% | 41.7% |
| L50 | 3 | 2 |

**Assembly Evaluation with Merqury**
1. What is a k-mer and why is it useful in assembling genomes? 

A k-mer is a DNA sequence of length k and these are used in the way that a sequence or a full assembly is divided into into these short overlapping fragments to find information about the quality of the assembly. They can be used to find the sequencing coverage, where correctly sequenced parts would be found in many k-mers whereas incorrect parts would only be found on a few k-mers. They can also help with connecting the right overlapping sequences between two reads during assembly. Finally, what has been done during this project, k-mers are a great way of evaluating an assembly without the need of a reference genome. 

2. What does your k-mer distribution look like? Is it different from your expectations? 

A large peak is found to the left which could represent sequencing errors, incorrect k-mers and possible noise in the data. This is expected in raw sequencing data. There is a large peak at approximately 300x coverage, which shows the true genomic k-mers that are supported by many reads. It can be seen that the red Pilon curve is higher and sharper/concentrated than the gray raw reads curve. This shows that after polishing, the consensus accuracy has improved, which is expected. 

<img width="1800" height="1500" alt="run1 spectra-asm fl" src="https://github.com/user-attachments/assets/406eb3a4-78e2-4daa-b50f-b8d51d4fee3f" />

3. Why does Merqury use raw reads and not the assembly as “ground truth”? 

Merqury uses raw reads because the represent the original data whereas using the assembly would be a bit biased. This is because the assembly would be considered the "truth" and incorrectly sequenced parts would be considered correct and missing regions would not be detected. The raw reads work as an unseen validation set that Merqury can use. Here, it must be assumed that the raw reads represent the true sequences where the sequencing errors have a low frequency. Therefore, it is a good option to use short reads when running Merqury as they have much lower error rate than long reads. 

4. Why is choosing k important? 

Choosing the right k is crucial because it allows for the preferred specificity, sensitivity and computational load. Using a k that is too small will result in a lot of short fragments where many of them will not be unique. Because of that, it will be hard to distinguish repetitive regions and false overlaps may occur. On the other hand, if k is too large, one sequencing error will occur on multiple k-mers making them incorrect. Since the k-mers are so long, the probability of getting high coverage for a sequence is smaller, which will lead to the software detecting it as noise. 
