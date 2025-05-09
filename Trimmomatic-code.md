# Purpose 
This SLURM script performs adapter trimming and quality filtering on paired-end Illumina short reads using Trimmomatic for multiple samples on the UPPMAX Snowy cluster.

SLURM Configuration
```
#!/bin/bash
#SBATCH -A uppmax2025-3-3
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 08:00:00
#SBATCH -M snowy
#SBATCH -J trimmomatic_dna_shortreads
#SBATCH -o %j.out
#SBATCH -e %j.err
#SBATCH --mail-user=gashwat@gmail.com
#SBATCH --mail-type=END,FAIL
```

# Tools & Parameters

| Tool        | Purpose                            | Key Parameters / Options                                        |
| ----------- | ---------------------------------- | --------------------------------------------------------------- |
| Trimmomatic | Adapter removal and read filtering | `ILLUMINACLIP`, `SLIDINGWINDOW:4:20`, `MINLEN:50`, `-threads 8` |

# Input / Output Paths

| Description       | Path                                                                             |
|-------------------|---------------------------------------------------------------------------------|
| Input FASTQ files | `/proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023/DNA_reads/short_reads/`  |
| Output directory  | `/home/asgi0640/Genome_analysis_proj/analyses/01_preprocessing/processed_reads/` |
| Adapter file      | `$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa`                                      |

# Output Files Per Sample

| File Type   | Naming Convention          |
|------------|---------------------------|
| Paired R1  | `SAMPLE_R1_paired.fq.gz`  |
| Unpaired R1 | `SAMPLE_R1_unpaired.fq.gz` |
| Paired R2  | `SAMPLE_R2_paired.fq.gz`  |
| Unpaired R2 | `SAMPLE_R2_unpaired.fq.gz` |

# Complete Script
```
#!/bin/bash
#SBATCH -A uppmax2025-3-3
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 08:00:00
#SBATCH -M snowy
#SBATCH -J trimmomatic_dna_shortreads
#SBATCH -o %j.out
#SBATCH -e %j.err
#SBATCH --mail-user=gashwat@gmail.com
#SBATCH --mail-type=END,FAIL

# Load modules
module load bioinfo-tools
module load trimmomatic

# Define input and output directories
IN_DIR="/proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023/DNA_reads/short_reads"
OUT_DIR="/home/asgi0640/Genome_analysis_proj/analyses/01_preprocessing/processed_reads"
ADAPTERS="$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa"

# Ensure output directory exists
mkdir -p $OUT_DIR

# Loop through each paired-end read set
for R1 in ${IN_DIR}/*_1.fastq.gz
do
    SAMPLE=$(basename ${R1} _1.fastq.gz)
    R2=${IN_DIR}/${SAMPLE}_2.fastq.gz

    echo "Processing $SAMPLE..."

    trimmomatic PE -threads 2 -phred33 \
      $R1 $R2 \
      ${OUT_DIR}/${SAMPLE}_R1_paired.fq.gz ${OUT_DIR}/${SAMPLE}_R1_unpaired.fq.gz \
      ${OUT_DIR}/${SAMPLE}_R2_paired.fq.gz ${OUT_DIR}/${SAMPLE}_R2_unpaired.fq.gz \
      ILLUMINACLIP:${ADAPTERS}:2:30:10 \
      SLIDINGWINDOW:4:20 MINLEN:50
done
```
