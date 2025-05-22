## Purpose
This SLURM batch script performs genome polishing for three assemblies using Pilon on the UPPMAX Snowy cluster. Each sample is processed individually, aligning BAM files against initial assemblies to improve sequence quality.

## SLURM Configuration

```
#!/bin/bash
#SBATCH -A uppmax2025-3-3        # Project account
#SBATCH -p core                  # Compute partition
#SBATCH -n 8                     # Reserve 8 CPU cores
#SBATCH -t 2-00:00:00            # Max runtime (2 days)
#SBATCH -M snowy                 # Cluster specification
#SBATCH -J pilon_polish          # Job name
#SBATCH -o %j.out                # Standard output
#SBATCH -e %j.err                # Standard error
#SBATCH --mail-user=gashwat@gmail.com  # Notification email
#SBATCH --mail-type=END,FAIL     # Email on job end or failure
```

# Parameters used

* Threads per sample: 4
* Memory: 16 GB per run
* Input: Assembled genome (FASTA) + mapped reads (BAM)
* Output: Polished genome in current directory


| Sample ID    | Assembly Input Path                     | BAM Input Path                     | Output Directory                          |
|--------------|-----------------------------------------|-------------------------------------|-------------------------------------------|
| SRR24413066  | /bwa_mapping/SRR24413066/assembly.fasta | /bwa_mapping/SRR24413066/aligned_reads.bam | /assembly/polished_assembly/SRR24413066  |
| SRR24413072  | /bwa_mapping/SRR24413072/assembly.fasta | /bwa_mapping/SRR24413072/aligned_reads.bam | /assembly/polished_assembly/SRR24413072  |
| SRR24413081  | /bwa_mapping/SRR24413081/assembly.fasta | /bwa_mapping/SRR24413081/aligned_reads.bam | /assembly/polished_assembly/SRR24413081  |

# Complete Script 

```
#!/bin/bash
#SBATCH -A uppmax2025-3-3        
#SBATCH -p core                  
#SBATCH -n 4                     
#SBATCH -t 2-00:00:00            
#SBATCH -M snowy                 
#SBATCH -J pilon_polish          
#SBATCH -o %j.out               
#SBATCH -e %j.err                
#SBATCH --mail-user=gashwat@gmail.com  
#SBATCH --mail-type=END,FAIL     


# Load required modules
module load bioinfo-tools
module load Pilon

# Sample 1: SRR24413066
cd /proj/uppmax2025-3-3/nobackup/work/assembly/polished_assembly/SRR24413066
java -Xmx16G -jar $PILON_HOME/pilon.jar \
  --genome /proj/uppmax2025-3-3/nobackup/work/ashwath/bwa_mapping/SRR24413066/assembly.fasta \
  --frags  /proj/uppmax2025-3-3/nobackup/work/ashwath/bwa_mapping/SRR24413066/aligned_reads.bam \
  --output polished_sequence \
  --threads 4

# Sample 2: SRR24413072
cd /proj/uppmax2025-3-3/nobackup/work/assembly/polished_assembly/SRR24413072
java -Xmx16G -jar $PILON_HOME/pilon.jar \
  --genome /proj/uppmax2025-3-3/nobackup/work/ashwath/bwa_mapping/SRR24413072/assembly.fasta \
  --frags  /proj/uppmax2025-3-3/nobackup/work/ashwath/bwa_mapping/SRR24413072/aligned_reads.bam \
  --output polished_sequence \
  --threads 4

# Sample 3: SRR24413081
cd /proj/uppmax2025-3-3/nobackup/work/assembly/polished_assembly/SRR24413081
java -Xmx16G -jar $PILON_HOME/pilon.jar \
  --genome /proj/uppmax2025-3-3/nobackup/work/ashwath/bwa_mapping/SRR24413081/assembly.fasta \
  --frags  /proj/uppmax2025-3-3/nobackup/work/ashwath/bwa_mapping/SRR24413081/aligned_reads.bam \
  --output polished_sequence \
  --threads 4

```
## Results and observation

Following the pipeline workflow, I first processed the Illumina reads through quality control and trimming steps to ensure clean input data. These refined reads were then aligned against our long-read Flye assembly using BWA's mapping algorithm. The resulting alignments served as the foundation for genome polishing with Pilon, which should correct small errors like single-base mismatches and minor indels by capitalizing on Illumina's high sequencing accuracy.

One minor drawback is that a .changes file wasn't generated because on further analysis we would be able to distinguish if there was no significant changes. If generated we could have seen the visual changes in the summary text that was provided by pilon

For all three bacterial strains - HP126 (SRR24413066), R7 (SRR24413072), and DV3 (SRR24413081) - this polishing helped generate improved genome sequences (```polished_sequence.fasta```) that represent our final, assemblies. These polished genomes are later used for multiple downstream analyses:

• Assembly validation through QUAST's comprehensive metrics
• Detailed genome comparisons using MUMmer's alignment capabilities
• Complete gene annotation via PROKKA
• Visual comparative genomics with ACT combined with R

The polished assemblies also enable RNA-seq analysis in the parallel pipeline branch, where they provide the reference framework for accurate transcript alignment and subsequent differential expression analysis with DESeq2. This integrated approach ensures both structural and functional genomic insights are derived from the most accurate possible genome sequences.