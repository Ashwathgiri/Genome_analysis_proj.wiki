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
