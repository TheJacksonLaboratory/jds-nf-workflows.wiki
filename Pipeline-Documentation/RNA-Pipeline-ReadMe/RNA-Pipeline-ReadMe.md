# RNA sequencing Documentation 

## RNA-Sequencing Pipeline (`--workflow rnaseq`)  

    •	Step 1: Jax Trimmer  
    •	Step 2: RSEM  
    •	Step 3: Get Read Group Information  
    •	Step 4: Picard Alignment Metrics  
    •	Step 5: Summary Stats  
    •	Step 6: MultiQC 

If PDX (`--pdx`):  

    •	Step 1: Jax Trimmer  
    •	Step 2: Xenome human / mouse read disambiguation   
    •	Step 2: RSEM on human reads  
    •	Step 3: Get Read Group Information for human reads  
    •	Step 4: Picard Alignment Metrics for human reads  
    •	Step 5: Summary Stats for human reads  
    •	Step 2: RSEM on mouse reads  
    •	Step 3: Get Read Group Information for mouse reads  
    •	Step 4: Picard Alignment Metrics for mouse reads  
    •	Step 5: Summary Stats for mouse reads  
    •	Step 6: MultiQC report generation 

## Parameters for RNA-seq Pipeline

| Parameter            | Default                                                                                                                                      | Description                                                                                                                                                                                         |
| -------------------  | -------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--pubdir`           | `/<PATH> `                                                                                                                                   | The directory that the saved outputs will be stored.
| `--organize_by`      | `sample`                                                                                                                                     | How to organize the output folder structure. Options: sample or analysis.
| `--cacheDir`         | `/projects/omics_share/meta/containers`                                                                                                      | This is directory that contains cached Singularity containers. JAX users should not change this parameter.
| `-w`                 | `/<PATH>`                                                                                                                                    | The directory that all intermediary files and nextflow processes utilize. This directory can become quite large. This should be a location on /fastscratch or other directory with ample storage.
| `--sample_folder`    | `/<PATH>`                                                                                                                                    | The path to the folder that contains all the samples to be run by the pipeline. The files in this path can also be symbolic links.                                                                  |
| `--extension`        | `.fastq.gz`                                                                                                                                  | The expected extension for the input read files.                                                                                                                                                    |
| `--pattern`          | `"*_R{1,2}*"`                                                                                                                                | The expected R1 / R2 matching pattern. The default value will match reads with names like this `READ_NAME_R1_MoreText.fastq.gz` or `READ_NAME_R1.fastq.gz`                                          |
| `--read_type`        | `PE`                                                                                                                                         | Options: `PE` and `SE`. Default: `PE`. Type of reads: paired end (PE) or single end (SE).                                                                                                           |
| `--concat_lanes`     | `false`                                                                                                                                      | Options: `false` and `true`. Default: `false`. If this boolean is specific, FASTQ files will be concatenated by sample. Used in cases where samples are divided across individual sequencing lanes. |
| `--csv_input`        | null                                                                                                                                         | Provide a CSV manifest file with the header: "sampleID,lane,fastq_1,fastq_2". See below for an example file. Fastq_2 is optional and used only in PE data. Fastq files can either be absolute paths to local files, or URLs to remote files. If remote URLs are provided, `--download_data` can be specified.
| `--download_data`    | null                                                                                                                                         | Requires `--csv_input`. When specified, read data in the CSV manifest will be downloaded from provided URLs with Aria2.
| `--gen_org`          | `mouse`                                                                                                                                      | Options: `mouse` and `human`.                                                                                                                                                                       |
| `--genome_build`     | `GRCm38`                                                                                                                                     | Mouse specific. Options: GRCm38 or GRCm39. If gen_org == human, build defaults to GRCm38.
| `--pdx`              | `false`                                                                                                                                      | Options: false, true. If specified, 'Xenome' is run on reads to deconvolute human and mouse reads. Human only reads are used in analysis. 
| `--strandedness_ref` | `'/projects/compsci/omics_share/human/GRCh38/transcriptome/indices/ensembl/v104/kallisto/kallisto_index'`                                    | Modfied kallisto index file used in strandedness determination. 
| `--strandedness_gtf` | `'/projects/compsci/omics_share/mouse/GRCm38/transcriptome/annotation/ensembl/v102/Mus_musculus.GRCm38.102.gtf'`                             | GTF file used with kallisto index file used in strandedness determination. 
| `--xenome_prefix`    |` /projects/compsci/omics_share/human/GRCh38/supporting_files/xenome/trans_human_GRCh38_84_NOD_based_on_mm10_k25`                             | Required when `--pdx` is specified. Xenome index for deconvolution of human and mouse reads. 
| `--min_pct_hq_reads` | `'0.0'                                                                                                                                       | The minimum percent of high-quality reads passing when trimming the fastq files.                                                                                                                    |
| `--hq_pct`           | `70`                                                                                                                                         | Percent of bases in a read that must be of high quality for the read to pass filter 
| `--rsem_ref_files`   | `/projects/omics_share/mouse/GRCm38/transcriptome/indices/ensembl/v102/bowtie2`                                                              | Pre-compiled index files. Refers to human indices when `--gen_org human`. JAX users should not change this, unless using `STAR` indices.                                                            |
| `--rsem_ref_prefix`  | `'Mus_musculus.GRCm38.dna.primary_assembly'`                                                                                                 | Prefix for index files. JAX users should not change this, unless using `STAR` indices. Refers to human indices when `--gen_org human`.                                                              |
| `--seed_length`      | `25`                                                                                                                                         | "Seed length used by the read aligner. Providing the correct value is important for RSEM. If RSEM runs Bowtie, it uses this value for Bowtie's seed length parameter."                              |
| `--rsem_aligner`     | `'bowtie2'`                                                                                                                                  | Options: `bowtie2` or `star`. The aligner algorithm used by RSEM. Note, if using STAR, point `rsem_ref_files` to STAR based indices.                                                                |
| `--picard_dict`      | `'/projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.toplevel.dict'`                                    | The coverage metric calculation step requires this file. Refers to human assembly when `--gen_org human`. JAX users should not change this parameter.                                               |
| `--ref_flat`         | `'/projects/omics_share/mouse/GRCm38/transcriptome/annotation/ensembl/v102/Mus_musculus.GRCm38.102.chr_patch_hapl_scaff.refFlat.txt'`        | The coverage metric calculation step requires this file. Refers to human assembly when `--gen_org human`. JAX users should not change this parameter.                                               |
| `--ribo_intervals`   | `'/projects/omics_share/mouse/GRCm38/transcriptome/annotation/ensembl/v102/Mus_musculus.GRCm38.102.chr_patch_hapl_scaff.rRNA.interval_list'` | The coverage metric calculation step requires this file. Refers to human assembly when `--gen_org human`. JAX users should not change this parameter.                                               |


There are three additional parameters that are human specific. They are: 

| Parameter     | Default                                                                                                                                   | Description                                                                                                                                                      |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--ref_fa`    | `'/projects/omics_share/human/GRCh38/genome/sequence/ensembl/v104/Homo_sapiens.GRCh38.dna.toplevel.fa'`                                   | Reference fasta to be used in alignment calculation as well as any downstream analysis. JAX users should not change this parameter. |

# Pipeline Default Outputs 

**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run. 
 
| Naming Convention                          | Description                                                                                                                                        |
| -----------------------------------------  | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `rnaseq_report.html`                       | Nextflow autogenerated report                                                                                                                      |
| `trace.txt`                                | Nextflow trace of processes                                                                                                                        |
| `multiqc`                                  | MultiQC report summarizing quality metrics across samples in the analysis run.                                                                     |                 
| `*/bam/*.genome.bam`                       | Output of rsem calculate expression module process RSEM\_ALIGNMENT\_EXPRESSION                                                                     |
| `*/bam/*.transcript.bam`                   | Output of rsem calculate expression module process RSEM\_ALIGNMENT\_EXPRESSION                                                                     |
| `*/stats/*.genes.results`                  | Output of rsem calculate expression module process RSEM\_ALIGNMENT\_EXPRESSION                                                                     |
| `*/stats/*.isoforms.results`               | Output of rsem calculate expression module process RSEM\_ALIGNMENT\_EXPRESSION                                                                     |
| `*/stats/*.fastq.gz_stat`                  | Statistics output from quality trimming using Jax Timmer process                                                                                   |
| `*/stats/*_summary_stats.txt`              | Concatenated stats. Output of SUMMARY\_STATS. Includes stats from: RSEM\_ALIGNMENT\_EXPRESSION, Jax Trimmer, PICARD\_COLLECTRNASEQMETRICS          |
| `*/stats/rsem_aln_*.stats`                 | Statistics output from RSEM\_ALIGNMENT\_EXPRESSION                                                                                                 |
| `*/stats/*_read_group.txt`                 | Read group information from sample processed. 

## PDX Outputs

**NOTE:** If `--pdx` is run, sample output directories vary slightly from above. Three output directories per sample are generated: 

1. `<SAMPLE_ID>`: with all `stats` generated for the sample as above with the addition of the following file: 
 
| Naming Convention                          | Description                                                                                                                                        |
| -----------------------------------------  | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `*xenome_stats.txt`                        | Xenome statistics file                                                                                                                             |


2. `<SAMPLE_ID>_human` with all human specific quantification (e.g., genes.results) and alignments (e.g, genome.bam) as above: 


3. `<SAMPLE_ID>_mouse` with all mouse specific quantification and outputs


# Pipeline Optional Outputs

These output will only be saved when `--keep_intermediate true` is specified. 

| Naming Convention                                      | Description (`--keep_intermediate true`)      |
| ------------------------------------------------------ | --------------------------------------------- |
| `*/*_read_group.txt`                                   | Read groups for fastq files from READ\_GROUPS |
| `*/bam/*_genome_bam_with_read_group_reorder.bam`       | From PICARD\_REORDERSAM                       |
| `*/bam/*_genome_bam_with_read_groups.bam`              | From PICARD\_ADDORREPLACEREADGROUPS           |
| `*/bam/*_sortsam.bam`                                  | From PICARD\_SORTSAM                          |


## CSV Input Sample Sheet

The required input header is: `sampleID,lane,fastq_1,fastq_2`. Samples can be provided either paired or un-paired. 

* The `sampleID` column is a unique identifies for each individual sample, which is associated with other samples based on status and patient ID.  
* The `lane` column contains lane information for individual samples. If a single sample ID is provided with multiple lanes, the sequences from each lane will be concatenated prior to analysis. 
* The `fastq_1` and `fastq_2` columns must contain absolute paths or URLs to read 1 and read 2 from an Illumina paired-end sequencing run.   

### Basic examples: 

#### An example PE csv file:

```
sampleID,lane,fastq_1,fastq_2
Sample_42,Lane_1,/path/to/sample_42_001_R1.fastq.gz,sample_42_001_R2.fastq.gz
Sample_42,Lane_2,/path/to/sample_42_002_R1.fastq.gz,sample_42_002_R2.fastq.gz
Sample_101,Lane_1,/path/to/sample_101_001_R1.fastq.gz,sample_101_001_R2.fastq.gz
Sample_10191,Lane_1,/path/to/sample_10191_001_R1.fastq.gz,sample_10191_001_R2.fastq.gz
```

#### An example SE csv file:

```
sampleID,lane,fastq_1,fastq_2
Sample_42,Lane_1,/path/to/sample_42_001_R1.fastq.gz,
Sample_42,Lane_2,/path/to/sample_42_002_R1.fastq.gz,
Sample_101,Lane_1,/path/to/sample_101_001_R1.fastq.gz,
Sample_10191,Lane_1,/path/to/sample_10191_001_R1.fastq.gz,
```
