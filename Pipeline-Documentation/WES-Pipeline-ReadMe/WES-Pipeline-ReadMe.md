# Whole Exome Sequencing (WES) Documentation

## Whole Exome Sequencing Pipeline (--workflow wes)  

    •	Step 1: Jax Trimmer  
    •	Step 2: Get Read Group Information  
    •	Step 3: BWA-MEM Alignment  
    •	Step 4: Variant Preprocessing (Picard sortsam/mark duplicates)  

If Mouse:  

    •	Step 6: Variant Calling (GATK Haplotype Caller)  
    •	Step 7: Variant Filtration (GATK)  
    •	Step 8: Post Variant Calling Processing (spnEff, GATK VariantAnnotator, snpSift Extract Fields)  

If Human:  

    •	Step 5: Variant Pre-Processing – Part 2 (GATK Base Recalibrator Apply BQSR)  
    •	Step 6: Variant Calling (GATK Haplotype Caller)  
    •	Step 7: Variant Filtration (GATK Select Variants and Variant Filtration)  SNP and Indel  
    •	Step 8: Post Variant Calling Processing - Part 1 (Cosmic, SnpEff, SnpSift) SNP and Indel  
    •	Step 9: Post Variant Calling Processing - Part 2 (GATK Merge VCF)  

Both Mouse and Human:  

    •	Step 10: Picard Collect HS Metrics  
    •	Step 11: Aggregate Stats  
    •	Step 12: MultiQC report generation 

## Parameters for WES Pipeline  

* `--pubdir`           
	* Default: `/<PATH> `                                                                                                                    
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
	* Comment: Options: `false` and `true`. Default: `false`. If this boolean is specific, FASTQ files will be concatenated by sample. Used in cases where samples are divided across individual sequencing lanes.                   

* `--csv_input`        
	* Default: null                                                                                                                          
	* Comment: Provide a CSV manifest file with the header: "sampleID,lane,fastq_1,fastq_2". See below for an example file. Fastq_2 is optional and used only in PE data. Fastq files can either be absolute paths to local files, or URLs to remote files. If remote URLs are provided, * `--download_data` can be specified.

* `--download_data`    
	* Default: null                                                                                                                          
	* Comment: Requires * `--csv_input`. When specified, read data in the CSV manifest will be downloaded from provided URLs with Aria2.

* `--gen_org`          
	* Default: `mouse`                                                                                                                       
	* Comment: Options: `mouse` and `human`.                                                                                                                                                                                         

* `--genome_build`     
	* Default: `GRCm38`                                                                                                                      
	* Comment: Mouse specific. Options: GRCm38 or GRCm39. If gen_org == human, build defaults to GRCm38.

* `--ref_fa`           
	* Default: `'/projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.toplevel.fa'`                       
	* Comment: The reference fasta to be used throughout the process for alignment as well as any downstream analysis, points to human reference when * `--gen_org human`. JAX users should not change this parameter.                 

* `--ref_fa_indices`   
	* Default: `'/projects/omics_share/mouse/GRCm38/genome/indices/ensembl/v102/bwa/Mus_musculus.GRCm38.dna.toplevel.fa'`                    
	* Comment: Pre-compiled BWA index files, points to human reference when * `--gen_org human`. JAX users should not change this parameter.                                                                                           

* `--min_pct_hq_reads` 
	* Default: `0.0`                                                                                                                         
	* Comment: The minimum percent of high-quality reads passing when trimming the fastq files.                                                                                                                                      

* `--hq_pct`           
	* Default: `70`                                                                                                                          
	* Comment: Percent of bases in a read that must be of high quality for the read to pass filter 

* `--target_gatk`      
	* Default: `'/projects/omics_share/mouse/GRCm38/supporting_files/mm10Exome_v4_12-19.1.mm10.baits_and_targets.bare.bed'`                  
	* Comment: A bed file with WES target intervals as defined in the capture array used in the data, points to human bed file when * `--gen_org human`. NOTE: This file MUST reflect the capture array used to generate your data.    

* `--target_picard`    
	* Default: `'/projects/omics_share/mouse/GRCm38/supporting_files/mm10Exome_v4_12-19.1.mm10.baits_and_targets.bare.picard.interval_list'` 
	* Comment: A GATK interval file covering WES target intervals. Used in calculating coverage metrics. NOTE: This file MUST reflect the capture array used to generate your data.                                                  

* `--bait_picard`      
	* Default: `'/projects/omics_share/mouse/GRCm38/supporting_files/mm10Exome_v4_12-19.1.mm10.baits_and_targets.bare.picard.interval_list'` 
	* Comment: A GATK interval file covering WES target intervals. Used in calculating coverage metrics. This file can be the same as the interval file,  NOTE: This file MUST reflect the capture array used to generate your data. 

* `--mismatch_penalty` 
	* Default: `-B 8`                                                                                                                        
	* Comment: The BWA penalty for a mismatch.                                                                                                                                                                                       

* `--call_val`         
	* Default: `50`                                                                                                                          
	* Comment: The minimum phred-scaled confidence threshold at which variants should be called.                                                                                                                                     

* `--ploidy_val`       
	* Default: `"-ploidy 2"`                                                                                                                 
	* Comment: Sample ploidy                                                                                                                                                                                                         

* `--dbSNP`            
	* Default: `'/projects/omics_share/mouse/GRCm38/genome/annotation/snps_indels/GCA_000001635.6_current_ids.vcf.gz'`                       
	* Comment: The dbSNP database contains known single nucleotide polymorphisms, and is used in the annotation of known variants. Points to human dbSNP when * `--gen_org human`. JAX users should not change this parameter.         

* `--gen_ver`          
	* Default: `"GRCm38.99"`                                                                                                                 
	* Comment: snpEff genome version. Sets to 'hg38' when * `--gen_org human`                                                                                                                                                          

* `--snpEff_config`    
	* Default: `"/projects/omics_share/mouse/GRCm38/genome/indices/snpEff_5_1/snpEff.config"`                                                
	* Comment: The configuration file used while running snpEff, points to human snpEff file when * `--gen_org human`. JAX users should not change this parameter.                                                                     

* `--gold_std_indels`  
	* Default: `'/projects/omics_share/human/GRCh38/genome/annotation/snps_indels/Mills_and_1000G_gold_standard.indels.hg38.vcf.gz’`         
	* Comment: Human Only - Used in GATK BaseRecalibrator. JAX users should not change this parameter.                                                                                                                               

* `--phase1_1000G`     
	* Default: `'/projects/omics_share/human/GRCh38/genome/annotation/snps_indels/1000G_phase1.snps.high_confidence.hg38.vcf.gz'`            
	* Comment: Human Only - Used in GATK BaseRecalibrator. JAX users should not change this parameter.                                                                                                                               

* `--dbNSFP`           
	* Default: `'/projects/omics_share/mouse/GRCm38/genome/annotation/snps_indels/GCA_000001635.6_current_ids.vcf.gz'`                            
	* Comment: Used in variant annotation.                                                                                                                                                                              

* `--dbSNP_index`
	* Default: '/projects/omics_share/mouse/GRCm38/genome/annotation/snps_indels/GCA_000001635.6_current_ids.vcf.gz.tbi'
	* Comment: Index file for dbSNP

* `--cosmic`           
	* Default: `'/projects/omics_share/human/GRCh38/genome/annotation/function/COSMICv95_Coding_Noncoding.gatk_formatted.vcf'`               
	* Comment: Human Only - Used in variant annotation.     

* `--cosmic_index` 

	* Default: `'/projects/omics_share/human/GRCh38/genome/annotation/function/COSMICv95_Coding_Noncoding.gatk_formatted.vcf.gz.tbi'`
	* Comment: Human Only - Index file for cosmic annotation file.    


# Pipeline Default Outputs  

**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run. 

| Naming Convention                              | Description                                                                                                               |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------|
| `wes_report.html`                              | Nextflow autogenerated report                                                                                             |
| `trace.txt`                                    | Nextflow trace of processes                                                                                               |
| `*/bam/*.bam`                                  | Final BAM alignment file                                                                                                  |
| `*/bam/*.bai`                                  | Final BAM index file                                                                                                      | 
| `*/*_variants_raw.vcf`                         | VCF from GATK_HAPLOTYPECALLER                                                                                             |
| `*/*_variants_raw.gvcf`                        | GVCF output from GATK_HAPLOTYPECALLER. When run_gvcf = true.                                                              |
| `*/*_INDEL_filtered_dbsnpID.vcf`               | Filtered unannotated INDELs only                                                                                          | 
| `*/*_SNP_filtered_dbsnpID.vcf`                 | Filtered unannotated SNPs only                                                                                            | 
| `*/*SNP_INDEL_filtered_unannotated_final.vcf`  | Final VCF file, with filtered unannotated INDEL and SNP calls                                                             |
| `*/*SNP_INDEL_filtered_annotated_final.vcf`    | Final VCF file, with filtered SNPeff annotated INDEL and SNP calls. See SNPEff notes below                                |
| `*/*_snpsift_finalTable.txt`                   | Extracted fields from final VCF, in tabular format. From SNPSIFT_EXTRACTFIELDS                                            |
| `*/stats/*.fastq.gz_stat`                      | Statistics output from quality trimming using JAX_TRIMMER process                                                       |
| `*/stats/*_dup_metrics.txt`                    | Duplicate metrics from PICARD_MARKDUPLICATES                                                                              |
| `*/stats/*_recal_data.table`                   | (human only) recalibrated table for BQSR from GATK_BASERECALIBRATOR                                                       |
| `*/stats/*_CoverageMetrics.txt`                | Coverage metrics from PICARD_COLLECTHSMETRICS                                                                             |
| `*/stats/*_summary_stats.txt`                  | Concatenated stats from AGGREGATE_STATS. Includes stats from: JAX_TRIMMER, PICARD_COLLECTHSMETRICS, PICARD_MARKDUPLICATES |

**NOTE:** In the final VCF file `*/*_GATKcombined.vcf`, the number of variants, will not match un-annotated variant counts (e.g., `*/*_variants_raw.vcf`). This difference in variant count is a function of SNPeff annotation. 

From the [SNPeff documentation](https://pcingola.github.io/SnpEff/se_faq/#number-of-variants-in-vcf-and-html-summary-do-not-match): 

>   ## Counting variants / annotations
>
>   It is important to remember that the VCF format specification allows having multiple variants in a single line. Also, a single variant can have more than one annotation, due to:
>
>       * Multiple transcripts (isoforms) of a gene (e.g. the human genome has on average 8.8 transcripts per gene)
>       * Multiple (overlapping) genes in the genomic location of the variant.
>       * A variant spanning multiple genes (e.g. a translocation, large deletion, etc.)
>
>   When you count the number of variants, you must keep all these in mind to count them properly. Obviously, SnpEff does take all this into account when counting the variants for the summary HTML.

>    ## Typical counting mistake
>
>    Many people who claim that there is a mismatch between the number of variants in the summary (HTML) file and the number of variants in the VCF file, are just making mistakes when counting the variants because they forget one or more of these previous items.
>
>    A typical scenario is, for example, that people are "counting missense variants" using something like this:
>
>    `grep missense file.vcf | wc -l`
>
>    This is counting "lines in a VCF file that have at least one missense variants", as opposed to counting "missense annotations" and, as mentioned previously, the number of lines in a VCF file is not the same as the number of annotations or the number of variants.


# Pipeline Optional Outputs

These output will only be saved when `--keep_intermediate true` is specified. 

| Naming Convention            | Description (`--keep_intermediate true`)      |
| ---------------------------- | --------------------------------------------- |
| `*/*_read_group.txt`         | Read groups for fastq files from READ\_GROUPS |
| `*/*.sam`                    | Sam alignment file from BWA\_MEM              |
| `*/bam/*_sortsam.bam`        | Sorted bam from PICARD\_SORTSAM               |
| `*/bam/*_realigned_BQSR.bam` | (human only) output from GATK\_APPLYBQSR      |
| `*/*_selectedvariants_INDEL.vcf`               | (human only) selected variants from GATK_SELECTVARIANTS                                                                          |
| `*/*_selectedvariants_SNP.vcf`                 | (human only) selected variants from GATK_SELECTVARIANTS                                                                          |
| `*/*_snpeff_INDEL.vcf`                         | (human only) from SNPEFF_HUMAN                                                                                                   |
| `*/*_snpeff_SNP.vcf`                           | (human only) from SNPEFF_HUMAN                                                                                                   |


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
