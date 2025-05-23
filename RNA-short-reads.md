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

This indicated that there is a higher degree of transcriptional difference between the two strains R7 and HP126 

A volcano plot was also generated for further analysis from the image we can interpret that a large cluster of red points that shows many genes with string DE, the expression changes are both upregulated and downregulated indicating widespread transcriptional changes. Also a few genes(>10) have extreme fold changes which either suggest strong activation or suppression. If we can have assumptions based on our results the significant DEGs may include genes involved in transport, stress response, or regulatory control, and the upregulated genes in HP126 might indicate pathways that are involved in the mutation that helps in the excessive production of oxytetracycline but these are mere assumptions with more expression analysis we might have an answer. 



 