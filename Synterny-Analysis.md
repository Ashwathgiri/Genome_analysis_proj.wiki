# MuMmer : A short brief 

To explore large scale genomic differences between strains, I used MUMmer, a tool designed for fast and accurate alignment of whole genome assemblies. This type of analysis, often referred to as synteny analysis, helps identify conserved regions, structural variations, and rearrangements by comparing the order and orientation of sequences across genomes. It’s especially useful when working with closely related strains, as it allows us to visualize how much of the genome remains aligned and where key differences like insertions, deletions, or rearrangements that may occur. This sets the stage for interpreting how genetic changes may relate to observed phenotypic differences, such as increased antibiotic production in a mutagenized strain.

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

## Analysis and observation

### R7 vs HP126 

![image](https://github.com/user-attachments/assets/8465d536-4ad9-4bac-9ca6-8e58251d1665)

When comparing the genomes, I decided to only focus on R7 vs HP126 for one important reason, HP126 was actually developed from R7 through mutagenesis to enhance the production of oxytetracycline. Since they tend to share the same genetic starting pointm the direct comparison would help us narrow down to meaningful changes without being stressed by unrealted background variation

Using MUMmer to align the polished genomes, the software created a dotplot visualization (R7_vs_HP126_plot.pdf) that gives a large stretch of near-perfect alignment between the two strains, which makes sense given their relationship. But scattered throughout, there are these intriguing disrupted regions where the alignment breaks down - spots where sequences appear shifted, inverted, or just different. These are likely the scars left by the mutagenesis process. 

Whats interesting is that somewhere in these differences their lies HP126’s capability to have improved production of oxytetracycline. While most of the genome stayed intact during mutagenesis, these specific changes could point us to the genetic tweaks that made the difference. Its like looking at two identical machines but something on one makes it better than the other 


# ACT analysis

Next in order was ACT analysis, ACT (Artemis Comparison Tool) is a software tool used to compare whole genome sequences at the nucleotide level. It is designed to identify regions of sequence similarity and detect structural variations such as insertions, deletions, inversions, and rearrangements. In this analysis, ACT is used to compare the genomes of Streptomyces rimosus strains to investigate genomic changes resulting from classical mutagenesis, particularly in the overproducer strain HP126 relative to its wild-type ancestor

## Analysis and observation 

![image](https://github.com/user-attachments/assets/a5eeda88-2ad9-4db1-9bd2-7ce98a10e03b)

> ACT image of HP126 and R7 

The Red block on the middle section which is almost across the whole genome in both views indicates a long contiguous region which could also possibly be the scaffold or the complete chromosome. It represents a strong nucleotide similarity and also in the same orientation. This suggests that the two genomes are highly conserved across that region, could possibly indicated the strong relationship between the two strains ( shared backbone structure) 

The Blue line that are on the upper right corner which represent the reverse complimentary match. These lines that are diagonal in the image represent segments of from one of the genome that mates another in reverse orientation this could indicate inversions or rearrangements in the genome structure.

The lines at the bottom right corner (blue and red) are translocated blocks or it can also represent insertions or deletions in one strain 













