# Trimming Illumina Short Reads with Trimmomatic

This SLURM batch script performs adapter removal and quality trimming on **paired-end Illumina reads** using **Trimmomatic** on the UPPMAX Snowy cluster.

---

## Steps Performed

1. Load required UPPMAX modules: `bioinfo-tools`, `trimmomatic`  
2. Define input and output directories and the adapter file path  
3. Loop through all paired-end read files ending with `_1.fastq.gz`  
4. Automatically match corresponding `_2.fastq.gz` files  
5. Run **Trimmomatic** in paired-end mode with:
   - Adapter clipping
   - Sliding window quality trimming
   - Minimum length filtering  
6. Output both **paired** and **unpaired** reads for each sample

---

## SLURM Script

```bash
#!/bin/bash
#SBATCH -A uppmax2025-3-3
#SBATCH -p core
#SBATCH -n 8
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

# Paths
IN_DIR="/proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023/DNA_reads/short_reads"
OUT_DIR="/home/asgi0640/Genome_analysis_proj/analyses/01_preprocessing/processed_reads"
ADAPTERS="$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa"

# Create output directory if it doesn't exist
mkdir -p $OUT_DIR

# Loop through paired-end files
for R1 in ${IN_DIR}/*_1.fastq.gz
do
    SAMPLE=$(basename ${R1} _1.fastq.gz)
    R2=${IN_DIR}/${SAMPLE}_2.fastq.gz

    echo "Processing $SAMPLE..."

    trimmomatic PE -threads 8 -phred33 \
      $R1 $R2 \
      ${OUT_DIR}/${SAMPLE}_R1_paired.fq.gz ${OUT_DIR}/${SAMPLE}_R1_unpaired.fq.gz \
      ${OUT_DIR}/${SAMPLE}_R2_paired.fq.gz ${OUT_DIR}/${SAMPLE}_R2_unpaired.fq.gz \
      ILLUMINACLIP:${ADAPTERS}:2:30:10 \
      SLIDINGWINDOW:4:20 MINLEN:50
done



