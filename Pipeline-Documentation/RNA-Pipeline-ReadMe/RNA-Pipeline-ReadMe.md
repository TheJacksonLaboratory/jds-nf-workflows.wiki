# RNA sequencing Documentation 

## RNA-Sequencing Pipeline (`--workflow rnaseq`)  

    •	Step 1: Fastp read quality and adapter trimming   
    •	Step 2.1: HLA Typing (Optional, Human Samples Only) 
    •	Step 2.2: RSEM  
    •	Step 3: Get Read Group Information  
    •	Step 4: Picard Alignment Metrics  
    •	Step 5: Summary Stats  
    •	Step 6: MultiQC 

If PDX (`--pdx`):  

    •	Step 1: Fastp read quality and adapter trimming   
    •	Step 2: Xengsort human / mouse read disambiguation   
    •	Step 2: RSEM on human reads   
    •	Step 3: EBV-associated lymphoma classifier 
    •	Step 4: Get Read Group Information for human reads  
    •	Step 5: Picard Alignment Metrics for human reads  
    •	Step 6: Summary Stats for human reads  
    •	Step 2: RSEM on mouse reads  
    •	Step 3: Get Read Group Information for mouse reads  
    •	Step 4: Picard Alignment Metrics for mouse reads  
    •	Step 5: Summary Stats for mouse reads  
    •	Step 7: MultiQC report generation 

If UMI (`--umi`):  
 
    •	Step 1: Extract UMI sequences via UMI-tools (if required)  
    •	Step 2: Fastp read quality and adapter trimming  
    •	Step 3: STAR alignment 
    •	Step 4: Read deduplication via UMI-tools  
    •	Step 5: RSEM  
    •	Step 6: Get Read Group Information  
    •	Step 7: Picard Alignment Metrics  
    •	Step 8: Summary Stats  
    •	Step 9: MultiQC 

## RNA - Flowchart

```mermaid
flowchart TD
    p0((Sample))
    p1[FASTP]
    p1h[HLA_TYPING]
    p2[GET_READ_LENGTH]
    p3[FASTQC]
    p4[CHECK_STRANDEDNESS]
    j1((Library<br>Information))
    p6[RSEM_ALIGNMENT_EXPRESSION]
    o1([Gene Counts]):::output
    o2([Isoform Counts]):::output
    o3([Genome BAM]):::output
    o4([Isoform BAM]):::output
    p8[READ_GROUPS]
    p9[PICARD_ADDORREPLACEREADGROUPS]
    p10[PICARD_REORDERSAM]
    p11[PICARD_SORTSAM]
    p12[PICARD_COLLECTRNASEQMETRICS]

    p19[MULTIQC]
    o10([MultiQC Report]):::output
    p0 -->|Raw Reads| p1
    subgraph top [  ]
    p1 --> p2
    p1 --> p4
    p2 --> j1
    p4 --> j1
    end
    j1 --> p6

    subgraph human [  ]

    p1 -..-> |Human Samples| p1h
    p6 --> o1
    p6 --> o2
    p6 --> o3
    p6 --> o4
    o3 --> p8
    p8 --> p9
    p9 --> p10
    p10 --> p11
    end
    
    
    subgraph qc [   ]
    p1 --> p3
    p11 --> p12
    p3 --> p19
    p6 --> p19
    p12 --> p19
    p19 --> o10
    end

classDef output fill:#90aaff,stroke:#6c8eff,stroke-width:2px,color:#000000

style top stroke:#333,stroke-width:2px
style human stroke:#333,stroke-width:2px
style qc stroke:#333,stroke-width:2px
```


## RNA - PDX Flowchart (`--pdx`)

```mermaid
flowchart TD
    p0((Sample))
    p1[FASTP]
    p2[GET_READ_LENGTH]
    p3[FASTQC]
    p4[CHECK_STRANDEDNESS]
    j1((Library<br>Information))
    p5[XENGSORT_CLASSIFY]
    p6[RSEM_ALIGNMENT_EXPRESSION_HUMAN]
    o1([Human Gene Counts]):::output
    o2([Human Isoform Counts]):::output
    o3([Human Genome BAM]):::output
    o4([Human Isoform BAM]):::output
    p7[LYMPHOMA_CLASSIFIER]
    o5([EBV Classifier Score]):::output
    p8[READ_GROUPS_HUMAN]
    p9[PICARD_ADDORREPLACEREADGROUPS_HUMAN]
    p10[PICARD_REORDERSAM_HUMAN]
    p11[PICARD_SORTSAM_HUMAN]
    p12[PICARD_COLLECTRNASEQMETRICS_HUMAN]
    p13[RSEM_ALIGNMENT_EXPRESSION_MOUSE]
    o6([Mouse Gene Counts]):::output
    o7([Mouse Isoform Counts]):::output
    o8([Mouse Genome BAM]):::output
    o9([Mouse Isoform BAM]):::output
    p14[READ_GROUPS_MOUSE]
    p15[PICARD_ADDORREPLACEREADGROUPS_MOUSE]
    p16[PICARD_REORDERSAM_MOUSE]
    p17[PICARD_SORTSAM_MOUSE]
    p18[PICARD_COLLECTRNASEQMETRICS_MOUSE]
    p19[MULTIQC]
    o10([MultiQC Report]):::output
    
    p0 -->|Raw Reads| p1
    subgraph top [  ]
    p1 --> p2
    p1 --> p4
    p1 --> p5
    p2 --> j1
    p4 --> j1
    end
    j1 --> p6

    subgraph human [  ]
    p5 -- "Xengsort:<br>Human Reads" --> p6
    p6 --> o1
    p6 --> o2
    p6 --> o3
    p6 --> o4
    o1 --> p7
    p7 --> o5
    o3 --> p8
    p8 --> p9
    p9 --> p10
    p10 --> p11

    end
    p5 -- "Xengsort:<br>Mouse Reads" --> p13
    subgraph mouse [  ]
    j1 --> p13
    p13 --> o6
    p13 --> o7
    p13 --> o8
    p13 --> o9
    o8 --> p14
    p14 --> p15
    p15 --> p16
    p16 --> p17

    end
    subgraph qc [   ]
    p17 --> p18
    p1 --> p3
    p5 --> p19
    p3 --> p19
    p6 --> p19
    p11 --> p12
    p12 --> p19
    p13 --> p19
    p18 --> p19
    p19 --> o10
    end

classDef output fill:#90aaff,stroke:#6c8eff,stroke-width:2px,color:#000000

style top stroke:#333,stroke-width:2px
style human stroke:#333,stroke-width:2px
style mouse stroke:#333,stroke-width:2px
style qc stroke:#333,stroke-width:2px
```


## RNA - Transcript BAM Input Flowchart (`--bam_input`)

**Note:** BAM **must** be transcriptomic alignment. 

```mermaid
flowchart TD
    p0((Sample))
    p1[RSEM_SAM_VALIDATOR]
    p2[CONVERT_SAM_FOR_RSEM]
    p3[RSEM_EXPRESSION]

    o1([Gene Counts]):::output
    o2([Isoform Counts]):::output

    p0 -->|Transcriptomic Alignments| p1
    subgraph top [  ]
    p1 -..->|Invalid BAMs| p2
    p1 -.Valid BAMS.-> p3
    p2 -..-> p3
    end
    p3 --> o1
    p3 --> o2

classDef output fill:#90aaff,stroke:#6c8eff,stroke-width:2px,color:#000000

style top stroke:#333,stroke-width:2px
```


## RNA with HLA Typing on human reads

By default, this workflow supports HLA typing processing. 
When `--hla_typing = false` is specified, this workflow disables HLA typing processing. 


## RNA with UMI

When `--umi` is specified, this workflow supports processing with Unique Molecular Identifiers (UMIs) to increase the accuracy of the quantification. UMIs are short sequences used to uniquely tag each molecule in a sample library and facilitate the accurate identification of read duplicates.  

UMIs must be added during library preparation and prior to sequencing. Given the variety of UMI prep methods, appropriate parameters must be provided to the pipeline as described below.  

To process UMIs call `--umi`, and any additional configurations as appropriate for the library prep kit used by your data. This workflow supports UMIs that have been embedded within a read’s sequence and UMIs that have been extracted and placed in the read names. Please consult the kit manual and/or contact your sequencing provider regarding the exact UMI specification.

Finally, the `--umitools_grouping_method` parameter affects how similar, but non-identical UMIs are treated. The `directional` option is set by default and is most accurate; however, it is also computationally demanding. Consider `percentile` or `unique` if processing many samples. See the (UMI-Tools documentation)[https://umi-tools.readthedocs.io/en/latest/] for more details.


### RNA - UMI Flow chart (`--umi`)
```mermaid
flowchart TD
    p0((Sample))
    u1[UMITOOLS_EXTRACT]
    p1[FASTP]
    p2[GET_READ_LENGTH]
    p3[FASTQC]
    p4[CHECK_STRANDEDNESS]
    j1((Library<br>Information))
    u2[STAR_ALIGN]
    u3[UMITOOLS_DEDUP]
    p6[RSEM_EXPRESSION]
    o1([Gene Counts]):::output
    o2([Isoform Counts]):::output
    o3([Genome BAM]):::output
    o4([Isoform BAM]):::output
    p8[READ_GROUPS]
    p9[PICARD_ADDORREPLACEREADGROUPS]
    p10[PICARD_REORDERSAM]
    p11[PICARD_SORTSAM]
    p12[PICARD_COLLECTRNASEQMETRICS]

    p19[MULTIQC]
    o10([MultiQC Report]):::output
    p0 -..-> u1
    p0 -..->|--skip_umi_extract| p1
    subgraph top [  ]
    u1 --> p1
    p1 --> p2
    p1 --> p4
    p2 --> j1
    p4 --> j1
    j1 --> u2
    u2 --> u3
    u3 --> o3
    u3 --> o4
    end
    o4 --> p6

    subgraph human [  ]

    p6 --> o1
    p6 --> o2

    o2 --> p8
    p8 --> p9
    p9 --> p10
    p10 --> p11
    end
    
    
    subgraph qc [   ]
    p1 --> p3
    p11 --> p12
    p3 --> p19
    p6 --> p19
    p12 --> p19
    p19 --> o10
    end

classDef output fill:#90aaff,stroke:#6c8eff,stroke-width:2px,color:#000000

style top stroke:#333,stroke-width:2px
style human stroke:#333,stroke-width:2px
style qc stroke:#333,stroke-width:2px
```

### RNA -- Pipeline Parameter Options: 

| UMI type     | Source                                                                                       | Pipeline parameters                                                                                                                        |
|--------------|----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| In read name | Illumina BCL convert >3.7.5                                                 | --umi --skip_umi_extract --umi_separator ":"                                                                                |
| In sequence  | Lexogen QuantSeq® 3’ mRNA-Seq V2 FWD + UMI Second Strand Synthesis Module   | --umi --umitools_bc_pattern "^(?P<umi_1>.{6})(?P<discard_1>.{4}).*"                                |
| In sequence  | Lexogen CORALL® Total RNA-Seq V1                                            | --umi --umitools_bc_pattern "^(?P<umi_1>.{12}).*"                       |
| In sequence  | Takara Bio SMARTer® Stranded Total RNA-Seq Kit v3                           | --umi --umitools_bc_pattern2 "^(?P<umi_1>.{8})(?P<discard_1>.{6}).*"                              |
| In sequence  | Watchmaker mRNA Library Prep Kit with Twist UMI Adapter System              | --umi --umitools_bc_pattern "^(?P<umi_1>.{5})(?P<discard_1>.{2}).*" --umitools_bc_pattern2 "^(?P<umi_2>.{5})(?P<discard_2>.{2}).*" |

NOTE: Regex provided via (NF-Core)[https://nf-co.re/rnaseq/3.18.0/docs/usage/#unique-molecular-identifiers-umi] under the assumption that users will test patterns to ensure correct UMI extraction. 


## Parameters for RNA-seq Pipeline

* `--pubdir`           
  	* Default: `/<PATH>`. 
	* Comment: The directory that the saved outputs will be stored.

* `--cacheDir`         
	* Default: `/projects/omics_share/meta/containers`. 
	* Comment: This is directory that contains cached Singularity containers. JAX users should not change this parameter.

* `-w`                 
	* Default: `/<PATH>`. 
	* Comment: The directory that all intermediary files and nextflow processes utilize. This directory can become quite large. This should be a location on /fastscratch or other directory with ample storage.

* `--sample_folder`    
	* Default: `/<PATH>`. 
	* Comment: The path to the folder that contains all the samples to be run by the pipeline. The files in this path can also be symbolic links.                                                                  

* `--extension`        
	* Default: `.fastq.gz`. 
	* Comment: The expected extension for the input read files.       

* `--pattern`          
	* Default: `"*_R{1,2}*"`. 
	* Comment: The expected R1 / R2 matching pattern. The default value will match reads with names like this `READ_NAME_R1_MoreText.fastq.gz` or `READ_NAME_R1.fastq.gz`                                          

* `--read_type`        
	* Default: `PE`. 
	* Comment: Options: `PE` and `SE`. Default: `PE`. Type of reads: paired end (PE) or single end (SE).                                                                                                           

* `--concat_lanes`     
	* Default: `false`. 
	* Comment: Options: `false` and `true`. Default: `false`. If this boolean is specified, FASTQ files will be concatenated by sample. Used in cases where samples are divided across individual sequencing lanes. 

* `--csv_input`        
	* Default: null. 
	* Comment: Provide a CSV manifest file with the header: "sampleID,lane,fastq_1,fastq_2". See below for an example file. Fastq_2 is optional and used only in PE data. Fastq files can either be absolute paths to local files, or URLs to remote files. If remote URLs are provided, * `--download_data` can be specified.

* `--download_data`    
	* Default: null. 
	* Comment: Requires * `--csv_input`. When specified, read data in the CSV manifest will be downloaded from provided URLs with Aria2.

* `--gen_org`          
	* Default: `mouse`. 
	* Comment: Options: `mouse` and `human`.                          

* `--genome_build`     
	* Default: `GRCm38`  
	* Comment: Mouse specific. Options: GRCm38 or GRCm39. If gen_org == human, build defaults to GRCh38.

* `--annotation_source`     
	* Default: `ensembl`  
	* Comment: Options currently supported for mouse: ensembl, MGI. Options currently supported for human: ensembl. 

* `--pdx`              
	* Default: `false`. 
	* Comment: Options: false, true. If specified, 'Xengsort' is run on reads to deconvolute human and mouse reads. Human only reads are used in analysis. 

* `--bam_input`  
    * Default: `false`  
    * Comment: Options: `false`, `true`. If specified, use BAM file input. `--csv_input` is required. See the below for details. BAM **must** be transcriptomic alignment. 

* `--hla_typing`  
    * Default: `true`  
    * Comment: Options: `false`, `true`. If specified 'false', the HLA typing processing step will be skipped.

* `--umi`  
    * Default: `false`  
    * Comment: Options: `false`, `true`. If specified, UMI-tools will be used to extract and deduplicate UMIs from reads prior to transcript/gene quantification.

* `--skip_umi_extract`  
    * Default: `false`  
    * Comment: Options: `false`, `true`. If specified, UMI extraction step will be skipped. Used in cases when UMIs have already been extracted from reads and placed in read headers (assumes `":"` delimiter).

* `--umitools_extract_method`  
    * Default: `'regex'`  
    * Comment: Options: `regex`, `string`. Method used by UMI-tools to extract UMIs from reads. `regex` allows for flexible UMI extraction using regular expressions. `string` requires a fixed position for UMI extraction. See UMI-tools documentation for details.

* `--umitools_bc_pattern`  
    * Default: `null`  
    * Comment: Pattern used for read 1 UMI extraction. See UMI-tools documentation, and the jds-workflows RNAseq Wiki page for details on how to set this parameter.

* `--umitools_bc_pattern2`  
    * Default: `null`  
    * Comment: Pattern used for read 2 UMI extraction. See UMI-tools documentation, and the jds-workflows RNAseq Wiki page for details on how to set this parameter.

* `--umitools_grouping_method`  
    * Default: `'unique'`  
    * Comment: Method used by UMI-tools to group UMIs. Options include `unique`, `adjacency`, `directional`, etc. See UMI-tools documentation for details.

* `--umi_separator`  
    * Default: `":"`  
    * Comment: Separator used for UMIs in read headers.

* `--skip_read_trimming`  
    * Default: `false`  
    * Comment: Options: `false`, `true`. If specified, skip FastP read quality trimming. The option is not generally recommended, and is suggested for use only with reads that have been quality trimmed prior to submission to the workflow.  

* `--classifier_table`                
	* Default: `'/projects/compsci/omics_share/human/GRCh38/supporting_files/rna_ebv_classifier/EBVlym_classifier_table_48.txt'`  
	* Comment: EBV expected gene signatures used in EBV classifier. Only used when '--pdx' is run.  

* `--ref_fa` 
	* Default: `'/projects/omics_share/human/GRCh38/genome/sequence/gatk/Homo_sapiens_assembly38.fasta'` 
	* Comment: Xengsort graft fasta file. Used by Xengsort Index when `--pdx` is run, and xengsort_idx_path is `null` or false.  

* `--xengsort_host_fasta` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/genome/sequence/imputed/rel_2112_v8/NOD_ShiLtJ.39.fa'`
	* Comment: Xengsort host fasta file. Used by Xengsort Index when `--pdx` is run, and xengsort_idx_path is `null` or false.  

* `--xengsort_idx_path` 
	* Default: `'/projects/compsci/omics_share/human/GRCh38/supporting_files/xengsort'`
	* Comment: Xengsort index for deconvolution of human and mouse reads. Used when `--pdx` is run. If `null`, Xengsort Index is run using ref_fa and host_fa.  

* `--xengsort_idx_name` 
	* Default: `'hg38_GRCm39-NOD_ShiLtJ'`
	* Comment: Xengsort index name associated with files located in `xengsort_idx_path` or name given to outputs produced by Xengsort Index.  

* `--strandedness_ref` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm38/transcriptome/indices/ensembl/v102/kallisto/kallisto_index'`                                    
	* Comment: Modified kallisto index file used _only_ in strandedness determination.

* `--strandedness_gtf` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm38/transcriptome/annotation/ensembl/v102/Mus_musculus.GRCm38.102.gtf'`                             
	* Comment: GTF file used with kallisto index file used _only_ in strandedness determination. 

* `--strandedness`  
	* Default: `null`  
	* Comment: Library strandedness override. Supported options are 'reverse_stranded' or 'forward_stranded' or 'non_stranded'. This override parameter is only used when the tool `check_strandedness` fails to classify the strandedness of a sample. If `check_strandedness` provides a strand determination, that setting is used.  

* `--quality_phred`  
	* Default: `15`  
	* Comment: The quality value that is required for a base to pass. Default: 15 which is a phred quality score of >=Q15.  

* `--unqualified_perc`           
	* Default: `40`  
	* Comment: Percent of bases that are allowed to be unqualified (0~100). Default: 40 which is 40%.  

* `--detect_adapter_for_pe`           
	* Default: `false`  
	* Comment: If true, adapter auto-detection is used for paired end data. By default, paired-end data adapter sequence auto-detection is disabled as the adapters can be trimmed by overlap analysis. However, --detect_adapter_for_pe will enable it. Fastp will run a little slower if you specify the sequence adapters or enable adapter auto-detection, but usually result in a slightly cleaner output, since the overlap analysis may fail due to sequencing errors or adapter dimers.  

* `--trim_poly_g`
    * Default: `false`
    * Comment: If enabled, polyG trimming is done. For Illumina NextSeq/NovaSeq data, polyG can happen in read tails since G means no signal in the Illumina two-color systems. fastp can detect the polyG in read tails and trim them. 

* `--trim_poly_x`
    * Default: `false`
    * Comment: If enabled, polyX trimming is done. If specified with polyG trimming, that is done first then polyX trimming is done. A minimum length can be set with --poly_x_min_len for fastp to detect polyX.

* `--poly_x_min_len`
    * Default: `10`
    * Comment: Minimum length of polyX to be trimmed. Default is 10.

* `--rsem_ref_files`   
	* Default: `/projects/omics_share/mouse/GRCm38/transcriptome/indices/ensembl/v102/`  
	* Comment: Pre-compiled index files. Refers to human indices when * `--gen_org human`.                                                              

* `--rsem_ref_prefix`  
	* Default: `'Mus_musculus.GRCm38.dna.primary_assembly'`  
	* Comment: Prefix for index files. Refers to human indices when * `--gen_org human`.                                                              

* `--seed_length`      
	* Default: `25`  
	* Comment: Bowtie2 seed length used by the read aligner. Providing the correct value is important for RSEM. If RSEM runs Bowtie, it uses this value for Bowtie's seed length parameter.                              

* `--rsem_aligner`     
	* Default: `'star'`  
	* Comment: Options: `star` or `bowtie2`. The aligner algorithm used by RSEM.                                                                  

* `--fragment_length_mean`  
    * Default: `280`  
    * Comment: Used when `--read_type == 'SE'`. The mean of the fragment length distribution, which is assumed to be Gaussian.

* `--fragment_length_sd`  
    * Default: `50`  
    * Comment: Used when `--read_type == 'SE'`. The standard deviation of the fragment length distribution, which is assumed to be Gaussian.

* `--merge_rna_counts`     
	* Default: `false`  
	* Comment: Options false, true. If specified, gene and transcript counts are merged across all samples. Typically used in multi-sample cases.                                                               

* `--picard_dict`      
	* Default: `'/projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.toplevel.dict'`                                    
	* Comment: The coverage metric calculation step requires this file. Refers to human assembly when * `--gen_org human`. JAX users should not change this parameter.                                               

* `--ref_flat`         
	* Default: `'/projects/omics_share/mouse/GRCm38/transcriptome/annotation/ensembl/v102/Mus_musculus.GRCm38.102.chr_patch_hapl_scaff.refFlat.txt'`        
	* Comment: The coverage metric calculation step requires this file. Refers to human assembly when * `--gen_org human`. JAX users should not change this parameter.                                               

* `--ribo_intervals`   
	* Default: `'/projects/omics_share/mouse/GRCm38/transcriptome/annotation/ensembl/v102/Mus_musculus.GRCm38.102.chr_patch_hapl_scaff.rRNA.interval_list'` 
	* Comment: The coverage metric calculation step requires this file. Refers to human assembly when * `--gen_org human`. JAX users should not change this parameter.                                               

* `--rsem_reference_path`  
    * Default: `null`  
    * Comment: RSEM reference directory. Used when `--bam_input` is specified. If not provided, `--ref_fa` and `--ref_gtf` will be used to generate one.

* `--rsem_reference_name`  
    * Default: `null`  
    * Comment: User-provided RSEM reference name. If not provided, `--ref_fa` and `--ref_gtf` will be used to generate one.

* `--ref_fa`  
    * Default: `null`  
    * Comment: Genomic reference FASTA file used to build an RSEM reference when `--bam_input` is specified and `--rsem_reference_path` / `--rsem_reference_name` are not provided.

* `--ref_gtf`  
    * Default: `null`  
    * Comment: Transcript GTF reference file used to build an RSEM reference when `--bam_input` is specified and `--rsem_reference_path` / `--rsem_reference_name` are not provided.

* `--bam_strandedness`  
    * Default: `null`  
    * Comment: Used when `--bam_input` is specified. Must be set to `'forward'`, `'reverse'`, or `'none'`.

* `--skip_index`
    * Default: `false`
    * Comment: This option can be used with large genomes/chromosomes (> 536.8Mb) to avoid a "Numerical result out of range" error. This error occurs when individual chromosomes or reference sequences exceed the numerical limit of BAM indexing.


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
| `*/stats/rsem_aln_*.stats`                 | Statistics output from RSEM\_ALIGNMENT\_EXPRESSION                                                                                                 |
| `*/stats/*_read_group.txt`                 | Read group information from sample processed.                                                                                                      |
| `hla_typing/*_result.tsv`              | Genotyping predictions produced by OptiType from human sample processed.                                                                           |
| `hla_typing/*_coverage_plot.pdf`       | Quality control graphic produced by OptiType from human sample processed.                                                                          |

Note that When `--umi` is specified, additonal logs for UMI statistics will be found in the multiQC output. 

## PDX Outputs

**NOTE:** If `--pdx` is run, sample output directories vary slightly from above. Three output directories per sample are generated: 

1. `<SAMPLE_ID>`: with all `stats` generated for the sample as above with the addition of the following file: 
 
| Naming Convention                          | Description                                                                                                                                        |
| -----------------------------------------  | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `*xengsort_log.txt`                        | Xengsort statistics file                                                                                                                           |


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


#### An example `--bam_input` csv file:

**Note:** BAM **must** be transcriptomic alignment. 

```
sampleID,bam
Sample_42,/path/to/sample_42_transcriptome.bam
Sample_101,Lane_1,/path/to/sample_101_transcriptome.bam
Sample_10191,Lane_1,/path/to/sample_10191_transcriptome.bam
```
