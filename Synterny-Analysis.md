# MuMmer : A short brief 

To explore large-scale genomic differences between strains, I used MUMmer, a tool designed for fast and accurate alignment of whole genome assemblies. This type of analysis, often referred to as synteny analysis, helps identify conserved regions, structural variations, and rearrangements by comparing the order and orientation of sequences across genomes. It’s especially useful when working with closely related strains, as it allows us to visualize how much of the genome remains aligned and where key differences—like insertions, deletions, or rearrangements—occur. This sets the stage for interpreting how genetic changes may relate to observed phenotypic differences, such as increased antibiotic production in a mutagenized strain.

## Complete Slurm configuration 

```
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

module load bioinfo-tools
module load MUMmer
module load Amber/20
module load ghostscript 

# Set input files
R7="/proj/uppmax2025-3-3/nobackup/work/ashwath/assembly/polished_assembly/SRR24413072/polished_sequence.fasta"
HP126="/proj/uppmax2025-3-3/nobackup/work/ashwath/assembly/polished_assembly/SRR24413066/polished_sequence.fasta"
DV3="/proj/uppmax2025-3-3/nobackup/work/ashwath/assembly/polished_assembly/SRR24413081/polished_sequence.fasta"

# set output directory
OUTDIR="/proj/uppmax2025-3-3/nobackup/work/ashwath/synterny_analysis/MuMmer"
mkdir -p $OUTDIR

# Reusable function
run_mummerplot () {
    REF=$1
    QRY=$2
    PREFIX=$3

    echo "Running MUMmer for: $PREFIX"

    nucmer --prefix=$OUTDIR/$PREFIX $REF $QRY
    delta-filter -1 $OUTDIR/${PREFIX}.delta > $OUTDIR/${PREFIX}.filter
    mummerplot --fat --filter --postscript -p $OUTDIR/${PREFIX}_plot $OUTDIR/${PREFIX}.filter

    ps2pdf $OUTDIR/${PREFIX}_plot.ps $OUTDIR/${PREFIX}_plot.pdf

    echo "Finished: $PREFIX"
}

# Run comparisons

run_mummerplot $HP126 $R7 "R7_vs_HP126"
run_mummerplot $DV3 $R7 "R7_vs_DV3"
run_mummerplot $DV3 $HP126 "HP126_vs_DV3"

echo "All comparisons done!"

```

## Files produced

![image](https://github.com/user-attachments/assets/1338f302-7aff-4f82-b763-d506e7696879)

> Under this R7_vs_HP126 were kept as the main focus

## Analysis an observation

### R7 vs HP126 

![image](https://github.com/user-attachments/assets/8465d536-4ad9-4bac-9ca6-8e58251d1665)

When comparing the genomes, I decided to only focus on R7 vs HP126 for one important reason, HP126 was actually developed from R7 through mutagenesis to enhance the production of oxytetracycline. Since they tend to share the same genetic starting pointm the direct comparison would help us narrow down to meaningful changes without being stressed by unrealted background variation

Using MUMmer to align the polished genomes, the software created a dotplot visualization (R7_vs_HP126_plot.pdf) that gives a large stretch of near-perfect alignment between the two strains, which makes sense given their relationship. But scattered throughout, there are these intriguing disrupted regions where the alignment breaks down - spots where sequences appear shifted, inverted, or just different. These are likely the scars left by the mutagenesis process. 

Whats interesting is that somewhere in these differences their lies HP126’s capability to have improved production of oxytetracycline. While most of the genome stayed intact during mutagenesis, these specific changes could point us to the genetic tweaks that made the difference. Its like looking at two identical machines but something on one makes it better than the other 





 










