# Paired Tumor Analysis (PTA) Documentation

## Paired Tumor Analysis Pipeline (--workflow pta, --gen_org human)

For all input samples: 

    •   Fastp read quality and adapter trimming   
    •   Get Read Group Information   
    •   BWA-MEM Alignment   
    •   Picard SortSam and Mark Duplicates    
    •   Collect Alignment Summary Metrics   

If paired sample:   

    •   Germline variant calling  
    •   Germline variant filtering   
    •   Germline variant annotation   

For all samples (C57L_J used if unpaired):   

    •	GATK Mutect2 variant calling  
    •	Filter Mutect2 calls  
    •	Lancet variant calling  
    •	Svaba SV calling   
    •	Manta SV calling   
    •	Strelka2 SNV and SV calling   
    •	Lumpy SV calling   
    •	Delly SV calling   
    •	Delly CNV calling   
    •	VCF Merge prep steps. A number of scripts are applied to ensure samples within VCF files are properly oriented prior to merging, and calls are properly formatted   
    •	Intergenic variant rescue and confirmation via Lancet. A number of scripts are applied to determine if intergenic variants are supported by the caller Lancet   
    •	SNV VCF files are merged across all SNV callers  
    •	VEP annotation of merged SNVs  
    •	Bicseq2 CNV calls are annotated   
    •	SV calls are merged across callers  
    •	SV calls are annotated   
    •	SV calls are annotated with CNV regions  
    •	A final filter is applied to CNV annotated SV calls  
    •	MultiQC report generation 

[[Mouse PTA-2023-11-02-191711.png]]

(right click and open image in new tab to see larger version)

![](Mouse_PTA-2023-11-02-191711.png)
*right click and open image in new tab to see larger version*

## Parameters for PTA Pipeline  

* `--pubdir` 
	* Default: `/<PATH>` 
	* Comment: The directory that the saved outputs will be stored.

* `--organize_by` 
	* Default: `sample` 
	* Comment: How to organize the output folder structure. Options: sample or analysis.

* `--cacheDir` 
	* Default: `/projects/omics_share/meta/containers` 
	* Comment: This is directory that contains cached Singularity containers. JAX users should not change this parameter.

* `-w `
	* Default: `/<PATH>` 
	* Comment: The directory that all intermediary files and nextflow processes utilize. This directory can become quite large. This should be a location on /fastscratch or other directory with ample storage.

* `--csv_input` 
	* Default: `/<FILE_PATH>` 
	* Comment: CSV delimited sample sheet that controls how samples are processed. The required input header is: patient,sex,status,sampleID,lane,fastq_1,fastq_2. See note below on this page for additional information on file format. 

* `--quality_phred` 
	* Default: `15`  
	* Comment:  The quality value that is required for a base to pass. Default: 15 which is a phred quality score of >=Q15.                                                                                                                      

* `--unqualified_perc`           
	* Default: `40`                                                                                                                                         
	* Comment: Percent of bases that are allowed to be unqualified (0~100). Default: 40 which is 40%. 

* `--ref_fa` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/genome/sequence/ensembl/GRCm39.p0/Mus_musculus.GRCm39.dna.primary_assembly.fa'` 
	* Comment: The reference fasta to be used throughout the process for alignment as well as any downstream analysis, points to human reference when --gen_org human. JAX users should not change this parameter.

* `--ref_fa_indices` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/genome/indices/ensembl/v105/bwa/Mus_musculus.GRCm39.dna.primary_assembly.fa'` 
	* Comment: Pre-compiled BWA index files. JAX users should not change this parameter.

* `--ref_fa_dict` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/genome/sequence/ensembl/GRCm39.p0/Mus_musculus.GRCm39.dna.primary_assembly.dict'` 
	* Comment: FASTA dictonary file. JAX users should not change this parameter. 

* `--combined_reference_set`
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/supporting_files/PTA_inputs/combined_ref_set/Mus_musculus.GRCm39.dna.primary_assembly.fa'` 
	* Comment: Several tools (GRIDSS, SVABA) requires reference and bwa index files in same directory. Links used within this directory to avoid duplication of fasta and bwa indicies. See note in directory. 

* `--mismatch_penalty` 
	* Default: `-B 8` 
	* Comment: The BWA penalty for a mismatch.

* `--dbSNP` 
	* Default: `'/projects/omics_share/mouse/GRCm39/genome/annotation/snps_indels/GCA_000001635.9_current_ids.vcf.g'` 
	* Comment: Used in variant annotation and by SVABA. JAX users should not change this parameter.

* `--dbSNP_index` 
	* Default: `'/projects/omics_share/mouse/GRCm39/genome/annotation/snps_indels/GCA_000001635.9_current_ids.vcf.gz.tbi'` 
	* Comment: Index associated with the dbsnp file. 

* `--chrom_contigs` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/genome/sequence/ensembl/GRCm39.p0/Mus_musculus.GRCm39.dna.primary_assembly.primaryChr.contig_list'` 
	* Comment: Contig list used for scatter / gather in calling and annotation. 

* `--chrom_intervals` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/genome/annotation/intervals/GRCm39_calling_intervals/'` 
	* Comment: Chromosome intervals used for scatter gather in calling. 

* `--call_val` 
	* Default: `50` 
	* Comment: The minimum phred-scaled confidence threshold at which variants should be called.

* `--ploidy_val `
	* Default: `'-ploidy 2'` 
	* Comment: Sample ploidy used by Haplotypecaller in germline small variant calling. 

* `--excludeIntervalList` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/genome/annotation/intervals/mm39.excluderanges.interval_list'` 
	* Comment: Germline caller exclusion list. 

* `--intervalListBed` 
	* Default: `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/filtering/SureSelect_V6plusCOSMIC.target.GRCh38_full_analysis_set_plus_decoy_hla.interval_list.bed'` 
	* Comment: This file is used to extract small variants in non-exonic regions. Such calls are then attempted to be recovered via Lancet calls.

* `--lancet_beds_directory` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/genome/annotation/intervals/lancet_chr_beds/'` 
	* Comment: Lancet interval bed files used in calling by that tool. 


--delly_exclusion | '/projects/compsci/omics_share/mouse/GRCm39/genome/annotation/intervals/GRCm39_gap_delly_exclusion.txt' | Delly CNV calling exclusion list. 
--delly_mappability | '/projects/compsci/omics_share/mouse/GRCm39/genome/annotation/intervals/mappability/GRCm39.p0.map.gz' | Delly CNV calling mappability file. 
--cnv_window | 10000 | Delly CNV calling read depth window size. Default value is tool default. This parameter is included for testing purposes only.
--cnv_min_size | 10000 | Delly CNV classification minimum CNV size. Default value is tool default. This parameter is included for testing purposes only.
--cnv_germline_prob | 0.00100000005 | Delly CNV classification germline probability. Default value is tool default. This parameter is included for testing purposes only. 


* `--callRegions` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/genome/annotation/intervals/GRCm39.callregions.bed.gz'` 
	* Comment: Manta calling regions. Provided by the tool developer resource pack.

* `--strelka_config` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/supporting_files/PTA_inputs/configs/configureStrelkaSomaticWorkflow.py.ini'` 
	* Comment: Strelka input configuration. Provided by the tool developer resource pack.

* `--vep_cache_directory` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/genome/annotation/vep_data'` 
	* Comment: VEP annotation cache. Cache provided is for Ensembl v109.  

* `--vep_fasta` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/genome/sequence/ensembl/GRCm39.p0/Mus_musculus.GRCm39.dna.primary_assembly.fa'` 
	* Comment: VEP requires an ensembl based fasta. GRCh38.p13 is used for v97-v109.  

* `--cytoband` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/supporting_files/PTA_inputs/annotations/GRCm38.liftedTo.GRCm39.cytoBand.UCSC.chr.sorted.bed'` 
	* Comment: Cytoband file used in CNV annotations. Derived from UCSC table, lifted from GRCm38 to GRCm39.  

* `--known_del` 
	* Default: `'/projects/omics_share/mouse/GRCm39/genome/annotation/struct_vars/ferraj_2023_inv_ins_del/variants_freeze5_sv_sym_DEL_mm39_sorted.bed'` 
	* Comment: Used in SV annotation, and filtering. Deletion calls from: https://pubmed.ncbi.nlm.nih.gov/37228752/    

* `--known_ins` 
	* Default: `'/projects/omics_share/mouse/GRCm39/genome/annotation/struct_vars/ferraj_2023_inv_ins_del/variants_freeze5_sv_sym_INS_mm39_sorted.bed'` 
	* Comment: Used in SV annotation, and filtering. Insertion calls from: https://pubmed.ncbi.nlm.nih.gov/37228752/  

* `--known_inv` 
	* Default: `'/projects/omics_share/mouse/GRCm39/genome/annotation/struct_vars/ferraj_2023_inv_ins_del/variants_freeze5_sv_sym_INV_mm39_sorted.bed'` 
	* Comment: Used in SV annotation, and filtering. Inversion calls from: https://pubmed.ncbi.nlm.nih.gov/37228752/    

* `--ensemblUniqueBed` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/supporting_files/PTA_inputs/annotations/ensembl_genes_unique_sorted.final.v110.chr.sorted.bed'` 
	* Comment: File used in CNV and SV annotation.   

* `--gap` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/genome/annotation/intervals/GRCm39_gap.bed'` 
	* Comment: File used in SV annotation. From UCSC table browser.  

* `--exclude_list` 
	* Default: `'/projects/compsci/omics_share/mouse/GRCm39/genome/annotation/intervals/mm39.excluderanges_cleaned.bed'` 
	* Comment: File used in SV annotation. From: https://dozmorovlab.github.io/excluderanges/.  

* `--proxy_normal_bam` 
	* Default: `'/projects/omics_share/mouse/GRCm39/supporting_files/PTA_inputs/C57L_J/C57L_J_dedup.bam'` 
	* Comment: Proxy BAM file. Used in un-paired sample analysis. C57L_J at 30x is used by default. 

* `--proxy_normal_bai` 
	* Default: `'/projects/omics_share/mouse/GRCm39/supporting_files/PTA_inputs/C57L_J/C57L_J_dedup.bam.bai'` 
	* Comment: Proxy BAM index file. Used in un-paired sample analysis. C57L_J at 30x is used by default.   

* `--proxy_normal_sampleName` 
	* Default: `'C57L_J'` 
	* Comment: Proxy sample name within the proxy BAM file. C57L_J used by default.   

* `--read_type` 
	* Default: `PE` 
	* Comment: Only 'PE' is accepted for this workflow. 




## CSV Input Sample Sheet

The required input header is: `patient,sex,status,sampleID,lane,fastq_1,fastq_2`. Samples can be provided either paired or un-paired. 

* The `patient` column defines how samples are paired. All combinations of normal and tumor samples that share the same `patient` ID will be paired.  
* The `sex` column is unused in the workflow at this time.  
* The `status` column defines if each sample is either `'normal': 0` or `'tumor': 1`.  
* The `sampleID` column is a unique identifies for each individual sample, which is associated with other samples based on status and patient ID.  
* The `lane` column contains lane information for individual samples. If a single sample ID is provided with multiple lanes, the sequences from each lane will be concatenated prior to analysis. 
* The `fastq_1` and `fastq_2` columns must contain absolute paths to read 1 and read 2 from an Illumina paired-end sequencing run.   


### Basic examples: 

#### An example paired analysis:

```
patient,sex,status,sampleID,lane,fastq_1,fastq_2
SAMPLE_42,XX,0,NORMAL_1,L1,/path/to/normal1_R1.fastq.gz,/path/to/normal1_R2.fastq.gz
SAMPLE_42,XX,1,TUMOR_1,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
```

In the example case above the following output directories will be generated:  

```
SAMPLE_42--NORMAL_1: Contains all NORMAL_1 sample specific files
SAMPLE_42--TUMOR_1: Contains all TUMOR_1 specific files
SAMPLE_42--TUMOR_1--NORMAL_1: Contains all TUMOR_1 by NORMAL_1 specific files
```

Additional information on outputs is provided below. 


#### An example paired analysis with multiple lanes:

```
patient,sex,status,sampleID,lane,fastq_1,fastq_2
SAMPLE_42,XX,0,NORMAL_1,L1,/path/to/normal1_R1.fastq.gz,/path/to/normal1_LANE1_R2.fastq.gz
SAMPLE_42,XX,0,NORMAL_1,L2,/path/to/normal1_R1.fastq.gz,/path/to/normal1_LANE2_R2.fastq.gz
SAMPLE_42,XX,0,NORMAL_1,L3,/path/to/normal1_R1.fastq.gz,/path/to/normal1_LANE3_R2.fastq.gz
SAMPLE_42,XX,1,TUMOR_1,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
```

In the example case above the three lanes provided for the normal sample will be concatenated and the concatenated reads will be passed forward for analysis. Samples with a single lane will be passed forward for analysis. A mix of samples with multiple lanes, and single lanes can be provided. 

The following output directories will be generated:  

```
SAMPLE_42--NORMAL_1: Contains all NORMAL_1 sample specific files
SAMPLE_42--TUMOR_1: Contains all TUMOR_1 specific files
SAMPLE_42--TUMOR_1--NORMAL_1: Contains all TUMOR_1 by NORMAL_1 specific files
```

Additional information on outputs is provided below. 

#### An example unpaired analysis: 

```
patient,sex,status,sampleID,lane,fastq_1,fastq_2
SAMPLE_42,XX,1,TUMOR_1,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
```

*Note:* In cases when tumor is provided without matched normal, a proxy normal sample is used in somatic small variant, somatic structural variant calling, and CNV calling. Germline calling on the proxy normal sample is not done. A mix of samples with and without pairs can also be provided. By default a C57L_J sample at 30x coverage is used. It is assumed in the following document that C57L_J was used. 

The output directory structure of tumor only samples will be as follows:  

```
SAMPLE_42--TUMOR_1: Contains all TUMOR_1 specific files
SAMPLE_42--TUMOR_1--C57L_J: Contains all TUMOR_1 by proxy C57L_J specific files
```

Additional information on outputs is provided below. 


#### An example of mixed paired and unpaired analysis: 

```
patient,sex,status,sampleID,lane,fastq_1,fastq_2
SAMPLE_42,XX,1,TUMOR_1,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
PATIENT_101,XX,0,NORMAL_1,L1,/path/to/normal1_R1.fastq.gz,/path/to/normal1_R2.fastq.gz
PATIENT_101,XX,1,TUMOR_1,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
```

The output directory structure of samples will be as follows:  

```
SAMPLE_42--TUMOR_1: Contains all TUMOR_1 specific files
SAMPLE_42--TUMOR_1--C57L_J: Contains all TUMOR_1 by C57L_J specific files
PATIENT_101--TUMOR_1: Contains all TUMOR_1 specific files
PATIENT_101--TUMOR_1--NORMAL_1: Contains all TUMOR_1 by NORMAL_1 specific files
```

Additional information on outputs is provided below.  

*Note:* In cases when tumor is provided without matched normal, a proxy normal sample is used in somatic small variant, somatic structural variant calling, and CNV calling. Germline calling on the proxy normal sample is not done. A mix of samples with and without pairs can also be provided. By default a C57L_J sample at 30x coverage is used. It is assumed in the following document that C57L_J was used. 

The output directory structure of tumor only samples will be as follows:  

```
SAMPLE_42--TUMOR_1: Contains all TUMOR_1 specific files
SAMPLE_42--TUMOR_1--C57L_J: Contains all TUMOR_1 by C57L_J specific files
```

Additional information on outputs is provided below.  

### Many samples for one patient:

The workflow supports the mapping on one to many, many to one, and many to many normal and tumor samples.  

An example one to many analysis:  

```
patient,sex,status,sampleID,lane,fastq_1,fastq_2
SAMPLE_42,XX,0,NORMAL_1,L1,/path/to/normal1_R1.fastq.gz,/path/to/normal1_R2.fastq.gz
SAMPLE_42,XX,1,TUMOR_1,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
SAMPLE_42,XX,1,TUMOR_2,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
SAMPLE_42,XX,1,TUMOR_3,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
```

In cases of one to many, many to one, and many to many all combinations of samples will be processes against one another.  

In the example case above the following output directories will be generated:  

```
SAMPLE_42--NORMAL_1: Contains all NORMAL_1 sample specific files
SAMPLE_42--TUMOR_1: Contains all TUMOR_1 specific files
SAMPLE_42--TUMOR_2: Contains all TUMOR_2 specific files
SAMPLE_42--TUMOR_3: Contains all TUMOR_3 specific files
SAMPLE_42--TUMOR_1--NORMAL_1: Contains all TUMOR_1 by NORMAL_1 specific files
SAMPLE_42--TUMOR_2--NORMAL_1: Contains all TUMOR_2 by NORMAL_1 specific files
SAMPLE_42--TUMOR_3--NORMAL_1: Contains all TUMOR_3 by NORMAL_1 specific files
```


# Pipeline Default Outputs 

**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run.  

**NOTE:** All files contained in 'stats' directories are captured by `MultiQC` reports.  

The pipelines will output several directories relative to files that apply to individual sample or combinations of samples.

Following the example naming in the csv section above for "an example paired analysis": 

## Normal specific results: 

### `SAMPLE_42--NORMAL_1: Contains all NORMAL_1 sample specific files`

| Naming Convention                              | Description                                                                                                                      |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `*_haplotypecaller.gatk.filtered.vcf.gz` | Final filtered SNP and InDEL calls from haplotypecaller. |
| `*_germline_snv_indel_annotated_filtered_final.vcf` | Final filtered SNP and InDEL calls from haplotypecaller with VEP annotations. |
| `bam/*_dedup.bam` | Final duplicate marked bam file used in calling. |
| `bam/*_dedup.bai` | Bam index file. |
| `stats/*_stat` | BWA alignment metrics. |
| `stats/*_AlignmentMetrics.txt` | GATK Alignment metrics. |
| `stats/*_CollectWgsMetrics.txt` | GATK collect WGS metrics output. |
| `stats/*_dup_metrics.txt` | Picard mark duplicates output. |
| `stats/*_R1.fastq.gz_filtered_trimmed_fastqc.html` | FastQC report. |
| `stats/*_R2.fastq.gz_filtered_trimmed_fastqc.html` | FastQC report. |
| `stats/*R1.fastq.gz_filtered_trimmed_fastqc.zip` | FastqQC report. |
| `stats/*R2.fastq.gz_filtered_trimmed_fastqc.zip` | FastqQC report. |


**NOTE:** When tumor-only samples are run, there will be no `<PATIENT>--C57L_J` directory output. As all files associated with C57L_J specifically are not relevant. 


## Tumor specific results: 

### `SAMPLE_42--TUMOR_1: Contains all TUMOR_1 specific files`


| Naming Convention                              | Description                                                                                                                      |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `bam/*_dedup.bam` | Final duplicate marked, BQSR realigned bam file used in calling. ||
| `bam/*_dedup.bai` | Bam index file. |
| `stats/*_stat` | BWA alignment metrics. |
| `stats/*_AlignmentMetrics.txt` | GATK Alignment metrics. |
| `stats/*_CollectWgsMetrics.txt` | GATK collect WGS metrics output. |
| `stats/*_dup_metrics.txt` | Picard mark duplicates output. |
| `stats/*_R1.fastq.gz_filtered_trimmed_fastqc.html` | FastQC report. |
| `stats/*_R2.fastq.gz_filtered_trimmed_fastqc.html` | FastQC report. |
| `stats/*R1.fastq.gz_filtered_trimmed_fastqc.zip` | FastqQC report. |
| `stats/*R2.fastq.gz_filtered_trimmed_fastqc.zip` | FastqQC report. |



## Paired sample results: 

### `SAMPLE_42--TUMOR_1--NORMAL_1: Contains all TUMOR_1 by NORMAL_1 specific files`

| Naming Convention                              | Description                                                                                                                      |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `*_cnv_annotated_final.bed` | Final CNV calls restricted to high confidence and with provided with annotations. |
| `*_cnv_annotated_supplemental.bed` | All CNV calls with annotations. |
| `*_somatic_snv_indel_annotated_filtered_final.vcf` | Final filtered somatic SNVs and InDELs based on Mutect2, Strelka, Svaba, and supported by Lancet. |  
| `*_somatic_snv_indel_annotated_filtered_supplemental.vcf` | Supplementary information from filtered somatic SNVs and InDELs based on Mutect2, Strelka, Svaba, and supported by Lancet. |  
| `*_somatic_snv_indel_annotated_filtered_final.txt` | Text extraction from the VCF filtered somatic SNVs and InDELs based on Mutect2, Strelka, Svaba, and supported by Lancet. |  
| `*_manta_lumpy_delly_svaba_sv_annotated_genes_cnv.bedpe` | Somatic structural variant calls pre-filtering. |
| `*_manta_lumpy_delly_svaba_sv_annotated_genes_cnv_supplemental.bedpe` | Supplementary somatic structural variant information for pre-filtered calls. |
| `*_sv_annotated_somatic_final.bedpe` | Somatic structural variant calls with polished annotations. |
| `*_sv_annotated_somatic_high_confidence_final.bedpe` | Somatic structural variant calls restricted to high confidence calls with polished annotations. |
| `*_sv_annotated_somatic_supplemental.bedpe` | Somatic structural variant calls with all annotations. |
| `*_sv_annotated_somatic_high_confidence_supplemental.bedpe` | Somatic structural variant calls restricted to high confidence calls with all annotations. |
| `callers/*_delly_somatic_cnv_classified.bcf` | Raw Delly CNV classification in BCF format. |
| `callers/*_delly_somatic_cnv_segmentation.bed` | Delly CNV segmentation regions in BED format, converted from BCF. |
| `cnv_plots/*.png` | Delly CNV plots by chromosome and genome wide. | 
| `callers/*_delly_filtered_somaticSV.vcf.gz` | 
| `callers/*_lancet_merged.vcf.gz` | Lancet raw SNP/InDEL calls. |
| `callers/*_manta_candidateSmallIndels.vcf.gz` | Manta raw small indel calls. |
| `callers/*_manta_candidateSV.vcf.gz` | Manta raw candidate SV calls. |
| `callers/*_manta_diploidSV.vcf.gz` | Manta raw diploid SV calls. |
| `callers/*_manta_somaticSV.vcf.gz` | Manta raw somatic SV calls, these are the calls that are merged with other SV callers. |
| `callers/*_mutect2_somatic.filtered.vcf.gz` | Mutect2 calls filtered by GATK 'filtermutectcalls'. |
| `callers/*-smoove.genotyped.vcf.gz` | Smoove (Lumpy) raw SV calls. |
| `callers/*_strelka_somatic.indels.vcf.gz` | Strelka raw InDEL calls. |
| `callers/*_strelka_somatic.snvs.vcf.gz` | Strelka raw snv calls. |


## Additional result output: 


| Naming Convention              | Description                                                                         |
| ------------------------------ | ------------------------------------------------------------------------------------|
| `pta_report.html`              | Nextflow autogenerated report.                                                      |
| `trace`                        | Nextflow autogenerated trace report for resource usage in tabular text format.      |
| `multiqc`                      | MultiQC report summarizing quality metrics across samples in the analysis run.      |

# Pipeline Options Outputs

If the workflow is run with `--keep_intermediate true` additional outputs will be saved out. This option is only recommended for debugging purposes. 