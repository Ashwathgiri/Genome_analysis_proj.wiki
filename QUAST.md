## Purpose
This SLURM batch script evaluates three polished genome assemblies using QUAST (Quality Assessment Tool for Genome Assemblies) on the UPPMAX Snowy cluster.

## SLURM Configuration
```
bash
#!/bin/bash
#SBATCH -A uppmax2025-3-3        # Project account
#SBATCH -p core                  # Compute partition
#SBATCH -n 2                     # 2 CPU cores reserved
#SBATCH -t 2-00:00:00            # Max runtime (2 days)
#SBATCH -M snowy                 # Cluster specification
#SBATCH -J QUAST                 # Job name
#SBATCH -o %j.out                # Standard output
#SBATCH -e %j.err                # Standard error
#SBATCH --mail-user=             # Notification email
#SBATCH --mail-type=END,FAIL     # Email conditions

```
# Quast Execution Parameters 

* Threads per analysis : 2 
* Output : HTML reports with assembly metrics 
* Input : Polished assembly sequence in FASTA format

| Sample ID     | Input Path                                                       | Output Directory                                                               |
|---------------|------------------------------------------------------------------|--------------------------------------------------------------------------------|
| SRR24413066   | /proj/.../polished_assembly/SRR24413066/polished_sequence.fasta | /proj/uppmax2025-3-3/nobackup/work/ashwath/assessment/SRR24413066             |
| SRR24413072   | /proj/.../polished_assembly/SRR24413072/polished_sequence.fasta | /proj/uppmax2025-3-3/nobackup/work/ashwath/assessment/SRR24413072             |
| SRR24413081   | /proj/.../polished_assembly/SRR24413081/polished_sequence.fasta | /proj/uppmax2025-3-3/nobackup/work/ashwath/assessment/SRR24413081             |

# Complete Script 
```
bash
#!/bin/bash
#SBATCH -A uppmax2025-3-3        
#SBATCH -p core                  
#SBATCH -n 2                     
#SBATCH -t 2-00:00:00            
#SBATCH -M snowy                 
#SBATCH -J QUAST                 
#SBATCH -o %j.out               
#SBATCH -e %j.err                
#SBATCH --mail-user=gashwat@gmail.com  
#SBATCH --mail-type=END,FAIL     

# Load required modules

module load bioinfo-tools

module load quast

# Run QUAST on three samples in sequence
quast.py \
  /proj/uppmax2025-3-3/nobackup/work/ashwath/assembly/polished_assembly/SRR24413066/polished_sequence.fasta \
  -o /proj/uppmax2025-3-3/nobackup/work/ashwath/assessment/SRR24413066 \
  --threads 2

quast.py \
  /proj/uppmax2025-3-3/nobackup/work/ashwath/assembly/polished_assembly/SRR24413072/polished_sequence.fasta \
  -o /proj/uppmax2025-3-3/nobackup/work/ashwath/assessment/SRR24413072 \
  --threads 2

quast.py \
  /proj/uppmax2025-3-3/nobackup/work/ashwath/assembly/polished_assembly/SRR24413081/polished_sequence.fasta \
  -o /proj/uppmax2025-3-3/nobackup/work/ashwath/assessment/SRR24413081 \
  --threads 2
```

# Analysis and Results 

## Cumulative length Plot results of the different strains 

![image](https://github.com/user-attachments/assets/8d1ae5f3-3f6c-4e18-bfd7-5024666c9497)
>  Hp126

![image](https://github.com/user-attachments/assets/f3c9bb1c-531c-466f-a994-0aab35f77bb6)
> R7

![image](https://github.com/user-attachments/assets/e965dc5a-05e4-495e-a367-e922e0ffea5d)
> DV3


###

## Comparitive bar plots 

The bar plot below compares five key genome assembly metrics across three *Streptomyces rimosus* strains — SRR24413066, SRR24413072, and SRR24413081 — based on QUAST analysis of the polished genome assemblies.

<img width="1440" alt="Screenshot 2025-05-19 at 2 00 49 AM" src="https://github.com/user-attachments/assets/2c476c57-8db3-4d54-899a-3e76ebfaf9f7" />


## Metrics Summary

| Metric              | SRR24413066 | SRR24413072 | SRR24413081 |
|---------------------|-------------|-------------|-------------|
| **Contigs**             | 4           | 2           | 4           |
| **GC Content (%)**      | 72.00       | 71.89       | 72.00       |
| **Largest Contig (bp)** | 6.99 Mb     | 9.36 Mb     | 7.01 Mb     |
| **N50 (bp)**            | 6.99 Mb     | 9.36 Mb     | 7.01 Mb     |
| **Total Length (bp)**   | 8.77 Mb     | 9.65 Mb     | 8.78 Mb     |

#  Observations

- **SRR24413072** has the most contiguous assembly (2 contigs) and the highest N50 and largest contig size (~9.36 Mb).
- All three assemblies have consistent **GC content** (~72%), typical for *Streptomyces*.
- The **total genome length** of SRR24413072 is also the longest (~9.65 Mb), suggesting more complete assembly or strain-specific expansion.
- No ambiguous bases (`N's per 100 kbp = 0`) were found in any of the assemblies.


