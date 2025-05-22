# Quality Control of Illumina Sequencing Data Using FastQC  

Before proceeding with genome analysis, it's essential to assess raw sequencing data quality. FastQC provides a comprehensive evaluation of Illumina short-read data, helping identify potential issues that could affect downstream results.  

## Quality Checks Performed  

### 1. Per base sequence quality  
- Visualizes Phred quality scores along read lengths  
- Identifies quality drops, particularly at read ends  
- Helps determine optimal trimming positions  

### 2. Adapter Sequence Detection  
- Flags contamination from sequencing adapters  
- Indicates need for adapter trimming tools  

### 3. Sequence Duplication Analysis  
- Detects overrepresented sequences  
- May reveal PCR artifacts or adapter dimers  

### 4. GC Content Evaluation  
- Compares sample GC distribution to theoretical expectations  
- Abnormal patterns may indicate contamination  

### 5. Read Length Distribution  
- Confirms uniform read lengths  
- Identifies truncated reads  

## Quality Control Workflow  

1. **Initial FastQC Analysis**  
   - Performed on raw sequencing files  
   - Establishes baseline quality metrics  
   - Guides trimming parameters  

2. **Post-Trimming Verification**  
   - Re-run after adapter/quality trimming  
   - Validates removal of problematic sequences  
   - Ensures data meets quality thresholds  

This two-stage approach provides documented quality improvement, ensuring only reliable data enters subsequent analysis pipelines.

# Analysis and observations 

![image](https://github.com/user-attachments/assets/91aea079-9872-4805-ab9b-4fc6ca3b55f4)

>Pre-processed read

![image](https://github.com/user-attachments/assets/abed7ce9-08fe-4e46-b97f-17cbbe1fa8a8)

> Post trimming  

This is one of the samples that we can use for example here is a complete summary of the analysis table 

| Sample           | Read Direction | Total Sequences | Sequence Length | GC%  | Trim Status |
|------------------|----------------|------------------|-----------------|------|-------------|
| SRR24413065      | R1             | 1183170          | 100-300         | 71   | Pre-trim    |
| SRR24413065      | R2             | 1183170          | 100-300         | 71   | Pre-trim    |
| SRR24413065      | R1             | 1065764          | 36-300          | 71   | Post-trim   |
| SRR24413065      | R2             | 1065764          | 36-300          | 71   | Post-trim   |
| SRR24413071      | R1             | 1433028          | 100-300         | 71   | Pre-trim    |
| SRR24413071      | R2             | 1433028          | 100-300         | 71   | Pre-trim    |
| SRR24413071      | R1             | 1162341          | 36-300          | 71   | Post-trim   |
| SRR24413071      | R2             | 1162341          | 36-300          | 71   | Post-trim   |
| SRR24413080      | R1             | 1073650          | 100-300         | 72   | Pre-trim    |
| SRR24413080      | R2             | 1073650          | 100-300         | 72   | Pre-trim    |
| SRR24413080      | R1             | 962137           | 36-300          | 72   | Post-trim   |
| SRR24413080      | R2             | 962137           | 36-300          | 72   | Post-trim   |

> R1 - Foreward strand 

> R2 -  Reverse strand 

Analyzed the sequencing data quality for three samples (SRR24413065, SRR24413071, and SRR24413080) before and after cleaning up the reads. Each sample had paired-end sequences (R1 and R2), and we tracked several quality metrics: total read counts, read lengths, GC content, and how trimming affected them.

Before trimming, all samples showed uniform read lengths between 100–300 base pairs—what you'd expect from clean Illumina sequencing data. After trimming to remove adapters and low-quality bases, we saw shorter reads (down to 36 bp), confirming that problematic regions were successfully clipped away. The trimming process removed about 10–19% of reads, which is normal and suggests the raw data was already decent quality.

Notably, the GC content stayed steady at 71–72% before and after trimming, meaning the cleanup didn’t skew the sequence composition. This stability is good—it tells us the trimmed reads are still biologically representative.

Raw reads contained several overrepresented sequences, likely primers. This resulted in FAIL or WARN flags pre-trimming. After trimming, these sequences were significantly reduced. Although some WARN flags remained, the majority of problematic sequences were resolved.

Overall, the trimming worked as it should: it polished the data without introducing bias, leaving us with reliable sequences ready for further analyisis (like alignment, variant detection, or transcript analysis).
 

