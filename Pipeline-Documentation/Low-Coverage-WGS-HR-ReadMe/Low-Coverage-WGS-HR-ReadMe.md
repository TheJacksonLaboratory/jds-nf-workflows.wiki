# Low-coverage WGS (lcWGS) Haplotype Reconstruction Documentation

## Low-coverage WGS Pipeline (`--workflow lcwgs`)   

    •	Step 1: FastP read and adapter trimming  
    •	Step 2: Get read group information  
    •	Step 3: BWA-MEM Alignment  
    •	Step 4: Picard SortSam and mark duplicates
    •   Step 5: Samtools Stats and Mosdepth
    •   Step 6: Perform sex checks  
    •	Step 7: Create BAM list
    •	Step 8: Perform genotype imputation with QUILT
    •	Step 9: Convert QUILT genotypes into R/qtl2 cross object
    •	Step 10: Calculate chromosome genotype and allele probabilities
    •	Step 11: Concatenate and write haplotype reconstruction files
    •	Step 12: MultiQC report generation 

## Low-coverage WGS Flowchart

```mermaid
flowchart TD
    s1((Sample FASTQ))
    p2[FASTP]
    p3[READ GROUPS]
    p4[BWA-MEM]
    p5[PICARD_SORTSAM]
	p6[PICARD_MARKDUPLICATES]
    p7[SAMTOOLS_STATS]
    p8[MOSDEPTH]
    p9[SEX CHECK]
    p10[Create BAM list]
    p11[RUN QUILT]
    p12[QUILT TO QTL2]
    p13[QTL2 GENOPROBS]
    p14[CONCATENATE GENOPROBS]
    p15[MULTIQC]

    s1 --> p2
    p2 --> p3
    p3 --> p4
    p4 --> p5
    p5 --> p6
    p6 --> p7
    p6 --> p8
    p8 --> p9
    p6 --> p10
    p9 --> p11
    p10 --> p11
    p11 --> p12
    p12 --> p13
    p13 --> p14
    p2 --> p15
    p7 --> p15
    p8 --> p15

classDef output fill:#90aaff,stroke:#6c8eff,stroke-width:2px,color:#000000
```

## Parameters for Low-Coverage WGS Haplotype Reconstruction Pipeline

- `--gen_org`
    - Default: `'mouse'`  
    - Genome organism. Options: `mouse`

- `--genome_build`  
    - Default: `'GRCm39'`  
    - Genome build. Mouse: `GRCm39`.

- `--extension`  
    - Default: `.fastq.gz`  
    - Expected extension for input read files.

- `--pattern`  
    - Default: `"*_R{1,2}*"`  
    - Pattern for matching R1/R2 reads.

- `--read_type`  
    - Default: `PE`  
    - Type of reads. Options: `PE` (paired-end), `SE` (single-end).

- `--sample_folder`  
    - Default: `null`  
    - Path to folder containing sample files.

- `--concat_lanes`  
    - Default: `false`  
    - If `true`, concatenate FASTQ files by sample across lanes.

- `--download_data`  
    - Default: `false`  
    - If `true`, download data from URLs in CSV manifest.

- `--csv_input`  
    - Default: `null`  
    - CSV manifest file with sample information.

- `--merge_inds`  
    - Default: `false`  
    - If `true`, merge BAMs to higher-level (e.g., individual) prior to calling.

- `--publish_bams`  
    - Default: `false`  
    - If `true`, write out individual-level BAM and BAI files.

- `--multiqc_config`  
    - Default: `${projectDir}/bin/shared/multiqc/wgs_multiqc.yaml`  
    - Path to MultiQC configuration file.

- `--ref_fa`  
    - Default: `/projects/omics_share/mouse/GRCm39/genome/sequence/ensembl/v105/Mus_musculus.GRCm39.dna.primary_assembly.fa`  
    - Reference FASTA file.

- `--ref_fa_indices`  
    - Default: `/projects/omics_share/mouse/GRCm39/genome/indices/ensembl/v105/bwa/Mus_musculus.GRCm39.dna.primary_assembly.fa`  
    - BWA index for reference FASTA.

- `--quality_phred`  
    - Default: `15`  
    - Minimum base quality (Phred score) required.

- `--unqualified_perc`  
    - Default: `40`  
    - Maximum percent of unqualified bases allowed (0–100).

- `--detect_adapter_for_pe`  
    - Default: `false`  
    - If `true`, enable adapter auto-detection for paired-end data.

* `--trim_poly_g`
    * Default: `false`
    * Comment: If enabled, polyG trimming is done. For Illumina NextSeq/NovaSeq data, polyG can happen in read tails since G means no signal in the Illumina two-color systems. fastp can detect the polyG in read tails and trim them. 

* `--trim_poly_x`
    * Default: `false`
    * Comment: If enabled, polyX trimming is done. If specified with polyG trimming, that is done first then polyX trimming is done. A minimum length can be set with --poly_x_min_len for fastp to detect polyX.

* `--poly_x_min_len`
    * Default: `10`
    * Comment: Minimum length of polyX to be trimmed. Default is 10.

- `--mismatch_penalty`  
    - Default: `"8"`  
    - BWA penalty for a mismatch.

- `--bwa_min_score`  
    - Default: `null`  
    - Minimum alignment score for BWA (optional).

- `--library_type`  
    - Default: `'seqwell'`  
    - Library type. Default is low-pass WGS preps.

- `--gridfile`  
    - Default: `/projects/omics_share/mouse/GRCm39/supporting_files/lcwgs_hr/interp_1M_physical_grid.csv`  
    - Evenly spaced marker grid for imputed SNP filtration.

- `--covar_file`  
    - Default: `null`  
    - Covariate file.

- `--cross_type`  
    - Default: `'do'`  
    - Mouse cross type. Options: `do`, `het3`, `bxd`, `cc`, `genail4`, `F2`.

- `--cross_name`
    - Default: `null`
    - A string specifying the name of the cross within certain classes to specify genetic background. Defaults to `--cross_type` if not specified

- `--smooth_window`  
    - Default: `200`  
    - Marker smoothing window size for genotype probabilities (DO mice).

- `--interp_250k_gridfile`  
    - Default: `/projects/omics_share/mouse/GRCm39/supporting_files/lcwgs_hr/interp_0.25M_physical_grid.csv`  
    - 250K marker grid for interpolated genotype probabilities.

# Pipeline Default Outputs

| Naming Convention                                         | Description                                                                                                       |
| ----------------------------------                        | --------------------------------------                                                                            |
| `lcwgs_hr_report_*.html`                                  | Nextflow autogenerated report                                                                                     |
| `multiqc`                                                 | MultiQC report summarizing quality metrics across samples in the analysis run.                                    |
| `sex_check_covar.csv`                                     | Input covar with adjusted sex calls based on relative sex chromosome coverage                                     |
| `*/bam/*`                                                 | Alignments for each sample                                                                                        |
| `*/samtools/*`                                            | Alignment statistics from samtools and mosdepth                                                                   |
| `*/stats/*`                                               | Adapter trimming statistics from fastp                                                                            |
| `geno_probs/complete_alleleprobs.rds`                     | Allele probabilities (1M filtered imputed SNPs)                                                                   |
| `geno_probs/complete_genoprobs.rds`                       | Genotype probabilities (1M filtered imputed SNPs)                                                                 |
| `geno_probs/complete_pmap.rds`                            | Physical map (1M filtered imputed SNPs)                                                                           |
| `geno_probs/interp_250k_alleleprobs.rds`                  | Allele probabilities (250K interpolated standard SNPs)                                                            |
| `geno_probs/interp_250k_genoprobs.rds`                    | Genotype probabilities (250K interpolated standard SNPs)                                                          |
| `geno_probs/interp_250k_kinship_loco.rds`                 | LOCO kinship matrix (250K interpolated standard SNPs)                                                             |
| `geno_probs/interp_250k_viterbi.rds`                      | Viterbi genotype probabilities (250K interpolated standard SNPs)                                                  |
| `geno_probs/grid_pmap.rds`                                | Physical map (250K interpolated standard SNPs)                                                                    |
| `quilt_vcfs/*_merged.vcf.gz`                              | Imputed genotype calls from QUILT                                                                                 |
| `quilt_vcfs/*_resolution_summary.csv_`                    | Summary of marker counts from QUILT and filtered SNPs in haplotype reconstruction                                 |

## CSV Input Sample Sheet

The required input header is: `sampleID,lane,fastq_1,fastq_2`. Samples can be provided either paired or un-paired. 

* The `sampleID` column is a unique identifies for each individual sample, which is associated with other samples based on status and patient ID.  
* The `lane` column contains lane information for individual samples. If a single sample ID is provided with multiple lanes, the sequences from each lane will be concatenated prior to analysis. 
* The `fastq_1` and `fastq_2` columns must contain absolute paths or URLs to read 1 and read 2 from an Illumina paired-end sequencing run.   

### Basic examples: 

#### An example PE csv file:

```
sampleID,lane,fastq_1,fastq_2
Sample_42,Lane_1,/path/to/sample_42_001_R1.fastq.gz,/path/to/sample_42_001_R2.fastq.gz
Sample_42,Lane_2,/path/to/sample_42_002_R1.fastq.gz,/path/to/sample_42_002_R2.fastq.gz
Sample_101,Lane_1,/path/to/sample_101_001_R1.fastq.gz,/path/to/sample_101_001_R2.fastq.gz
Sample_10191,Lane_1,/path/to/sample_10191_001_R1.fastq.gz,/path/to/sample_10191_001_R2.fastq.gz
```

#### An example SE csv file:

```
sampleID,lane,fastq_1,fastq_2
Sample_42,Lane_1,/path/to/sample_42_001_R1.fastq.gz
Sample_42,Lane_2,/path/to/sample_42_002_R1.fastq.gz
Sample_101,Lane_1,/path/to/sample_101_001_R1.fastq.gz
Sample_10191,Lane_1,/path/to/sample_10191_001_R1.fastq.gz
```