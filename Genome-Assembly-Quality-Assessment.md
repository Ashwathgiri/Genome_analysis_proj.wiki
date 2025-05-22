# BWA alignment

##A short brief

In this step, I performed read alignment using the BWA-MEM algorithm to evaluate how well the Illumina paired-end reads map back to their respective draft assemblies. BWA (Burrows-Wheeler Aligner) is a fast and efficient tool for aligning short reads to a reference genome, and it is commonly used in genome assembly and polishing workflows.

For each sample, the draft genome assembly was first indexed using bwa index. Then, paired-end reads were aligned to the indexed reference with bwa mem, generating a .sam file containing all alignment information. This SAM file was subsequently converted to a .bam file (a binary, compressed version), sorted by genomic coordinates using samtools sort, and indexed using samtools index.

The outputs generated for each sample include:

```aligned_reads.sam```: The raw alignment file.

```aligned_reads.bam```: The compressed version of the alignment.

```aligned_reads_sorted.bam```: A sorted BAM file, ready for downstream analysis.

```aligned_reads_sorted.bam.bai```: The index file, allowing quick access for tools like Pilon.

These outputs are essential for evaluating mapping quality and for subsequent polishing of the assembly using tools like Pilon. Proper mapping ensures that the reads align accurately to the assembly, which is a critical step before assessing variants or correcting errors in the genome.

## Analysis and observation

Once this process was completed a  ```mapping_stats.txt``` file was generated to check the mapping status this gave us the following results 

![image](https://github.com/user-attachments/assets/f5c2cbd0-5ea6-4d27-8ebf-94c9899e042d)

![image](https://github.com/user-attachments/assets/0e56d853-5315-4cf3-804a-24191bff7194)

![image](https://github.com/user-attachments/assets/7e7d3158-c966-4c0b-a9e8-7e8cac7bec8e)

### Table summary 

| Sample ID   | Strain Name | Total Reads | Mapped Reads | Mapping Rate | Properly Paired |
|-------------|-------------|-------------|--------------|--------------|-----------------|
| SRR24413066 | Hp126       | 2,158,728   | 2,158,610    | 99.99%       | 99.90%          |
| SRR24413072 | R7          | 2,572,716   | 2,572,668    | 100.00%      | 99.91%          |
| SRR24413081 | DV3         | 1,934,518   | 1,934,444    | 100.00%      | 99.90%          |

## Interpretations 

The sequencing data revealed great alignment quality across all three bacterial strains, with exceptional mapping rates virtually, to their respective genome assemblies. Both the HP126 and DV3 strains demonstrated particularly robust pairing statistics, suggesting their draft assemblies maintain excellent structural consistency. These high alignment percentages - essentially 100% for R7 and DV3, and 99.99% for HP126 indicates that the assemblies accurately represent the actual genomes. This mapping results provide an ideal starting point for subsequent genome refinement using tools like Pilon and enable reliable comparative genomics studies between the strains. The consistently strong pairing metrics (all above 99.9%) further confirm the integrity of these genomic reconstructions, giving tje confidence in their biological accuracy for future analyses.











