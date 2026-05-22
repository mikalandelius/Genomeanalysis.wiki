# Structural annotation

Software: BRAKER3

The software BRAKER3 used the .bam file which aligned RNA-seq data to the assembly together with protein database data to find exact boundaries of genes. Finally, the software outputted a .gtf file containing a list of all detected predictions with their exact locations in the genome. 

BRAKER predicts:

- protein-coding genes
- exons
- introns
- CDS regions
- transcripts (mRNA)
- start/stop codons

| Feature | My Assembly | Paper's chr3 Assembly |
|---|---:|---:|
| Predicted genes | 1 775 | 2 580 |
| Transcripts | 2 083 | 2 787 |
| CDS | 14 019 | 14 364 |
| Exons | 14 019 | 0 |

Overall, my assembly detects fewer genomic features than the public assembly, especially for predicted genes and transcripts. This difference is likely due to the lower completeness and higher fragmentation of my assembly, which may have caused some genes to be partially assembled or missed entirely during annotation. The CDS counts are more similar between the two assemblies, suggesting that many coding regions were still recovered even though the overall gene models were less complete.

The reason my assembly has the same number of exons and CDS regions is likely because the annotation pipeline predicted only coding exons. This results in identical counts. The paper reporting 0 exons does most likely not mean that the chromosome lacks exons. Instead, exon features were probably not included in the annotation file or were not counted during feature extraction. 

# Functional annotation

Software: eggNOG-mapper

The software eggNOG-mapper used the gene predictions given by BRAKER to perform the functional analysis of the genes. The predicted genes were searched against the large eggNOG database to classify a gene to its corresponding gene function. EggNOG-mapper works by first searching for orthologs to the given gene. When a match is found, the gene saves all the biological information available for the ortholog, such as GO terms, KEGG pathways and COG categories. Finally, the software outputs a list of genes with their corresponding functional labels.  

eggNOG-mapper predicts for each gene predicted by BRAKER:

- functional descriptions
- orthologs
- Gene Ontology (GO) terms
- KEGG metabolic pathways
- protein family classifications

eggNOG-mapper:

Annotated genes: 1290
Uncharacterized genes: 1
GO terms: 601
KEGG annotations: 667
PFAM domains: 1165

When looking at a small sample, small E-values such as 2.05e-157 were found which indicate confidence in sequence similarity with other already known proteins. The high PFAM value shows strong support from conserved protein domains. 1290 of 1775 genes are annotated which corresponds to 485 genes (73%). 1165 (90%) of the annotated genes have PFAM domains which is a relatively high share. This is good since conserved protein regions make the predictions more confident. 

[cog_plot.pdf](https://github.com/user-attachments/files/28151533/cog_plot.pdf)