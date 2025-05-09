# Purpose
This SLURM batch script performs genome annotation on three polished assemblies using Prokka on the UPPMAX Snowy cluster.

#SLURM Configuration
```
#!/bin/bash
#SBATCH -A uppmax2025-3-3
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 2-00:00:00
#SBATCH -M snowy
#SBATCH -J PROKKA
#SBATCH -o %j.out
#SBATCH -e %j.err
#SBATCH --mail-user=gashwat@gmail.com
#SBATCH --mail-type=END,FAIL
```

# Tools & Parameters

| Tool   | Purpose                     | Key Parameters                   |
|--------|-----------------------------|----------------------------------|
| Prokka | Genome annotation | `--outdir`, `--prefix`, `--cpus` |

# Input / Output Paths

| Sample ID   | Input FASTA                                                                                                 | Output Directory                                                    |
|-------------|-------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|
| SRR24413066 | `/proj/uppmax2025-3-3/nobackup/work/ashwath/assembly/polished_assembly/SRR24413066/polished_sequence.fasta` | `/proj/uppmax2025-3-3/nobackup/work/ashwath/annotation/SRR24413066` |
| SRR24413072 | `/proj/uppmax2025-3-3/nobackup/work/ashwath/assembly/polished_assembly/SRR24413072/polished_sequence.fasta` | `/proj/uppmax2025-3-3/nobackup/work/ashwath/annotation/SRR24413072` |
| SRR24413081 | `/proj/uppmax2025-3-3/nobackup/work/ashwath/assembly/polished_assembly/SRR24413081/polished_sequence.fasta` | `/proj/uppmax2025-3-3/nobackup/work/ashwath/annotation/SRR24413081` |

# Complete Script

```
#!/bin/bash
#SBATCH -A uppmax2025-3-3
#SBATCH -p core
#SBATCH -n 8
#SBATCH -t 2-00:00:00
#SBATCH -M snowy
#SBATCH -J PROKKA
#SBATCH -o %j.out
#SBATCH -e %j.err
#SBATCH --mail-user=gashwat@gmail.com
#SBATCH --mail-type=END,FAIL

# Load modules
module load bioinfo-tools
module load prokka

# Run Prokka on each sample
prokka --outdir /proj/uppmax2025-3-3/nobackup/work/ashwath/annotation/SRR24413066 \
       --prefix SRR24413066_annotated \
       --cpus 2 \
       /proj/uppmax2025-3-3/nobackup/work/ashwath/assembly/polished_assembly/SRR24413066/polished_sequence.fasta 

prokka --outdir /proj/uppmax2025-3-3/nobackup/work/ashwath/annotation/SRR24413072 \
       --prefix SRR24413072_annotated \
       --cpus 2 \
       /proj/uppmax2025-3-3/nobackup/work/ashwath/assembly/polished_assembly/SRR24413072/polished_sequence.fasta 

prokka --outdir /proj/uppmax2025-3-3/nobackup/work/ashwath/annotation/SRR24413081 \
       --prefix SRR24413081_annotated \
       --cpus 2 \
       /proj/uppmax2025-3-3/nobackup/work/ashwath/assembly/polished_assembly/SRR24413081/polished_sequence.fasta 

```