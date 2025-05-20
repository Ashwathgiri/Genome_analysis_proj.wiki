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

2. Read Length vs Quality (Dot Plot)

<img width="755" alt="Screenshot 2025-05-19 at 8 35 25 PM" src="https://github.com/user-attachments/assets/7a235d57-b332-4eb9-a648-ee4699dede49" />

> Dense clustering of reads with Q13–Q15 between 5–10 kb - Long reads (>30 kb) show wider quality variability

3. KDE Plot (Read Length vs Quality)

<img width="757" alt="Screenshot 2025-05-19 at 8 38 04 PM" src="https://github.com/user-attachments/assets/7ee37cf5-69f9-4369-aa7e-0192ee6f943d" />


> Highest density near Q14 and 6–9 kb - Smooth quality distribution without severe degradation

### Strain: SRR24413072

1. Histogram of Read Lengths

<img width="707" alt="Screenshot 2025-05-19 at 8 50 35 PM" src="https://github.com/user-attachments/assets/fb7370a6-d614-4626-8ddd-f1e08b6bed6e" />

> Peak between 6–8 kb - Long reads up to ~72 kb observed

2. Read Length vs Quality (Dot Plot)

<img width="674" alt="Screenshot 2025-05-19 at 8 59 57 PM" src="https://github.com/user-attachments/assets/aeb5fe65-f283-4a0f-8d4a-4234270001d2" />

> Core read cluster: Q13–14, length ~5–10 kb - A few long reads show reduced Q-scores

3. KDE Plot

<img width="671" alt="Screenshot 2025-05-19 at 9 00 42 PM" src="https://github.com/user-attachments/assets/c7505697-dfd8-4f01-8b20-cde35e421d7a" />

> Smooth, strong signal in high-quality mid-length reads - Clear high-quality basecalling throughout dataset

###Strain: SRR24413081

1. Histogram of Read Lengths

<img width="440" alt="Screenshot 2025-05-19 at 9 09 01 PM" src="https://github.com/user-attachments/assets/5cc501fc-f77a-4c45-a171-9ecef465ba69" />


> Broader distribution; peak at ~6–7 kb - Long reads extend to ~57 kb

2. Read Length vs Quality (Dot Plot)

<img width="672" alt="Screenshot 2025-05-19 at 9 09 37 PM" src="https://github.com/user-attachments/assets/ead08d86-b28a-4ec8-917c-5eda7f61c5b8" />

> Quality remains stable (Q14) for reads 5–10 kb - Noticeable drop in Q-score for reads >30 kb

3. KDE Plot

<img width="673" alt="Screenshot 2025-05-19 at 9 10 09 PM" src="https://github.com/user-attachments/assets/533ed745-92f0-4c7a-aa46-b42e5f711505" />

>Consistent basecalling quality across high-yield region

## Complete analysis 

Nanopore sequencing data for these three Streptomyces rimosus strains, SRR24413066, SRR24413072, and SRR24413081 was carried out, a few key patterns stood out. With nanoplot we can get a clear picture of read lengths, quality scores, and overall sequencing performance. Out of many plots that were generated only these plots were focused on.

The read length distributions followed the usual long-read trends, but each strain had its own quirks. SRR24413066 had most of its reads in the 1–12 kb range, with a noticeable peak around 5–6 kb. SRR24413072 was comparatively better not only did it have a broader spread of reads (peaking at 6–8 kb), but it also had some impressive long reads, stretching beyond 70 kb. SRR24413081, meanwhile, had a higher average read length (~7.7 kb) but fewer of those ultra-long outliers compared to SRR24413072.

Quality-wise, all three datasets held up well. The scatter plots showed tight clusters of high-quality reads (Q13–15) in that sweet spot of 5–10 kb. Sure, the really long reads (up to ~72 kb) took a slight hit in quality (Q10–12), but that’s pretty typical for ultra-long Nanopore reads. SRR24413081 had a bit more variability in quality for those extended reads, but the bulk of the data was still solid.
The KDE plots backed this up—clean, single-peaked distributions centered around Q14 and read lengths of 6–9 kb. SRR24413081’s curve leaned a little more toward longer reads, which makes sense given its higher average length, but without sacrificing much quality.

So, what’s the takeaway? SRR24413072 strain was better performing, good quality, solid read lengths, and the highest yield. SRR24413081, while it had fewer reads overall, boasted better average length and N50, which could mean smoother assembly down the line. And crucially, all three datasets looked clean enough for assembly and polishing, with no red flags.

# Nanostats summary

##  Sample Results

### SRR24413066
```text
▪ Total bases: 1.63 Gb
▪ Read count: 235,425
▪ Mean length: 6,909 bp (N50: 10,846 bp)
▪ Mean quality: Q13.7
▪ Q12+ reads: 84.7%
▪ Longest read: 68,059 bp (Q14.9)

```

### SRR24413072

```
▪ Total bases: 2.22 Gb
▪ Read count: 318,490
▪ Mean length: 6,973 bp (N50: 10,626 bp)
▪ Mean quality: Q13.7
▪ Q12+ reads: 85.1%
▪ Longest read: 72,764 bp (Q13.4) [Longest in dataset]

```

### SRR24413081
```
▪ Total bases: 1.03 Gb
▪ Read count: 133,447
▪ Mean length: 7,709 bp (N50: 12,007 bp) [Highest]
▪ Mean quality: Q13.8
▪ Q12+ reads: 85.0%
▪ Longest read: 57,683 bp (Q9.9)

```

## Tabular comparative  Summary

| Metric          | SRR24413066 | SRR24413072 | SRR24413081 |
|-----------------|------------:|------------:|-----------:|
| **Total reads** | 235,425     | 318,490     | 133,447    |
| **Total bases** | 1.63 Gb     | 2.22 Gb     | 1.03 Gb    |
| **Mean length** | 6,909 bp    | 6,973 bp    | 7,709 bp   |
| **N50**        | 10,846 bp   | 10,626 bp   | 12,007 bp  |
| **Mean Q-score**| 13.7        | 13.7        | 13.8       |
| **% ≥ Q12**    | 84.7%       | 85.1%       | 85.0%      |
| **Longest read**| 68,059 bp   | 72,764 bp   | 57,683 bp  |

### conclusion

All three datasets are of high quality and suitable for downstream analysis. But we may need to choose depending on what we are looking for because each strain has their own perks, for example: 

Maximum yield → SRR24413072

Best assembly continuity → SRR24413081

Balanced profile → SRR24413066






 

