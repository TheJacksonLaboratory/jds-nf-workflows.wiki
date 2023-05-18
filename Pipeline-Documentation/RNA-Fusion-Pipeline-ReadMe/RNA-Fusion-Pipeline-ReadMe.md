# Chromatin Immunoprecipitation Sequencing (ChIP-Seq) Documentation

## RNA Fusion Pipeline (--workflow rna_fusion)

    •	Step 1: Unzip compressed fastq files  
    •	Step 2: FastQC  
    •	Step 3: If PDX: Xenome human / mouse read disambiguation   
    •	Step 4: STAR for Arriba, sort and index BAM  
    •	Step 5: Arriba  
    •	Step 6: Fusioncatcher  
    •	Step 7: Jaffa  
    •	Step 8: Kallisto quantification and insert size computation for Pizzly  
    •	Step 9: Pizzly    
    •	Step 10: STAR for Squid, and sort BAM
    •	Step 11: Squid  
    •	Step 12: Squid annotation  
    •	Step 13: Star Fusion  
    •	Step 14: Fusion Report  
    •	Step 15: MultiQC report generation  


## Parameters for RNA Fusion Pipeline


| Parameter                          | Default                                                                                                                                      | Description                                                                                                                                                                                         |
| -------------------                | -------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--pubdir`                         | `/<PATH> `                                                                                                                                   | The directory that the saved outputs will be stored.
| `--organize_by`                    | `sample`                                                                                                                                     | How to organize the output folder structure. Options: sample or analysis.
| `--cacheDir`                       | `/projects/omics_share/meta/containers`                                                                                                      | This is directory that contains cached Singularity containers. JAX users should not change this parameter.
| `-w`                               | `/<PATH>`                                                                                                                                    | The directory that all intermediary files and nextflow processes utilize. This directory can become quite large. This should be a location on /fastscratch or other directory with ample storage.
| `--sample_folder`                  | `/<PATH>`                                                                                                                                    | The path to the folder that contains all the samples to be run by the pipeline. The files in this path can also be symbolic links.                                                                  |
| `--extension`                      | `.fastq.gz`                                                                                                                                  | The expected extension for the input read files.                                                                                                                                                    |
| `--pattern`                        | `"*_R{1,2}*"`                                                                                                                                | The expected R1 / R2 matching pattern. The default value will match reads with names like this `READ_NAME_R1_MoreText.fastq.gz` or `READ_NAME_R1.fastq.gz`                                          |
| `--read_type`                      | `PE`                                                                                                                                         | Options: `PE` and `SE`. Default: `PE`. Type of reads: paired end (PE) or single end (SE).                                                                                                           |
| `--concat_lanes`                   | `false`                                                                                                                                      | Options: `false` and `true`. Default: `false`. If this boolean is specific, FASTQ files will be concatenated by sample. Used in cases where samples are divided across individual sequencing lanes. |
| `--csv_input`                      | null                                                                                                                                         | Provide a CSV manifest file with the header: "sampleID,lane,fastq_1,fastq_2". See below for an example file. Fastq_2 is optional and used only in PE data. Fastq files can either be absolute paths to local files, or URLs to remote files. If remote URLs are provided, `--download_data` can be specified.
| `--download_data`                  | null                                                                                                                                         | Requires `--csv_input`. When specified, read data in the CSV manifest will be downloaded from provided URLs with Aria2.
| `--gen_org`                        | `human`                                                                                                                                      | Options: `mouse` and `human`.                                                                                                                                                                       |
`--xenome_prefix`                    | `/projects/compsci/omics_share/human/GRCh38/supporting_files/xenome/trans_human_GRCh38_84_NOD_based_on_mm10_k25`                             | Xenome index for deconvolution of human and mouse reads. Used when `--pdx` is specified. 
`--read_length`                      | `150`                                                                                                                                        | Options: 75, 100, 150. Changed relative to sample read length.
`--star_index`                       | `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/star/star-2.7.4a-150bp`                                                 | STAR index used by several tools. Change the index relative to sample read length. Read length options: 75, 100, 150. 
`--star_fusion_star_index `          | `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/starfusion/star-150`                                                    | STAR-fusion index. Change the index relative to sample read length. Read length options: 75, 100, 150. 
`--gencode_gtf`                      | `/projects/compsci/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/gencode/gencode.v37.annotation.gtf.revised.custom.gtf`          | GTF file used by several callers (Arriba, Pizzly, Squid, StarFusion). This file is used to build STAR refrences for these callers and it should not be changed unless other indicies are also updated. 
`--ensembl_gtf`                      | `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/ensembl/Homo_sapiens.GRCh38.102.gtf`                                    | GTF file used by JAFFA. Jaffa uses a slightly different implmentation of calling etc., and this is the recommended GTF. 
`--fasta`                            | `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/ensembl/Homo_sapiens.GRCh38.102.all.fa`                                 | Genomic FASTA file used by fusion callers. STAR refrences were built from this file, and it should not be changed unless other indicies are also updated. 
`--arriba_star_args`                 | `<see_config_file>`                                                                                                                          | Arriba recommended argument string for STAR alignment. See the rna_fusion.config file for specific arguments used. 
`--arriba_blacklist`                 | `/projects/compsci/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/arriba/blacklist_hg38_GRCh38_v2.4.0.tsv.gz`                     | Arriba provided blacklist of difficult regions for fusion calling: https://arriba.readthedocs.io/en/latest/input-files/
`--arriba_known_fusions`             | `/projects/compsci/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/arriba/known_fusions_hg38_GRCh38_v2.4.0.tsv.gz`                 | Arriba provided list of known fusions: https://arriba.readthedocs.io/en/latest/input-files/
`--arriba_protein_domains`           | `/projects/compsci/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/arriba/protein_domains_hg38_GRCh38_v2.4.0.gff3`                 | Arriba provided known protein domains: https://arriba.readthedocs.io/en/latest/input-files/
`--fusioncatcher_ref`                | `/projects/compsci/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/fusioncatcher/human_v102`                                       | Fusion catcher provided reference files: http://sourceforge.net/projects/fusioncatcher/files/data/
`--fusioncatcher_limitSjdbInsertNsj` | `2000000`                                                                                                                                    | STAR option used by fusioncatcher: maximum number of junction to be inserted to the genome on the fly at the mapping stage 
`--jaffa_ref_dir`                    | `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/jaffa/`                                                                 | Jaffa provided reference files: https://github.com/Oshlack/JAFFA/wiki/Download
`--kallisto_index`                   | `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/pizzly/Homo_sapiens.GRCh38.102.cdna.all.kallisto-0.48.0.index`          | Kallisto alignment index. 
`--transcript_fasta`                 | `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/ensembl/Homo_sapiens.GRCh38.102.cdna.all.fa.gz`                         | Transcriptome FASTA file used by Pizzly. 
`--squid_star_args`                  | `<see_config_file>`                                                                                                                          | Squid recommended argument string for STAR alignment. See the rna_fusion.config file for specific arguments used. 
`--star_fusion_ref`                  | `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/starfusion/ctat_genome_lib_build_dir`                                   | star-fusion reference file set. Build from the above GTF and FASTA.
`--star_fusion_opt`                  | `null`                                                                                                                                       | Additional star-fusion options can be provided. 
`--fusion_report_opt`                | `null`                                                                                                                                       | Additional fusion-report options can be provided. 
`--databases`                        | `/projects/compsci/omics_share/human/GRCh38/supporting_files/rna_fusion_dbs`                                                                 | Fusion-report databases of known fusion events. Used in report generation only. 
`--pdx`                              | `false`                                                                                                                                      | Options: false, true. If specified, 'Xenome' is run on reads to deconvolute human and mouse reads. Human only reads are used in analysis. 




# Pipeline Default Outputs 

**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run. 
 
| Naming Convention                                   | Description                                                                                                                                        
| -----------------------------------------           | -------------------------------------------------------------------------------------------------------------------------------------------------- 
| `rnaseq_report.html`                                | Nextflow autogenerated report                                                                                                                      
| `trace.txt`                                         | Nextflow trace of processes                                                                                                                        
| `multiqc`                                           | MultiQC report summarizing quality metrics across samples in the analysis run.                                                                                            
| `*/fusion-report/*`                                 | Directory containing the output from fusion report. Open `index.html` to access. Indivdiaul fusions are summarized in HTML files references in the index. 
| `*/fusion-report/*fusion_list_filtered.tsv`         | List of fusions with 2 or more supporting callers.
| `*/fusion-report/*fusion_list.tsv`                  | List of all detected fusions.
| `*/fusion-report/fusions.json`                      | JSON file summarizing output from Fusion report.
| `*/stats/*_R1_fastqc.html`                          | FastQC report.  
| `*/stats/*_R2_fastqc.html`                          | FastQC report.  
| `*/stats/*R1_fastqc.zip`                            | FastqQC report.  
| `*/stats/*R2_fastqc.zip`                            | FastqQC report.  
| `*/stats/*xenome_stats.txt`                         | Xenome statistics file, when `--pdx` is run.                                                                             
| `*/fusions/*arriba_fusions_discarded.tsv`           | Arriba discarded fusions.
| `*/fusions/*arriba_fusions.tsv`                     | Arriba called fusions.
| `*/fusions/*fusioncatcher_fusions.txt`              | Fusioncatcher called fusions.
| `*/fusions/*fusioncatcher_summary.txt`              | Fusioncatcher summary output.
| `*/fusions/*jaffa_fusions.csv`                      | Jaffa called fusions.
| `*/fusions/*pizzly_fusions.txt`                     | Pizzly called fusions.
| `*/fusions/*squid_fusions_annotated.txt`            | Squid called and annotated fusions.
| `*/fusions/*star-fusion_abridged.coding_effect.tsv` | Star fusion abridged coding effect filtered fusions.
| `*/fusions/*star-fusion_abridged.tsv`               | Star fusion abrided fusion results.
| `*/fusions/*star-fusion_fusions.tsv`                | Star fusion called fusions/

# Pipeline Options Outputs

If the workflow is run with `--keep_intermediate true` additonal outputs will be saved out. This option is only recommended for debugging purposes. 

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
