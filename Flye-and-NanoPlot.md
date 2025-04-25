#!/bin/bash
#SBATCH -A uppmax2025-3-3                 # Project ID
#SBATCH -p core                           # Partition to use
#SBATCH -n 8                              # Number of cores
#SBATCH -t 24:00:00                       # Runtime (24 hours)
#SBATCH -M snowy                          # Use Snowy node
#SBATCH -J flye_assembly_and_nanoplot     # Job name
#SBATCH -o %j.out                         # STDOUT (%j = job ID)
#SBATCH -e %j.err                         # STDERR (%j = job ID)
#SBATCH --mail-user=gashwat@gmail.com     # Email notifications
#SBATCH --mail-type=END,FAIL

# Load modules
module load bioinfo-tools

module load Flye

module load NanoPlot

# ---------------------
# Step 1: Assembly with Flye
# ---------------------
flye --nano-raw /proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023/DNA_reads/SRR24413066.fastq.gz \
     --out-dir /proj/uppmax2025-3-3/nobackup/work/ashwath/assembly/SRR24413066 \
     --genome-size 9.6m \
     --threads 8

# ---------------------
# Step 2: Quality Control with NanoPlot
# ---------------------
NanoPlot --fastq /proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023/DNA_reads/SRR24413066.fastq.gz \
         -o /home/asgi0640/Genome_analysis_proj/analyses/01_preprocessing/nanoplot/SRR24413066

NanoPlot --fastq /proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023/DNA_reads/SRR24413072.fastq.gz \
         -o /home/asgi0640/Genome_analysis_proj/analyses/01_preprocessing/nanoplot/SRR24413072

NanoPlot --fastq /proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023/DNA_reads/SRR24413081.fastq.gz \
         -o /home/asgi0640/Genome_analysis_proj/analyses/01_preprocessing/nanoplot/SRR24413081


Tool | Purpose | Notes
-- | -- | --
Flye | Long-read de novo genome assembly | Optimized for Nanopore reads
NanoPlot | QC visualization of raw FASTQ files | Produces length distribution, quality plots, etc.

Output Structure
Assembly output:
/proj/uppmax2025-3-3/nobackup/work/ashwath/assembly

NanoPlot output (QC):

/home/asgi0640/Genome_analysis_proj/analyses/01_preprocessing/nanoplot/SRR24413066/

/home/asgi0640/Genome_analysis_proj/analyses/01_preprocessing/nanoplot/SRR24413072/

/home/asgi0640/Genome_analysis_proj/analyses/01_preprocessing/nanoplot/SRR24413081/



