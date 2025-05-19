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

# Flye Assemmbly Analysis 

Using the Flye assembler to generate long-read assemblies for three Streptomyces rimosus strains: SRR24413066, SRR24413072, and SRR24413081. Below are the results based on contig structure, length, and read coverage.

## Contig Length Distribution

<img width="1440" alt="Screenshot 2025-05-19 at 3 16 38 AM" src="https://github.com/user-attachments/assets/b1e8d319-344d-4617-90e3-564ec82d045f" />


* SRR24413072 has the most contiguous assembly with a single dominant contig (contig_3) of ~9.35 Mb.

* SRR24413066 and SRR24413081 both have 4 contigs, with their largest contigs being ~7 Mb.

* Smaller contigs likely represent repeat regions, accessory elements, or incomplete sequences.

## Contig Coverage

<img width="1440" alt="Screenshot 2025-05-19 at 3 16 52 AM" src="https://github.com/user-attachments/assets/fff98523-bc58-47fc-9ba5-2c3fbb12e4ff" />

* Coverage is highest in SRR24413072 (average ~302×), followed by SRR24413066 (~230×) and SRR24413081 (~175×).

* Some small contigs (e.g., contig_3 and contig_4 in SRR24413081) show elevated coverage, often indicative of repeat-rich regions.

## Repeat Region Summary

From the flye output, we can identify contigs labeled as repeat regions in Flye output

| Strain       | Repeat Contig | Length (bp) | Coverage |
|--------------|---------------|-------------|----------|
| SRR24413066  | contig_3      | 550,785     | 340×     |
| SRR24413081  | contig_3      | 1,032,000   | 197×     |
| SRR24413081  | contig_4      | 550,827     | 291×     |

# Nanoplot QC

## Nanoplot Image analysis 

### Strain: SRR24413066

1. Histogram of read lengths

<img width="687" alt="Screenshot 2025-05-19 at 3 46 19 AM" src="https://github.com/user-attachments/assets/b997a927-22ed-4634-a4d8-50afe14e237c" />

> Shows most reads fall between 1 kb and 12 kb, with a peak around 5–6 kb. Long-tail distribution extending to ~68 kb.
