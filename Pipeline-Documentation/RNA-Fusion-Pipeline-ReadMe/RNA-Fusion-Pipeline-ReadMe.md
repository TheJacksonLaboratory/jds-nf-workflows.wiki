# RNA Fusion Documentation

## RNA Fusion Pipeline (`--workflow rna_fusion`)

    •	Step 1: Unzip compressed fastq files  
    •	Step 2: FastQC  
    •	Step 3.1: If PDX: Xengsort human / mouse read disambiguation  
    •   Step 3.2: HLA Typing (Optional, PDX, Human Samples Only)
    •   Step 3.3: HLA Typing (Optional, non-PDX, Human Samples Only) 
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


## RNA Fusion Flowchart

```mermaid
flowchart TD

	p1((Sample))
	p2[GUNZIP]
	p3[FASTQC]
	p3h[HLA_TYPING]

	p4[XENGSORT_CLASSIFY]

	p5[STAR_ARRIBA]

	p6[SORT_ARRIBA]
	p7[INDEX_ARRIBA]

	p8[ARRIBA]

	p9[FUSIONCATCHER]

	p10[JAFFA]

	p11[KALLISTO_QUANT]
	p12[KALLISTO_INSERT_SIZE]

	p13[PIZZLY]

	p14[STAR_SQUID]

	p15[SAMTOOLS_VIEW_SQUID]

	p16[SORT_SQUID]

	p17[SQUID]

	p18[SQUID_ANNOTATE]
	p19[STAR_FUSION]

	p20[FUSION_REPORT]

	p21[MULTIQC]

	o1([Arriba Fusion Calls]):::output
	o2([Fusioncatcher Fusion Calls]):::output
	o3([Jaffa Fusion Calls]):::output
	o4([Pizzly Fusion Calls]):::output
	o5([Squid Fusion Calls]):::output
	o6([STAR_Fusion Fusion Calls]):::output
	o7([Merged Fusion<br>Report]):::output
	o8([MultiQC Report]):::output

	note1((Human<br>Reads))
	note2((Total<br>Reads))

	p1 --> p2
	p2 -->  |Default| note2
	p2 --> p3
	p2 -..-> |Human Samples| p3h
	p2 -..-> |PDX Samples| p4
	p4 -..-> note1
	p4 -..-> |Human Reads| p3h
	p4 -..-> p21
	note1 -..-> p5
	note1 -..-> p9
	note1 -..-> p10
	note1 -..-> p11
	note1 -..-> p14
	note1 -..-> p19

	note2 --> p5
	p5 --> p6
	p6 --> p7
	p7 --> p8
	p8 --> o1


	note2 --> p9
	p9 --> o2

	note2 --> p10
	p10 --> o3

	note2 --> p11
	p11 --> p12
	p12 --> p13
	p13 --> o4

	note2 --> p14
	p14 --> p15
	p15 --> p16
	p16 --> p17
	p17 --> p18
	p18 --> o5

	note2 --> p19
	p19 --> o6

	o1 --> p20
	o2 --> p20
	o3 --> p20
	o4 --> p20
	o5 --> p20
	o6 --> p20

	p20 --> o7
	o7 --> p21

	subgraph qc [  ]
		p3 --> p21
		p21 --> o8
	end

classDef output fill:#90aaff,stroke:#6c8eff,stroke-width:2px,color:#000000

 ```


## RNAFUSION with HLA Typing on human reads

By default, this workflow supports HLA typing processing.
When `--hla_typing = false` is specified, this workflow disables HLA typing processing.


## Parameters for RNA Fusion Pipeline


* `--pubdir`                         
  	* Default: `/<PATH>`                                                                                                                                   
	* Comment: The directory that the saved outputs will be stored.

* `--cacheDir`                       
	* Default: `/projects/omics_share/meta/containers`                                                                                                      
	* Comment: This is directory that contains cached Singularity containers. JAX users should not change this parameter.

* `-w`                               
	* Default: `/<PATH>`                                                                                                                                    
	* Comment: The directory that all intermediary files and nextflow processes utilize. This directory can become quite large. This should be a location on /fastscratch or other directory with ample storage.

* `--sample_folder`                  
	* Default: `/<PATH>`                                                                                                                                    
	* Comment: The path to the folder that contains all the samples to be run by the pipeline. The files in this path can also be symbolic links.                                                                  

* `--extension`                      
	* Default: `.fastq.gz`                                                                                                                                  
	* Comment: The expected extension for the input read files.       

* `--pattern`                        
	* Default: `"*_R{1,2}*"`                                                                                                                                
	* Comment: The expected R1 / R2 matching pattern. The default value will match reads with names like this `READ_NAME_R1_MoreText.fastq.gz` or `READ_NAME_R1.fastq.gz`                                          

* `--read_type`                      
	* Default: `PE`                                                                                                                                         
	* Comment: Options: `PE` and `SE`. Default: `PE`. Type of reads: paired end (PE) or single end (SE).                                                                                                           

* `--concat_lanes`                   
	* Default: `false`                                                                                                                                      
	* Comment: Options: `false` and `true`. Default: `false`. If this boolean is specified, FASTQ files will be concatenated by sample. Used in cases where samples are divided across individual sequencing lanes. 

* `--csv_input`                      
	* Default: null                                                                                                                                         
	* Comment: Provide a CSV manifest file with the header: "sampleID,lane,fastq_1,fastq_2". See below for an example file. Fastq_2 is optional and used only in PE data. Fastq files can either be absolute paths to local files, or URLs to remote files. If remote URLs are provided, * `--download_data` can be specified.

* `--download_data`                  
	* Default: null                                                                                                                                         
	* Comment: Requires * `--csv_input`. When specified, read data in the CSV manifest will be downloaded from provided URLs with Aria2.

* `--gen_org`                        
	* Default: `human`                                                                                                                                      
	* Comment: Options: `mouse` and `human`.   

* `--pdx` 
	* Default: `false` 
	* Comment: Options: false, true. If specified, 'Xengsort' is run on reads to deconvolute human and mouse reads. Human only reads are used in analysis. 


* `--hla_typing`  
    * Default: `true`  
    * Comment: Options: `false`, `true`. If specified 'false', the HLA typing processing step will be skipped.


* `--ref_fa` 
	* Default: `'/projects/omics_share/human/GRCh38/genome/sequence/gatk/Homo_sapiens_assembly38.fasta'` 
	* Comment: Xengsort graft fasta file. Used by Xengsort Index when `--pdx` is run, and xengsort_idx_path is `null` or false.  

* `--xengsort_host_fasta` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/genome/sequence/imputed/rel_2112_v8/NOD_ShiLtJ.39.fa'`
	* Comment: Xengsort host fasta file. Used by Xengsort Index when `--pdx` is run, and xengsort_idx_path is `null` or false.  

* `--xengsort_idx_path` 
	* Default: `'/projects/compsci/omics_share/human/GRCh38/supporting_files/xengsort'`
	* Comment:  Xengsort index for deconvolution of human and mouse reads. Used when `--pdx` is run. If `null`, Xengsort Index is run using ref_fa and host_fa.  

* `--xengsort_idx_name` 
	* Default: `'hg38_GRCm39-NOD_ShiLtJ'`
	* Comment: Xengsort index name associated with files located in `xengsort_idx_path` or name given to outputs produced by Xengsort Index.  

* `--read_length`                      
	* Default: `150`                                                                                                                                        
	* Comment: Options: 75, 100, 150. Changed relative to sample read length.

* `--star_index`                       
	* Default: `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/star/star-2.7.4a-150bp`                                                 
	* Comment: STAR index used by several tools. Change the index relative to sample read length. Read length options: 75, 100, 150. 

* `--star_fusion_star_index `          
	* Default: `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/starfusion/star-150`                                                    
	* Comment: STAR-fusion index. Change the index relative to sample read length. Read length options: 75, 100, 150. 

* `--gencode_gtf`                      
	* Default: `/projects/compsci/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/gencode/gencode.v37.annotation.gtf.revised.custom.gtf`          
	* Comment: GTF file used by several callers (Arriba, Pizzly, Squid, StarFusion). This file is used to build STAR references for these callers and it should not be changed unless other indicies are also updated. 

* `--ensembl_gtf`                      
	* Default: `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/ensembl/Homo_sapiens.GRCh38.102.gtf`                                    
	* Comment: GTF file used by JAFFA. Jaffa uses a slightly different implmentation of calling etc., and this is the recommended GTF. 

* `--fasta`                            
	* Default: `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/ensembl/Homo_sapiens.GRCh38.102.all.fa`                                 
	* Comment: Genomic FASTA file used by fusion callers. STAR references were built from this file, and it should not be changed unless other indicies are also updated. 

* `--arriba_star_args`                 
	* Default: `<see_config_file>`                                                                                                                          
	* Comment: Arriba recommended argument string for STAR alignment. See the rna_fusion.config file for specific arguments used. 

* `--arriba_blacklist`                 
	* Default: `/projects/compsci/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/arriba/blacklist_hg38_GRCh38_v2.4.0.tsv.gz`                     
	* Comment: Arriba provided blacklist of difficult regions for fusion calling: https://arriba.readthedocs.io/en/latest/input-files/

* `--arriba_known_fusions`             
	* Default: `/projects/compsci/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/arriba/known_fusions_hg38_GRCh38_v2.4.0.tsv.gz`                 
	* Comment: Arriba provided list of known fusions: https://arriba.readthedocs.io/en/latest/input-files/

* `--arriba_protein_domains`           
	* Default: `/projects/compsci/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/arriba/protein_domains_hg38_GRCh38_v2.4.0.gff3`                 
	* Comment: Arriba provided known protein domains: https://arriba.readthedocs.io/en/latest/input-files/

* `--fusioncatcher_ref`                
	* Default: `/projects/compsci/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/fusioncatcher/human_v102`                                       
	* Comment: Fusion catcher provided reference files: http://sourceforge.net/projects/fusioncatcher/files/data/

* `--fusioncatcher_limitSjdbInsertNsj` 
	* Default: `2000000`                                                                                                                                    
	* Comment: STAR option used by fusioncatcher: maximum number of junction to be inserted to the genome on the fly at the mapping stage 

* `--jaffa_ref_dir`                    
	* Default: `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/jaffa/`                                                                 
	* Comment: Jaffa provided reference files: https://github.com/Oshlack/JAFFA/wiki/Download

* `--kallisto_index`                   
	* Default: `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/pizzly/Homo_sapiens.GRCh38.102.cdna.all.kallisto-0.48.0.index`          
	* Comment: Kallisto alignment index. 

* `--transcript_fasta`                 
	* Default: `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/ensembl/Homo_sapiens.GRCh38.102.cdna.all.fa.gz`                         
	* Comment: Transcriptome FASTA file used by Pizzly. 

* `--squid_star_args`                  
	* Default: `<see_config_file>`                                                                                                                          
	* Comment: Squid recommended argument string for STAR alignment. See the rna_fusion.config file for specific arguments used. 

* `--star_fusion_ref`                  
	* Default: `/projects/omics_share/human/GRCh38/transcriptome/indices/rna_fusion/starfusion/ctat_genome_lib_build_dir`                                   
	* Comment: star-fusion reference file set. Build from the above GTF and FASTA.

* `--star_fusion_opt`                  
	* Default: `null`                                                                                                                                       
	* Comment: Additional star-fusion options can be provided. 

* `--fusion_report_opt`                
	* Default: `null`                                                                                                                                       
	* Comment: Additional fusion-report options can be provided. 

* `--databases`                        
	* Default: `/projects/compsci/omics_share/human/GRCh38/supporting_files/rna_fusion_dbs`                                                                 
	* Comment: Fusion-report databases of known fusion events. Used in report generation only. 

# Pipeline Default Outputs 

**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run. 
 
| Naming Convention                                   | Description                                                                                                                                        
| -----------------------------------------           | -------------------------------------------------------------------------------------------------------------------------------------------------- 
| `rnaseq_report.html`                                | Nextflow autogenerated report                                                                                                                      
| `trace.txt`                                         | Nextflow trace of processes                                                                                                                        
| `multiqc`                                           | MultiQC report summarizing quality metrics across samples in the analysis run.                                                                                            
| `*/fusion-report/*`                                 | Directory containing the output from fusion report. Open `index.html` to access. Individual fusions are summarized in HTML files references in the index. 
| `*/fusion-report/*fusion_list_filtered.tsv`         | List of fusions with 2 or more supporting callers.
| `*/fusion-report/*fusion_list.tsv`                  | List of all detected fusions.
| `*/fusion-report/fusions.json`                      | JSON file summarizing output from Fusion report.
| `*/stats/*_R1_fastqc.html`                          | FastQC report.  
| `*/stats/*_R2_fastqc.html`                          | FastQC report.  
| `*/stats/*R1_fastqc.zip`                            | FastqQC report.  
| `*/stats/*R2_fastqc.zip`                            | FastqQC report.  
| `*/stats/*xengsort_log.txt`                         | Xengsort statistics file, when `--pdx` is run.                                                                             
| `*/fusions/*arriba_fusions_discarded.tsv`           | Arriba discarded fusions.
| `*/fusions/*arriba_fusions.tsv`                     | Arriba called fusions.
| `*/fusions/*fusioncatcher_fusions.txt`              | Fusioncatcher called fusions.
| `*/fusions/*fusioncatcher_summary.txt`              | Fusioncatcher summary output.
| `*/fusions/*jaffa_fusions.csv`                      | Jaffa called fusions.
| `*/fusions/*pizzly_fusions.txt`                     | Pizzly called fusions.
| `*/fusions/*squid_fusions_annotated.txt`            | Squid called and annotated fusions.
| `*/fusions/*star-fusion_abridged.coding_effect.tsv` | Star fusion abridged coding effect filtered fusions.
| `*/fusions/*star-fusion_abridged.tsv`               | Star fusion abridged fusion results.
| `*/fusions/*star-fusion_fusions.tsv`                | Star fusion called fusions/
| `hla_typing/out/*_result.tsv`                       | Genotyping predictions produced by OptiType from human sample processed.                                                                           |
| `hla_typing/out/*_coverage_plot.pdf`                | Quality control graphic produced by OptiType from human sample processed.                                                                          |




# Pipeline Optional Outputs

If the workflow is run with `--keep_intermediate true` additional outputs will be saved out. This option is only recommended for debugging purposes. 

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
