**Assembly with Hi-C Data**
1. What major limitation of short reads does Nanopore overcome? 

Short reads are generally less informative than longer reads when creating the foundation of an assembly. They can also cause confusion during assembling since additional incorrect possibilities of assembly will be included. If for example, a read shorter which represents only a fragment of a particular repetitive region is present during assembly, it is hard for the software to decide in what copy of the repetitive region the fragment belongs to. However Nanopore's long reads may span full repetitive regions and can connect distant parts of the genome at a much larger extent than short reads. This allows for a more contiguous assembly with solved repetitive regions. 

2. How can you tell from Hi-C data if two parts of a chromosome have been joined together? 

By visualizing the results in a Hi-C contact map 

ANSWER WHEN CONTACT MAP IS DONE

"You examine the Hi-C contact map.
Correctly joined regions show:
a strong interaction signal near the diagonal,
smooth decay of contacts with increasing distance.
If two regions are incorrectly joined:
there may be an abrupt drop in interaction frequency,
weak contacts across the join,
or unusual off-diagonal interaction patterns.
In other words:
A true chromosomal join is supported by many Hi-C contacts between neighboring regions, while a false join shows weak or inconsistent interaction signals" - C

3. What if you try to assemble a scaffold using Hi-C data alone? 

Generally, Hi-C data are not ideal for assembling a full scaffold. This is due to that it only gives information about spatial proximity and nothing clear and reliable about any nucleotide overlap. Therefore, Hi-C scaffolding is a better option to use when contigs are already made and they are to be scaffolded so that the Hi-C scaffolder does not have to be responsible for the genome sequence. 

4. What is the size of the largest contig in your assembly with Hi-C data? How does it compare to your assembly without Hi-C data? 

Total length: 11 239 866
Largest contig: 5 520 096
Number of contigs: 5
N50: 2 749 357
L50: 2

**Assembly Evaluation with Merqury**
1. What is a k-mer and why is it useful in assembling genomes?
2. What does your k-mer distribution look like? Is it different from your expectations?
3. Why does Merqury use raw reads and not the assembly as “ground truth”?
4. Why is choosing k important?