# RNA mapping

Software: STAR

STAR was used to align the RNA-seq reads to the polished assembly which was outputted from Pilon. One .BAM alignment file was produced for each RNA-sample, which means 3 control files and 3 heat treated files. 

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

When visualizing the coverage in igv by aligning the RNA-seq reads to my assembly, the coverage throughout the whole chromosome is found to vary. There are certain peaks where the gene expression is high and there are also other areas where the gene expression is non-existent. This is expected as not all genes on a chromosome are expressed at the same time. When comparing the control samples with the heat treated samples, the coverage patterns of their tracks look very similar with only several parts where they differ. This thereby suggests that the gene expression is not affected very much by the heat but until those kinds of conclusions can be drawn, further analyses are to be made where more clear statistics can be presented and compared between the two conditions. 

As visualized in the igv plot, the replicates show overall similar coverage patterns across chromosome 3, indicating good consistency between samples. However, Heat_treated_2 seems to have a generally lower expression throughout the whole chromosome when comparing with the other replicates within the condition but also with the control condition samples. 

<img width="1150" height="702" alt="coverage_igv" src="https://github.com/user-attachments/assets/db854fae-344c-47d8-96fc-6beb676e7c16" />

# Reads counting

Software: FeatureCounts

During this step, the mapped reads from STAR were inputted together with the .gtf file given by BRAKER which contains information about all predicted genes and their corresponding position on the assembly that the STAR output files were mapped against. FeatureCounts summed all read counts from the six .BAM files for each gene. 

As shown in the histogram below, a large pole to the left is shown that visualizes how there is a large number of genes that are not expressed or expressed very weakly on chromosome 3. This is expected since not all genes on chromosome 3 will be expressed at the same time. In the area of the x-axis going from approximately 2.5 to 4, there is a relatively large number of genes expressed. Because of the log-scale, this means that around 300 to 10 000 counts are found for each of these genes. 

Metrics: 
- Expressed genes (>10 counts): 1 334 
- Total genes: 1 775 
- Percentage expressed: 75.15%

I have chosen 10 counts as cutoff value which means that all genes with 10 or higher counts are interpreted as expressed. This value was chosen because it is the same value that was used for creating the filtration step when running DESeq2. As mentioned above, approximately 75% of all genes on chromosome 3 were expressed in at least one of the samples. 

<img width="1000" height="800" alt="counts_histogram" src="https://github.com/user-attachments/assets/9f4db536-6e6a-498f-915a-8dd4b57033be" />

# Differential expression

Software: DESeq2

The software DESeq2 used the count matrix from FeatureCounts to explore if there were any significant differences between the gene expression of the two conditions heat treated and control. Furthermore, the specific genes that differ between the condition could be found. This would help with identifying if there were certain genes or gene groups that are active during heat pressure. 

As visualized in the PCA plot, the heat treated samples clearly cluster together in the bottom right corner. However, only two of the control samples cluster together in the bottom left corner whereas the third one is an outlier far away from both clusters in the top. This outlier could be due to biological or technical variation, but also because the RNA-seq data was only mapped to chromosome 3. Since the two clusters in the bottom separate clearly along the x-axis, the conclusion can be drawn that the gene expressions differ significantly between the two conditions. Additionally, the tight cluster of heat treated samples show high consistency and good reproducibility which indicate real and significant results. 

The volcano plot shows many differentially expressed genes, both unregulated and down regulated ones. This infers that the applied heat may affect gene expression. However, further analyses must be done on specific genes before any conclusions can be drawn. 

<img width="2400" height="1800" alt="PCA_plot" src="https://github.com/user-attachments/assets/27ee6afc-7299-44b9-a3b5-e390c448b5e7" />
<img width="2400" height="1800" alt="volcano_plot" src="https://github.com/user-attachments/assets/f24a2a22-8757-4991-a3f0-5b7d9909e769" />

The results were sorted by adjusted p-value (padj). This was chosen because it prioritizes the genes with the highest statistical significance while also checking for the false discovery rate when doing multiple tests as in this case with multiple groups. That is done by taking into account that when something is tested multiple times, the chance of that individual sample performing well randomly is higher with multiple tries. 