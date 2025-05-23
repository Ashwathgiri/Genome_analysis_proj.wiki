# RNA short reads analysis

## Genome assembly of RNA short reads 

The RNA sequence short reads from Streptomyces rimosus sample against a reference assembly was done using BWA, followed by sorting and indexing similar to what we did on the DNA reads 

## Purpose 
The purpose was to generate sorted, indexed BAM files for each sample which are required for further downstream analysis like feature counts(expression quantification) and  DESeq2(differential expression)

Samtools and bwa was used to perform the aligning process 

## Expression quantification 

The main purpose of this step is to generate a gene-level count matrix from aligned RNA - seq reads for downstream differential expression analysis, the main tool used was featureCounts which was part of the Subread package that was used in the script. The output was ```featurecounts_matrix.txt``` that reflects the raw expression levels of genes across all RNA- seq samples. This output directly serves as an input for differential expression analysis(deseq2)

## Differential Expression Analysis: R7 vs HP126

![image](https://github.com/user-attachments/assets/094ab0c3-74b5-4041-a9a0-1d29d7ca1ea3)

> Summary results of deseq generated on R 

![image](https://github.com/user-attachments/assets/56b0528e-75f5-46c8-8dd7-2dec808d4263)

> Deseq plot generated on R 

Differential expression anlysis identifies genes that show statistically significant changes in expression between two or more biological conditions in this comparison between Streptomyces rimosus strains HP126 (mutant) and R7 (wild type) the DEA helps us identify genes that are upregulated or downregulated. It also provides insights into the genomic consequenes of mutagenesis that applies to our bacterial strain HP126 

# Analysis of the results 
 Deseq2 Summary as stated the total number of genes teseted was 8,407 and Significantly differentially expressed genes (DEGs) are 2,745 in total this is based on the criteria that was set ```padj < 0.05``` and ```|log2FoldChange| ≥ 1```

The volcanic plot from the DESeq 2 analysis provides an overview of the transcriptomix shifts between two experimental conditions – wild type Streptomyces rimosus (R7) and the mutated HP126. The x axis represrnts log2 fold changes which quatifies the magnitude and direction of the expression changes that are seen in the genome, where the positive values indicates upregulation and the negative indicates down regulation. The Y axis shows the -log10 of the adjusted p values, which also helps us capture the statistical significance of the changes. Genes that are significant(differentially expressed) are marked in red which satisfies both a statistical threshold (adjusted p < 0.05) and a meaningful fold change

The dense cluster that is in the central regions of the plot points near to log2FC= 0 which represents genes with no significant changes in expression. In contrast to that the genes thet are further out on the x axis, both left and right, demonstrate a higher rate of expression changes and many are likely to have functional relevance with the HP126 being a hyper producer of oxytetracycline or could possibly indicate morphological alterations. Although these are just assumptions a deeper analysis of these expression would provide us with a relevant solution. Specifically, gene points with log2FC values that exceeds +10 are flagged as artefacts. These high fold changes arise because the RNA-seq reads from both strains were aligned to the R7 reference genome, genes that are present in R7 but deleted or rearranged in HP126 still receive read counts in R7, while showing no counts in HP126. This creates artificially high fold changes for those missing genes, which reflects in their differential expression values. In practice though these values are biologically correct they are still considered as artefacts. Therefore, though The plot effectively highlights transcriptional changes in HP126 it must be read with an awareness of strain specific genomic differences.




 