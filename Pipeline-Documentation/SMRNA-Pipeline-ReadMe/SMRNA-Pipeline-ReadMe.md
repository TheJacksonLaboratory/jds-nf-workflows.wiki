# Small-RNA Sequencing (smRNA-Seq) Documentation

Note: This workflow was adapted from: nf-core/smrnaseq 2.2.4 and 2.4.0 workflows

## Small-RNA Pipeline (`--workflow smrnaseq`)

    •	Step 1: CSV sample file check  
    •	Step 2: FastQC raw reads 
    •	Step 3: Read trimming via Fastp
    •	Step 4: FastQC trimmed reads 
    •	Step 5: Mirtrace QC  
    •	Step 6: Remove contamination : tRNA  
    •	Step 7: Remove contamination : cDNA 
    •	Step 8: Remove contamination : ncRNA  
    •	Step 9: Map Mature  
    •	Step 10: Map Hairpin  
    •	Step 11: Map Genome  
    •	Step 12: Mirdeep Mapper and Mirdeep2 Run  
    •	Step 13: EdgeR report  
    •	Step 14: Seqcluster Collapse and Map Hairpin  
    •	Step 15: Mirtop Quant and Table Merge  
    •	Step 16: MultiQC report generation   


## smRNA-Seq Flowchart

```mermaid

flowchart TD
    A[Samplesheet Check] -->|Get fastq raw| B(Fastp)
    A --> |Raw fastq| Z(FastQC Raw)
    B --> |Trimmed fastq| Y(FastQC Trim)
    B --> |Trimmed fastq| C(Mirtrace QC)
    B --> |Trimmed fastq| D(Map tRNA)
    D --> |tRNA filtered fastq| E(Map cDNA)
    E --> |cDNA filtered fastq| F(Map ncRNA)
    F --> |ncRNA filtered fastq| G(Map Mature)
    F --> |ncRNA filtered fastq| X(Seqcluster Collapse)
    F --> |ncRNA filtered fastq| V(Mirdeep Mapper)
    X --> |Seqcluster fastq| W(Map Hairpin)
    G --> |Mature unmapped fastq| H(Map Hairpin)
    H --> |Mature hairpin unmapped fastq| I(Map Genome)
    G --> |BAM.idxstats | K(EdgeR)
    H --> |BAM.idxstats | K(EdgeR)
    W --> |Seqcluster.BAM | L(Mirtop Quant)
    L --> |Mirtop.tsv | M(Table Merge)
    V --> |Collapsed.fa, Refdb.arf | N(Mirdeep2 Run)
    Z --> O(MultiQC)
    Y --> O(MultiQC)
    G --> O(MultiQC)
    H --> O(MultiQC)
    I --> O(MultiQC)

```

## Parameters for smRNA-Seq Pipeline  

* `--pubdir`                
	* Default: `/<PATH>`                                                                         
	* Comment: The directory that the saved outputs will be stored.

* `--organize_by`           
	* Default: `sample`                                                                           
	* Comment: How to organize the output folder structure. Options: sample or analysis.

* `--cacheDir`              
	* Default: `/projects/omics_share/meta/containers`                                            
	* Comment: This is directory that contains cached Singularity containers. JAX users should not change this parameter.

* `-w`                      
	* Default: `/<PATH>`                                                                          
	* Comment: The directory that all intermediary files and nextflow processes utilize. This directory can become quite large. This should be a location on /fastscratch or other directory with ample storage.

* `--input`
        * Default: null
        * Comment: Provide a CSV manifest file with the header: "sample,fastq_1,fastq_2". See below for an example file. Fastq_2 is optional and used only in PE data. Fastq files can either be absolute paths to local files, or URLs to remote files. 

* `--extension`             
	* Default: `.fastq.gz`                                                                        
	* Comment: The expected extension for the input read files.

* `--pattern`               
	* Default: `"*_R{1,2}*"`                                                                      
	* Comment: The expected R1 / R2 matching pattern. The default value will match reads with names like this `READ_NAME_R1_MoreText.fastq.gz` or `READ_NAME_R1.fastq.gz`

* `--read_type`             
	* Default: `PE`                                                                               
	* Comment: Options: `PE` and `SE`. Default: `PE`. Type of reads: paired end (PE) or single end (SE).

* `--gen_org`               
	* Default: `mouse`                                                                            
	* Comment: Options: `mouse` and `human`.

* `--genome_build`          
	* Default: `GRCm38`                                                                           
	* Comment: Mouse specific. Options: GRCm38 or GRCm39. If gen_org == human, build defaults to GRCh38.

* `--ref_fa`                
	* Default: `'/projects/omics_share/mouse/GRCm38/genome/indices/ensembl/v102/bowtie/genome.fa'`                       
	* Comment: The reference fasta to be used throughout the process for alignment as well as any downstream analysis, points to human reference when * `--gen_org human`.       

* `--ref_fa_indices`        
	* Default: `'/projects/omics_share/mouse/GRCm38/genome/indices/ensembl/v102/bowtie/'`                    
	* Comment: Pre-compiled BOWTIE index files, points to human reference when * `--gen_org human`. JAX users should not change this parameter.                                                                                 

* `--gtf`                   
	* Default: `'/projects/omics_share/mouse/GRCm38/supporting_files/smrnaseq/gff3/mmu.gff3'`                      
	* Comment: miRBase .gff3 file with coordinates positions of precursor and miRNAs

* `--bowtie2_index_mature`              
	* Default: `'/projects/omics_share/mouse/GRCm38/supporting_files/smrnaseq/mature/bowtie/mature'`       
	* Comment: The full path BOWTIE2 index files for mature.

* `--bowtie2_index_hairpin`              
	* Default: `'/projects/omics_share/mouse/GRCm38/supporting_files/smrnaseq/hairpin/bowtie/hairpin'`       
	* Comment: The full path BOWTIE2 index files for hairpin.

* `--formatted_mature`              
	* Default: `'/projects/omics_share/mouse/GRCm38/supporting_files/smrnaseq/mature/mature.fa_igenome.fa_idx.fa'`       
	* Comment: The full path for formatted mature file

* `--formatted_hairpin`              
	* Default: `'/projects/omics_share/mouse/GRCm38/supporting_files/smrnaseq/hairpin/hairpin.fa_igenome.fa_idx.fa'`       
	* Comment: The full path for formatted hairpin file

* `--bowtie2_index_trna`              
	* Default: `'/projects/omics_share/mouse/GRCm38/supporting_files/smrnaseq/contamination/trna/bowtie2/mm10-tRNAs'`       
	* Comment: The full path BOWTIE2 index files for trna.

* `--bowtie2_index_cdna`              
	* Default: `'/projects/omics_share/mouse/GRCm38/supporting_files/smrnaseq/contamination/cdna/bowtie2/filtered_cDNA'`       
	* Comment: The full path BOWTIE2 index files for cdna.

* `--bowtie2_index_ncrna`              
	* Default: `'/projects/omics_share/mouse/GRCm38/supporting_files/smrnaseq/contamination/ncrna/bowtie2/filtered_ncRNA'`       
	* Comment: The full path BOWTIE2 index files for ncrna.

* `--mirtrace_species`           
	* Default: `mmu`                 
	* Comment: Species for miRTrace : hsa for human, mmu for mouse

* `--clip_r1`            
	* Default: ''   
	* Comment: The number of basepairs to remove from the 5’ end of read 1

* `--three_prime_clip_r1`      
	* Default: ''                  
	* Comment: The number of basepairs to remove from the 3’ end of read 1 AFTER adapter/quality trimming has been performed

* `--three_prime_adapter`         
	* Default: `AGATCGGAAGAGCACACGTCTGAACTCCAGTCA`             
	* Comment: Sequencing adapter sequence to use for trimming

* `--trim_fastq`             
	* Default: `true` 
	* Comment: Trim FastQ files

* `--fastp_min_length`        
	* Default: `17` 
	* Comment: Minimum filter length for raw reads

* `--fastp_max_length` 
	* Default: `100` 
	* Comment: Maximum filter length for raw reads 

* `--adapter_fasta` 
	* Default: `known_adapters.fa` 
	* Comment: Fasta with known miRNA adapter sequences for adapter trimming


** Note: some of the above descriptions were taken from [NF-Core SMRNASEQ v2.2.4 and v2.4.0 Usage documentation](https://nf-co.re/smrnaseq/usage)

### Read Type Note: 

If read type is specified as paired-end (PE) when single end (SE) data are passed to the workflow, an error will result: 


If the run is restarted with `--read_type SE` the error should resolve. 


### `--input` (this section taken from [NF-core v.3.3.1](https://raw.githubusercontent.com/nf-core/smrnaseq/refs/heads/master/docs/usage.md#--input))

You will need to create a samplesheet file with information about the samples in your experiment before running the pipeline. Use this parameter to specify its location. It has to be a comma-separated file with 6 columns, and a header row as shown in the examples below.

```bash
--input '[path to samplesheet file]'
```

#### Full samplesheet

The samplesheet must have at least 2 columns (sample and fastq1). A third column can be added if the sample is paired-end (fastq2). The pipeline will auto-detect whether a sample is single- or paired-end using the information provided in the samplesheet. In order to use the pipeline with your own data, first prepare a samplesheet with your input data that looks as follows:

```bash
sample,fastq_1
Clone1_N1,s3://ngi-igenomes/test-data/smrnaseq/C1-N1-R1_S4_L001_R1_001.fastq.gz
Clone1_N3,s3://ngi-igenomes/test-data/smrnaseq/C1-N3-R1_S6_L001_R1_001.fastq.gz
Clone9_N1,s3://ngi-igenomes/test-data/smrnaseq/C9-N1-R1_S7_L001_R1_001.fastq.gz
Clone9_N2,s3://ngi-igenomes/test-data/smrnaseq/C9-N2-R1_S8_L001_R1_001.fastq.gz
Clone9_N3,s3://ngi-igenomes/test-data/smrnaseq/C9-N3-R1_S9_L001_R1_001.fastq.gz
Control_N1,s3://ngi-igenomes/test-data/smrnaseq/Ctl-N1-R1_S1_L001_R1_001.fastq.gz
Control_N2,s3://ngi-igenomes/test-data/smrnaseq/Ctl-N2-R1_S2_L001_R1_001.fastq.gz
Control_N3,s3://ngi-igenomes/test-data/smrnaseq/Ctl-N3-R1_S3_L001_R1_001.fastq.gz
```

Each row represents a fastq file (single-end).

** Note: If a second fastq file is provided using another column, the extra data are ignored by this pipeline. The smRNA species should be sufficiently contained in the first read, and so the second read is superfluous data in this smRNA context.  



| Column      | Description                                                                                                                                      |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| `sample`    | Custom sample name. (Mandatory)                                                                                                                  |
| `fastq_1`   | Full path to FastQ file for read 1. File has to be zipped and have the extension ".fastq.gz" or ".fq.gz". (Mandatory)                            |
| `fastq_2`   | Full path to FastQ file for read 2. File has to be zipped and have the extension ".fastq.gz" or ".fq.gz". (Optional)                             |




# Pipeline Default Outputs 

**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run.  

### `samtools`

| Naming Convention                | Description                                         |
| -------------------------------- | --------------------------------------------------- |
| `SAMPLEID*.bam.flagstat`         | Counts of alignments for each FLAG type             |
| `SAMPLEID*.bam.idxstats`         | Alignment summary statistics                        |
| `SAMPLEID*.bam.stats`            | Comprehensive statistics from alignment file         |

### `edger`

| Naming Convention                              | Description                                                                                                                      |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `[mature/hairpin]_normalized_CPM.txt`          | TMM normalized counts of reads aligned to mature miRNAs/miRNA precursors                                                         |
| `[mature/hairpin]_logtpm.[csv/txt]`            | Dendrograms of distance among samples based on the expression profile of mature miRNAs/miRNA precursors                          |
| `[mature/hairpin]_counts.csv`                  | The number of sequencing reads that mapped to mature/hairpin                                                                     |
| `[mature/hairpin]_unmapped_read_counts.txt`    | The number of sequencing reads that did not map to mature/hairpin                                                                |

### `mirtop`

| Naming Convention                | Description                                                                                                         |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `mirtop.gff`                     | mirGFF3 file containing miRNA annotations                                                                           |
| `mirtop.tsv`                     | Tabular version of the GFF3 file for easy integration with downstream analysis                                      |
| `mirtop_rawData.tsv`             | File compatible with the isomiRs Bioconductor package for isomiR analysis                                           |
| `stats/mirtop_stats.txt`         | Tabular file with miRNA counts after summarizing unique isomiRs for each miRNA                                      |

### `mirtrace`

| Naming Convention                | Description                                                                                                         |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `mirtrace-report.html`           | Interactive HTML report summarizing all output statistics from miRTrace                                             |
| `mirtrace-results.json`          | JSON file with all output statistics from miRTrace                                                                  |
| `mirtrace-stats-*.tsv`           | Tab-separated statistics files                                                                                      |
| `qc_passed_reads.all.collapsed`  | FASTA file per sample with sequence reads that passed QC in miRTrace                                                |
| `qc_passed_reads.rnatype_unknown.collapsed` | FASTA file per sample with unknown reads in the RNA type analysis                                     |


## Cross sample fastq quality results are found in:

### `fastqc`

| Naming Convention                | Description                                         |
| -------------------------------- | --------------------------------------------------- |
| `SAMPLEID*fastqc.html`           | HTML FastQC report from raw FASTQ                   |
| `SAMPLEID*fastqc.zip`            | FastQC files in ZIP format from raw FASTQ           |
| `SAMPLEID*fastp_fastqc.html`     | HTML FastQC report from trimmed FASTQ               |
| `SAMPLEID*fastp_fastqc.zip`      | FastQC files in ZIP format from trimmed FASTQ       |

### `multiqc`

| Naming Convention         | Description                                                                                                         |
|-------------------------- |---------------------------------------------------------------------------------------------------------------------|
| `multiqc_report.html`     | A single HTML report summarizing all samples in your project. Most of the pipeline QC results are visualized here.  |

## Individual sample results: 

### `mirdeep2` and `stats`

| Naming Convention                                   | Description                                                                                       |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `SAMPLEID/mirdeep/*_reads_vs_refdb.arf`             | Deep sequencing reads mapped to a reference genome in miRDeep2 ARF format                         |
| `SAMPLEID/mirdeep/*_collapsed.fa`                   | FASTA file with processed reads                                                                   |
| `SAMPLEID/mirdeep2/result_*_collapsed.bed`          | File with the known and novel miRNAs in BED format                                                |
| `SAMPLEID/mirdeep2/result_*_collapsed.csv`          | Overview of all detected miRNAs (known and novel) in CSV format                                   |
| `SAMPLEID/mirdeep2/result_*_collapsed.html`         | HTML report with an overview of all detected miRNAs (known and novel)                             |
| `SAMPLEID/stats/*fastp.{log,json,html}`             | Fastp trimming metrics (log, JSON, and HTML formats)                                              |
| `SAMPLEID/stats/*_bowtie.log`                       | Alignment summary statistics for tRNA, cDNA, and ncRNA                                            |
| `SAMPLEID/stats/filtered.*.stats`                   | Filtered read count statistics for tRNA, cDNA, and ncRNA                                          |


## Additional result output: 


| Naming Convention              | Description                                                                         |
| ------------------------------ | ------------------------------------------------------------------------------------|
| `smrnaseq_report_*.html`       | Nextflow autogenerated report.                                                      |
| `trace`                        | Nextflow autogenerated trace report for resource usage in tabular text format.      |


# Pipeline Options Outputs

If the workflow is run with `--keep_intermediate true` additional outputs will be saved out. This option is only recommended for debugging purposes. 
