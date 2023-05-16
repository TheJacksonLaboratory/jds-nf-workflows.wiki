# Chromatin Immunoprecipitation Sequencing (ChIP-Seq) Documentation

## ChIP-seq Pipeline (--workflow chip-seq)

•	Step 1: TO BE ADDED.  

[b4/71b3cc] process > CHIPSEQ:CHECK_DESIGN (samplesheet_test.csv)                                  [100%] 1 of 1 ✔
[a5/5ff160] process > CHIPSEQ:SAMTOOLS_FAIDX (Mus_musculus.GRCm38.dna.primary_assembly.fa)         [100%] 1 of 1 ✔
[9e/b18a92] process > CHIPSEQ:MAKE_GENOME_FILTER (Mus_musculus.GRCm38.dna.primary_assembly.fa.fai) [100%] 1 of 1 ✔
[4b/ac6efd] process > CHIPSEQ:FASTQC (SPT5_T15_R1_T1)                                              [100%] 6 of 6 ✔
[b8/861750] process > CHIPSEQ:TRIM_GALORE (SPT5_T15_R2_T1)                                         [100%] 6 of 6 ✔
[2e/b0836a] process > CHIPSEQ:READ_GROUPS (SPT5_T15_R2_T1)                                         [100%] 6 of 6 ✔
[dc/9548ca] process > CHIPSEQ:BWA_MEM (SPT5_T15_R2_T1)                                             [100%] 6 of 6 ✔
[4b/d4c423] process > CHIPSEQ:SAMTOOLS_FILTER (SPT5_T15_R2_T1)                                     [100%] 6 of 6 ✔
[67/829c80] process > CHIPSEQ:SAMTOOLS_SORT (SPT5_T15_R2_T1)                                       [100%] 6 of 6 ✔
[57/427c56] process > CHIPSEQ:SAMTOOLS_STATS (SPT5_T15_R2_T1)                                      [100%] 6 of 6 ✔
[5b/3a7da4] process > CHIPSEQ:PICARD_MERGESAMFILES (SPT5_T15_R2)                                   [100%] 6 of 6 ✔
[87/90bc2f] process > CHIPSEQ:PICARD_MARKDUPLICATES (SPT5_T15_R2)                                  [100%] 6 of 6 ✔
[a1/cc6e29] process > CHIPSEQ:SAMTOOLS_STATS_MD (SPT5_T15_R2)                                      [100%] 6 of 6 ✔
[c9/80617c] process > CHIPSEQ:SAMTOOLS_MERGEBAM_FILTER (SPT5_T0_R1)                                [100%] 6 of 6 ✔
[66/471933] process > CHIPSEQ:BAMTOOLS_FILTER (SPT5_T0_R1)                                         [100%] 6 of 6 ✔
[5b/950ca0] process > CHIPSEQ:SAMTOOLS_STATS_BF (SPT5_T0_R1)                                       [100%] 6 of 6 ✔
[af/2d1ada] process > CHIPSEQ:NAME_SORT (SPT5_T0_R1)                                               [100%] 6 of 6 ✔
[b8/32490c] process > CHIPSEQ:BAMPE_RM_ORPHAN (SPT5_T15_R2)                                        [100%] 6 of 6 ✔
[57/861b44] process > CHIPSEQ:PAIR_SORT (SPT5_T15_R2)                                              [100%] 6 of 6 ✔
[b6/2d36d9] process > CHIPSEQ:SAMTOOLS_STATS_FILTERED (SPT5_T0_R1)                                 [100%] 6 of 6 ✔
[20/e283fb] process > CHIPSEQ:PRESEQ (SPT5_T15_R2)                                                 [100%] 6 of 6 ✔
[7e/aa9bfd] process > CHIPSEQ:SAMTOOLS_INDEX (SPT5_T0_R1)                                          [100%] 6 of 6 ✔
[04/7bb907] process > CHIPSEQ:PICARD_COLLECTMULTIPLEMETRICS (SPT5_T15_R2)                          [100%] 6 of 6 ✔
[4d/c505f2] process > CHIPSEQ:BEDTOOLS_GENOMECOV (SPT5_T0_R1)                                      [100%] 6 of 6 ✔
[86/4d81bd] process > CHIPSEQ:UCSC_BEDGRAPHTOBIGWIG (SPT5_T0_R1)                                   [100%] 6 of 6 ✔
[44/d77af5] process > CHIPSEQ:DEEPTOOLS_COMPUTEMATRIX (SPT5_T0_R1)                                 [ 66%] 4 of 6
[f2/b011ee] process > CHIPSEQ:DEEPTOOLS_PLOTPROFILE (SPT5_T0_R1)                                   [ 75%] 3 of 4
[15/764d14] process > CHIPSEQ:DEEPTOOLS_PLOTHEATMAP (SPT5_T0_R1)                                   [ 75%] 3 of 4
[dd/aebb1c] process > CHIPSEQ:PHANTOMPEAKQUALTOOLS (SPT5_T15_R2)                                   [100%] 6 of 6 ✔
[a1/652114] process > CHIPSEQ:MULTIQC_CUSTOM_PHANTOMPEAKQUALTOOLS (SPT5_T0_R1)                     [100%] 6 of 6 ✔
[b1/aaf465] process > CHIPSEQ:DEEPTOOLS_PLOTFINGERPRINT (SPT5_T0_R1 vs SPT5_INPUT_R1)              [100%] 4 of 4 ✔
[88/13a06f] process > CHIPSEQ:PEAK_CALLING_CHIPSEQ (SPT5_T0_R1 vs SPT5_INPUT_R1)                   [100%] 4 of 4 ✔
[c0/315d9d] process > CHIPSEQ:FRIP_SCORE (SPT5_T0_R1 vs SPT5_INPUT_R1)                             [100%] 4 of 4 ✔
[53/76f635] process > CHIPSEQ:HOMER_ANNOTATEPEAKS (SPT5_T15_R1 vs SPT5_INPUT_R1)                   [100%] 4 of 4 ✔
[d3/3fc7d3] process > CHIPSEQ:PLOT_MACS2_QC                                                        [100%] 1 of 1 ✔
[bc/a15a1d] process > CHIPSEQ:PLOT_HOMER_ANNOTATEPEAKS                                             [100%] 1 of 1 ✔
[39/5cebbd] process > CHIPSEQ:MACS2_CONSENSUS (SPT5)                                               [100%] 1 of 1 ✔
[4c/441c4b] process > CHIPSEQ:CONSENSUS_PEAKS_ANNOTATE (SPT5)                                      [100%] 1 of 1 ✔
[81/74c0ea] process > CHIPSEQ:ANNOTATE_BOOLEAN_PEAKS (SPT5)                                        [100%] 1 of 1 ✔
[ce/8727a0] process > CHIPSEQ:SUBREAD_FEATURECOUNTS (SPT5)                                         [100%] 1 of 1 ✔
[a9/1d0527] process > CHIPSEQ:DESEQ2_QC (SPT5)                                                     [100%] 1 of 1 ✔
[-        ] process > CHIPSEQ:MULTIQC                                                              -

### `--input`

You will need to create a design file with information about the samples in your experiment before running the pipeline. Use this parameter to specify its location. It has to be a comma-separated file with 6 columns, and a header row as shown in the examples below.

```bash
--input '[path to design file]'
```

#### Multiple replicates

The `group` identifier should be identical when you have multiple replicates from the same experimental group, just increment the `replicate` identifier appropriately. The first replicate value for any given experimental group must be 1.

The `antibody` column is required to separate the downstream consensus peak merging and differential analysis for different antibodies. Its not advisable to generate a consensus peak set across different antibodies especially if their binding patterns are inherently different e.g. narrow transcription factors and broad histone marks.

The `control` column should be the `group` identifier for the controls for any given IP. The pipeline will automatically pair the inputs based on replicate identifier (i.e. where you have an equal number of replicates for your IP's and controls), alternatively, the first control sample in that group will be selected.

In the single-end design below there are triplicate samples for the `WT_BCATENIN_IP` group along with triplicate samples for their corresponding `WT_INPUT` samples.

```bash
group,replicate,fastq_1,fastq_2,antibody,control
WT_BCATENIN_IP,1,BLA203A1_S27_L006_R1_001.fastq.gz,,BCATENIN,WT_INPUT
WT_BCATENIN_IP,2,BLA203A25_S16_L002_R1_001.fastq.gz,,BCATENIN,WT_INPUT
WT_BCATENIN_IP,3,BLA203A49_S40_L001_R1_001.fastq.gz,,BCATENIN,WT_INPUT
WT_INPUT,1,BLA203A6_S32_L006_R1_001.fastq.gz,,,
WT_INPUT,2,BLA203A30_S21_L002_R1_001.fastq.gz,,,
WT_INPUT,3,BLA203A31_S21_L003_R1_001.fastq.gz,,,
```

#### Multiple runs of the same library

Both the `group` and `replicate` identifiers should be the same when you have re-sequenced the same sample more than once e.g. to increase sequencing depth. The pipeline will perform the alignments in parallel, and subsequently merge them before further analysis. Below is an example where the second replicate of the `WT_BCATENIN_IP` and `WT_INPUT` groups has been re-sequenced multiple times:

```bash
group,replicate,fastq_1,fastq_2,antibody,control
WT_BCATENIN_IP,1,BLA203A1_S27_L006_R1_001.fastq.gz,,BCATENIN,WT_INPUT
WT_BCATENIN_IP,2,BLA203A25_S16_L001_R1_001.fastq.gz,,BCATENIN,WT_INPUT
WT_BCATENIN_IP,2,BLA203A25_S16_L002_R1_001.fastq.gz,,BCATENIN,WT_INPUT
WT_BCATENIN_IP,2,BLA203A25_S16_L003_R1_001.fastq.gz,,BCATENIN,WT_INPUT
WT_BCATENIN_IP,3,BLA203A49_S40_L001_R1_001.fastq.gz,,BCATENIN,WT_INPUT
WT_INPUT,1,BLA203A6_S32_L006_R1_001.fastq.gz,,,
WT_INPUT,2,BLA203A30_S21_L001_R1_001.fastq.gz,,,
WT_INPUT,2,BLA203A30_S21_L002_R1_001.fastq.gz,,,
WT_INPUT,3,BLA203A31_S21_L003_R1_001.fastq.gz,,,
```

#### Full design

A final design file may look something like the one below. This is for two antibodies and associated controls in triplicate, where the second replicate of the `WT_BCATENIN_IP` and `NAIVE_BCATENIN_IP` group has been sequenced twice:

```bash
group,replicate,fastq_1,fastq_2,antibody,control
WT_BCATENIN_IP,1,BLA203A1_S27_L006_R1_001.fastq.gz,,BCATENIN,WT_INPUT
WT_BCATENIN_IP,2,BLA203A25_S16_L001_R1_001.fastq.gz,,BCATENIN,WT_INPUT
WT_BCATENIN_IP,2,BLA203A25_S16_L002_R1_001.fastq.gz,,BCATENIN,WT_INPUT
WT_BCATENIN_IP,3,BLA203A49_S40_L001_R1_001.fastq.gz,,BCATENIN,WT_INPUT
NAIVE_BCATENIN_IP,1,BLA203A7_S60_L001_R1_001.fastq.gz,,BCATENIN,NAIVE_INPUT
NAIVE_BCATENIN_IP,2,BLA203A43_S34_L001_R1_001.fastq.gz,,BCATENIN,NAIVE_INPUT
NAIVE_BCATENIN_IP,2,BLA203A43_S34_L002_R1_001.fastq.gz,,BCATENIN,NAIVE_INPUT
NAIVE_BCATENIN_IP,3,BLA203A64_S55_L001_R1_001.fastq.gz,,BCATENIN,NAIVE_INPUT
WT_TCF4_IP,1,BLA203A3_S29_L006_R1_001.fastq.gz,,TCF4,WT_INPUT
WT_TCF4_IP,2,BLA203A27_S18_L001_R1_001.fastq.gz,,TCF4,WT_INPUT
WT_TCF4_IP,3,BLA203A51_S42_L001_R1_001.fastq.gz,,TCF4,WT_INPUT
NAIVE_TCF4_IP,1,BLA203A9_S62_L001_R1_001.fastq.gz,,TCF4,NAIVE_INPUT
NAIVE_TCF4_IP,2,BLA203A45_S36_L001_R1_001.fastq.gz,,TCF4,NAIVE_INPUT
NAIVE_TCF4_IP,3,BLA203A66_S57_L001_R1_001.fastq.gz,,TCF4,NAIVE_INPUT
WT_INPUT,1,BLA203A6_S32_L006_R1_001.fastq.gz,,,
WT_INPUT,2,BLA203A30_S21_L001_R1_001.fastq.gz,,,
WT_INPUT,3,BLA203A31_S21_L003_R1_001.fastq.gz,,,
NAIVE_INPUT,1,BLA203A12_S3_L001_R1_001.fastq.gz,,,
NAIVE_INPUT,2,BLA203A48_S39_L001_R1_001.fastq.gz,,,
NAIVE_INPUT,3,BLA203A49_S1_L006_R1_001.fastq.gz,,,
```

| Column      | Description                                                                                                                                      |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| `group`     | Group/condition identifier for sample. This will be identical for re-sequenced libraries and replicate samples from the same experimental group. |
| `replicate` | Integer representing replicate number. This will be identical for re-sequenced libraries. Must start from `1..<number of replicates>`.           |
| `fastq_1`   | Full path to FastQ file for read 1. File has to be zipped and have the extension ".fastq.gz" or ".fq.gz".                                        |
| `fastq_2`   | Full path to FastQ file for read 2. File has to be zipped and have the extension ".fastq.gz" or ".fq.gz".                                        |
| `antibody`  | Antibody name. This is required to segregate downstream analysis for different antibodies. Required when `control` is specified.                 |
| `control`   | Group identifier for control sample. The pipeline will automatically select the control sample with the same replicate identifier as the IP.     |

Example design files have been provided with the pipeline for [paired-end](../assets/design_pe.csv) and [single-end](../assets/design_se.csv) data.




## Parameters for ChIP-seq Pipeline  










# Pipeline Default Outputs 

**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run.  





# Pipeline Options Outputs

If the workflow is run with `--keep_intermediate true` additonal outputs will be saved out. This option is only recommended for debugging purposes. 