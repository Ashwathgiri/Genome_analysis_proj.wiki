# Purpose
This script performs de novo genome assembly using Flye on Nanopore reads, followed by quality control visualization with NanoPlot for three Streptomyces samples on the UPPMAX Snowy cluster.

# SLURM Configuration

```
#!/bin/bash
#SBATCH -A uppmax2025-3-3
#SBATCH -p core
#SBATCH -n 8
#SBATCH -t 1-00:00:00
#SBATCH -M snowy
#SBATCH -J flye_nanoplot
#SBATCH -o %j.out
#SBATCH -e %j.err
#SBATCH --mail-user=gashwat@gmail.com
#SBATCH --mail-type=END,FAIL

```

# Tools & Parameters

| Tool     | Purpose                             | Parameters / Notes                         |
| -------- | ----------------------------------- | ------------------------------------------ |
| Flye     | Long-read de novo genome assembly   | `--nano-raw`, `--genome-size`, `--threads` |
| NanoPlot | QC visualization of raw FASTQ files | `--fastq`, output directory per sample     |

# Input / Output Paths

| Sample ID   | Raw FASTQ Path                                                 | Assembly Output Directory                     | NanoPlot Output Directory                                                  |
|-------------|----------------------------------------------------------------|-----------------------------------------------|----------------------------------------------------------------------------|
| SRR24413066 | `/Genome_Analysis/2_Beganovic_2023/DNA_reads/SRR24413066.fastq.gz` | `/nobackup/work/ashwath/assembly/SRR24413066` | `/home/asgi0640/Genome_analysis_proj/analyses/01_preprocessing/nanoplot/SRR24413066` |
| SRR24413072 | `/Genome_Analysis/2_Beganovic_2023/DNA_reads/SRR24413072.fastq.gz` | —                                             | `/home/asgi0640/Genome_analysis_proj/analyses/01_preprocessing/nanoplot/SRR24413072` |
| SRR24413081 | `/Genome_Analysis/2_Beganovic_2023/DNA_reads/SRR24413081.fastq.gz` | —                                             | `/home/asgi0640/Genome_analysis_proj/analyses/01_preprocessing/nanoplot/SRR24413081` |

# Complete Script

```
#!/bin/bash
#SBATCH -A uppmax2025-3-3
#SBATCH -p core
#SBATCH -n 4
#SBATCH -t 1-00:00:00
#SBATCH -M snowy
#SBATCH -J flye_nanoplot
#SBATCH -o %j.out
#SBATCH -e %j.err
#SBATCH --mail-user=gashwat@gmail.com
#SBATCH --mail-type=END,FAIL

# Load required modules
module load bioinfo-tools
module load Flye
module load NanoPlot

# Step 1: Flye Assembly for SRR24413066
flye --nano-raw /proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023/DNA_reads/SRR24413066.fastq.gz \
     --out-dir /proj/uppmax2025-3-3/nobackup/work/ashwath/assembly/SRR24413066 \
     --genome-size 9.6m \
     --threads 4

# Step 2: NanoPlot QC for all three samples

NanoPlot --fastq /proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023/DNA_reads/SRR24413066.fastq.gz \
         -o /home/asgi0640/Genome_analysis_proj/analyses/01_preprocessing/nanoplot/SRR24413066

NanoPlot --fastq /proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023/DNA_reads/SRR24413072.fastq.gz \
         -o /home/asgi0640/Genome_analysis_proj/analyses/01_preprocessing/nanoplot/SRR24413072

NanoPlot --fastq /proj/uppmax2025-3-3/Genome_Analysis/2_Beganovic_2023/DNA_reads/SRR24413081.fastq.gz \
         -o /home/asgi0640/Genome_analysis_proj/analyses/01_preprocessing/nanoplot/SRR24413081

```

