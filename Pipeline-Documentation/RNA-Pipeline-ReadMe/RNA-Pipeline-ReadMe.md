# RNA sequencing Documentation 

## RNA-Sequencing Pipeline (`--workflow rnaseq`)
•	Step 1: Quality Statistics  
•	Step 2: RSEM  
•	Step 3: Get Read Group Information  
•	Step 4: Picard Alignment Metrics  
•	Step 5: Summary Stats

If Human:  
•	Step 6: GATK Coverage Stats of CTP gene regions

## Parameters for RNA-seq Pipeline

| Parameter           | Default                                                                                                                                      | Description                                                                                                                                                                                         |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--sample_folder`   | `/<PATH>`                                                                                                                                    | The path to the folder that contains all the samples to be run by the pipeline. The files in this path can also be symbolic links.                                                                  |
| `--extension`       | `.fastq.gz`                                                                                                                                  | The expected extension for the input read files.                                                                                                                                                    |
| `--pattern`         | `"*_R{1,2}*"`                                                                                                                                | The expected R1 / R2 matching pattern. The default value will match reads with names like this `READ_NAME_R1_MoreText.fastq.gz` or `READ_NAME_R1.fastq.gz`                                          |
| `--read_type`       | `PE`                                                                                                                                         | Options: `PE` and `SE`. Default: `PE`. Type of reads: paired end (PE) or single end (SE).                                                                                                           |
| `--concat_lanes`    | `false`                                                                                                                                      | Options: `false` and `true`. Default: `false`. If this boolean is specific, FASTQ files will be concatenated by sample. Used in cases where samples are divided across individual sequencing lanes. |
| `--gen_org`         | `mouse`                                                                                                                                      | Options: `mouse` and `human`.                                                                                                                                                                       |
| `--read_prep`       | `'reverse_stranded'`                                                                                                                         | Options: 'reverse_stranded', 'forward_stranded' or 'non_stranded'. This determines how RNA quantification is done, and statistics are calculated. It is based on the library strandedness.          |
| `--min_pct_hq_reads`| `'0.0'                                                                                                                                       | The minimum percent of high-quality reads passing when trimming the fastq files.                                                                                                                    |
| `--rsem_ref_files`  | `/projects/omics_share/mouse/GRCm38/transcriptome/indices/ensembl/v102/bowtie2`                                                              | Pre-compiled index files. Refers to human indices when `--gen_org human`. JAX users should not change this, unless using `STAR` indices.                                                            |
| `--rsem_ref_prefix` | `'Mus_musculus.GRCm38.dna.toplevel'`                                                                                                         | Prefix for index files. JAX users should not change this, unless using `STAR` indices. Refers to human indices when `--gen_org human`.                                                              |
| `--seed_length`     | `25`                                                                                                                                         | "Seed length used by the read aligner. Providing the correct value is important for RSEM. If RSEM runs Bowtie, it uses this value for Bowtie's seed length parameter."                              |
| `--rsem_aligner`    | `'bowtie2'`                                                                                                                                  | Options: `bowtie2` or `star`. The aligner algorithm used by RSEM. Note, if using STAR, point `rsem_ref_files` to STAR based indices.                                                                |
| `--picard_dict`     | `'/projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.toplevel.dict'`                                    | The coverage metric calculation step requires this file. Refers to human assembly when `--gen_org human`. JAX users should not change this parameter.                                               |
| `--ref_flat`        | `'/projects/omics_share/mouse/GRCm38/transcriptome/annotation/ensembl/v102/Mus_musculus.GRCm38.102.chr_patch_hapl_scaff.refFlat.txt'`        | The coverage metric calculation step requires this file. Refers to human assembly when `--gen_org human`. JAX users should not change this parameter.                                               |
| `--ribo_intervals`  | `'/projects/omics_share/mouse/GRCm38/transcriptome/annotation/ensembl/v102/Mus_musculus.GRCm38.102.chr_patch_hapl_scaff.rRNA.interval_list'` | The coverage metric calculation step requires this file. Refers to human assembly when `--gen_org human`. JAX users should not change this parameter.                                               |


There are three additional parameters that are human specific. They are: 

| Parameter     | Default                                                                                                                                   | Description                                                                                                                                                      |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--ref_fa`    | `'/projects/omics_share/human/GRCh38/genome/sequence/ensembl/v104/Homo_sapiens.GRCh38.dna.toplevel.fa'`                                   | Reference fasta to be used in alignment calculation as well as any downstream analysis. JAX users should not change this parameter. |
| `--probes`    | `'/projects/omics_share/human/GRCh38/supporting_files/capture_kit_files/agilent/v4/hg38_agilent_SureSelect_V4_pChrM_probes_genename.bed'` | The coverage metric calculation step requires this file. JAX users should not change this parameter.                                                             |
| `--ctp_genes` | `'/projects/omics_share/human/GRCh38/supporting_files/capture_kit_files/359genes_b38_noheader_withNames.bed'`                             | The coverage metric calculation step requires this file. JAX users should not change this parameter.                                                             |

# Pipeline Default Outputs 

**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run. 
 
| Naming Convention                          | Description                                                                                                                                        |
| -----------------------------------------  | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `rnaseq_report.html`                       | Nextflow autogenerated report                                                                                                                      |
| `trace.txt`                                | Nextflow trace of processes                                                                                                                        |
| `*/bam/*.genome.bam`                       | Output of rsem calculate expression module process RSEM\_ALIGNMENT\_EXPRESSION                                                                     |
| `*/bam/*.transcript.bam`                   | Output of rsem calculate expression module process RSEM\_ALIGNMENT\_EXPRESSION                                                                     |
| `*/stats/*.genes.results`                  | Output of rsem calculate expression module process RSEM\_ALIGNMENT\_EXPRESSION                                                                     |
| `*/stats/*.isoforms.results`               | Output of rsem calculate expression module process RSEM\_ALIGNMENT\_EXPRESSION                                                                     |
| `*/stats/*.fastq.gz_stat`                  | Statistics output from quality trimming using QUALITY\_STATS process                                                                               |
| `*/stats/*_summary_stats.txt`              | Concatenated stats. Output of SUMMARY\_STATS. Includes stats from: RSEM\_ALIGNMENT\_EXPRESSION, QUALITY\_STATISTICS, PICARD\_COLLECTRNASEQMETRICS  |
| `*/stats/rsem_aln_*.stats`                 | Statistics output from RSEM\_ALIGNMENT\_EXPRESSION                                                                                                 |
| `*/*_CTP_avg_median_coverage.bed`          | (human only) from FORMAT\_GATK                                                                                                                     |
| `*/*_PROBES_avg_median_coverage.bed`       | (human only) from FORMAT\_GATK                                                                                                                     |


# Pipeline Options Outputs

These output will only be saved when `--keep_intermediate true` is specified. 

| Naming Convention                                      | Description (`--keep_intermediate true`)      |
| ------------------------------------------------------ | --------------------------------------------- |
| `*/*_read_group.txt`                                   | Read groups for fastq files from READ\_GROUPS |
| `*/bam/*_genome_bam_with_read_group_reorder.bam`       | From PICARD\_REORDERSAM                       |
| `*/bam/*_genome_bam_with_read_groups.bam`              | From PICARD\_ADDORREPLACEREADGROUPS           |
| `*/bam/*_sortsam.bam`                                  | From PICARD\_SORTSAM                          |
