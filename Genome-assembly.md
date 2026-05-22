# DNA assembly

Software: Flye

Flye was used to assemble the Nanopore long reads into an assembly consisting of contigs. In the script, the flag -genome_size was set to 40m which was a bit of an overshoot since the real size of chromosome 3 according to the paper is approximately 16 Mbp. Therefore, the flag should have been set to 16m. However, this flag does not affect the final output size of the assembly, but it adjusts hyperparameters used when doing the actual assembly. Perhaps, my assembly got a little bit worse quality due to the miss in the value of the genome size flag but the final output size of my assembly should not have been affected significantly. 

| **Metric** | **My Assembly** |
|---|---:|
| Total length / Assembly size | 11 225 133 bp |
| Number of contigs | 9 |
| Largest contig | 2 746 011 bp |
| N50 | 1 780 704 bp |
| GC content | 41.86% |
| L50 | 3 |

Assembly statistics:

contigs: 9
largest contig: 2746011 bp
The coverage for 8 of the contains is around 400x and 1 of them has a coverage of 85x. These are all good numbers in terms of coverage and makes the assembly reliable. However, since one of the contigs has significantly lower coverage than the others, that region may be of worse quality. The longest contig is shown as circular which might be because the assembler found a repeat in both ends and thereby put them together.

The assembly was visualized in Bandage. 

Bandage:

nodes: 34
edges: 15
total length: 16 419 384
Small nodes in the graph are possibly repeats or transposon elements, such as the ones in the bottom of the page and the ones between longer nodes. Several nodes have edges showing possible connection paths. The connected nodes contain parts of the same reads but the assembler does not have enough information on how to properly connect them.

The bandage graph shows two nodes longer than the longest contig. In the final output, perhaps these nodes have been split into multiple contigs or removed completely which would be two possible reasons to why no contigs that large are found.

<img width="903" height="724" alt="bandage_length" src="https://github.com/user-attachments/assets/6913bbc7-67d8-40ae-aa8a-4c9c8958ac78" />

When looking at the graph colored by depth, almost all nodes have the same nuance of red indicating an even coverage and thereby a stable assembly. However one node is black and has significantly lower coverage than the rest at 112x. This region thereby shows signs of under expression, it increasing the risk of sequence errors and bias in this specific part of the data. With a coverage too low, these parts might not be able to connect and stay in fragments or full genes will be completely missed. On the other hand, if a region would be biased by overrepresentation, multiple copies of the same sequence may be flagged as one sequence when it in reality is a repeat region. 

<img width="903" height="724" alt="bandage_depth" src="https://github.com/user-attachments/assets/9ef911cf-060e-4a7f-a8a2-8de3b1937975" />

# Hi-C scaffolding

Software: YaHS

YaHS was used to create an improved assembly by utilizing available Hi-C data that contain pair-end Hi-C reads. These data give information about which regions are close to each other in a 3D space. The conclusion drawn is that regions with many interactions tend to be closer to each other in the chromosome. YaHS uses that information by mapping Hi-C reads to the assembly with the goal of of ordering contigs and orienting them correctly so that a whole chromosome can be produced. 

As shown in the table below, the overall quality of the assembly increased in terms of structural annotation. This is due to that the largest contig after utilizing the Hi-C data is larger, N50 value is larger and L50 is smaller. As expected, the GC-content is unchanged. However, the total length has increased with 400 basepairs. This length increase can be explained by how the YaHS handles non-overlapping contigs. When YaHS determines that two contigs belong together but lack an overlapping sequence, it bridges them by inserting a gap composed of placeholder base pairs ('N's), as the exact intervening sequence remains unknown. By default, YaHS inserts 100 'N's per merge. This aligns perfectly with the results: the initial 9 contigs were scaffolded into 5 final sequences, requiring exactly 4 merges (\(4 \times 100 = 400\text{ bp}\)), which accounts for the total length difference. 

| Metric | Without Hi-C | With Hi-C |
|---|---:|---:|
| Total length / Assembly size | 11 239 466 bp | 11 239 866 bp |
| Largest contig | 2 749 357 bp | 5 520 096 bp |
| N50 | 1 782 991 bp | 2 749 357 bp |
| GC content | 41.7% | 41.7% |
| L50 | 3 | 2 |