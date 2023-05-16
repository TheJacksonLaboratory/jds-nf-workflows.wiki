# Paired Tumor Analysis (PTA) Documentation

## Paired Tumor Analysis Pipeline (--workflow pta)

For all input samples: 

•	Step 1: Jax Trimmer   
•	Step 2: Get Read Group Information   
•	Step 3: BWA-MEM Alignment   
•	Step 4: Picard SortSam and Mark Duplicates   
•	Step 6: Base Recalibrator and Apply BQSR   
•	Step 5: Collect Alignment Summary Metrics   


If paired sample:   
•	Step 5: Conpair for sample contamination analysis   
•	Step 5: Germline variant calling  
•	Step 5: Germline variant filtering   
•	Step 5: Germline variant annotation   

For all samples (NA12878 used if unpaired):   
•	Step 8: GATK Mutect2 variant caller  
•	Step 6: Filter Mutect2 calls  

•	Step 5: Lancet variant caller  

•	Step 6: Manta SV caller   
•	Step 6: Strelka2 SNV and SV caller   

•	Step 6: Gridss SV caller   
•	Step 6: Gripss SV filter of Gridss calls  

•	Step 6: Bicseq2 sample normalization for normal and tumor  
•	Step 6: Bicseq2 segmentation CNV calling (paired for paired, or on single sample for unpaired)  

•	Step 6: MSIsensor2 MSI calling  






•	Step 5: Collect Alignment Summary Metrics  



•	Step 10: GATK Select Variants SNP and INDEL (separately)  
•	Step 11: VCF Annotate SNP and INDEL  


If Human:  
•	Step 12: Cosmic Annotation SNP and INDEL (separately)  
•	Step 13: SnpEff and DBNSFP  
•	Step 14: SnpSift Extract Fields  







[85/68bf95] process > PTA:MERGE_PREP (fizzbang--t_bang--n_fizz)                         [100%] 1 of 1
[fc/5db5a7] process > PTA:RENAME_VCF (fizzbang--t_bang--n_fizz)                         [100%] 1 of 1
[b0/dc1c40] process > PTA:COMPRESS_INDEX_VCF (fizzbang--t_bang--n_fizz)                 [100%] 1 of 1
[36/fbf0b9] process > PTA:BCFTOOLS_SPLITMULTIALLELIC (fizzbang--t_bang--n_fizz)         [100%] 1 of 1
[68/be67b9] process > PTA:SPLIT_MNV (fizzbang--t_bang--n_fizz)                          [100%] 1 of 1
[0d/3548fe] process > PTA:GATK_SORTVCF_TOOLS (fizzbang--t_bang--n_fizz)                 [100%] 1 of 1
[-        ] process > PTA:BCFTOOLS_MERGECALLERS                                         -
[-        ] process > PTA:COMPRESS_INDEX_VCF_ALL_CALLERS                                -
[-        ] process > PTA:BEDTOOLS_STARTCANDIDATES                                      -
[-        ] process > PTA:GET_CANDIDATES                                                -
[-        ] process > PTA:COMPRESS_INDEX_VCF_REGION                                     -
[-        ] process > PTA:VCF_TO_BED                                                    -
[-        ] process > PTA:LANCET_CONFIRM                                                -
[-        ] process > PTA:COMPRESS_INDEX_VCF_REGION_LANCET                              -
[-        ] process > PTA:BCFTOOLS_INTERSECTVCFS                                        -
[-        ] process > PTA:RENAME_METADATA_LANCET                                        -
[-        ] process > PTA:MERGE_PREP_LANCET                                             -
[-        ] process > PTA:RENAME_VCF_LANCET                                             -
[-        ] process > PTA:COMPRESS_INDEX_VCF_LANCET                                     -
[-        ] process > PTA:BCFTOOLS_SPLITMULTIALLELIC_LANCET                             -
[-        ] process > PTA:SPLIT_MNV_LANCET                                              -
[-        ] process > PTA:REMOVE_CONTIG                                                 -
[-        ] process > PTA:GATK_SORTVCF_TOOLS_LANCET                                     -
[-        ] process > PTA:BCFTOOLS_MERGECALLERS_FINAL                                   -
[-        ] process > PTA:COMPRESS_INDEX_VCF_MERGED                                     -
[-        ] process > PTA:MERGE_COLUMNS                                                 -
[-        ] process > PTA:ADD_NYGC_ALLELE_COUNTS                                        -
[-        ] process > PTA:ADD_FINAL_ALLELE_COUNTS                                       -
[-        ] process > PTA:FILTER_PON                                                    -
[-        ] process > PTA:FILTER_VCF                                                    -
[-        ] process > PTA:SNV_TO_MNV_FINAL_FILTER                                       -
[-        ] process > PTA:GATK_SORTVCF_SOMATIC                                          -
[-        ] process > PTA:REORDER_VCF_COLUMNS                                           -
[-        ] process > PTA:COMPRESS_INDEX_MERGED_VCF                                     -
[-        ] process > PTA:VEP_SOMATIC                                                   -
[-        ] process > PTA:COSMIC_ANNOTATION_SOMATIC                                     -
[-        ] process > PTA:COSMIC_CANCER_RESISTANCE_MUTATION_SOMATIC                     -
[-        ] process > PTA:SNPSIFT_ANNOTATE_DBSNP_SOMATIC                                -
[-        ] process > PTA:SOMATIC_VCF_FINALIZATION                                      -
[-        ] process > PTA:ANNOTATE_BICSEQ2_CNV                                          -
[bb/c0a045] process > PTA:MERGE_SV (fizzbang--t_bang--n_fizz)                           [100%] 1 of 1
[aa/505ba0] process > PTA:ANNOTATE_SV (fizzbang--t_bang--n_fizz)                        [100%] 1 of 1
[9c/b8ee76] process > PTA:ANNOTATE_SV_SUPPLEMENTAL (fizzbang--t_bang--n_fizz)           [100%] 1 of 1
[38/14f33b] process > PTA:ANNOTATE_GENES_SV (fizzbang--t_bang--n_fizz)                  [100%] 1 of 1
[d0/65143e] process > PTA:ANNOTATE_GENES_SV_SUPPLEMENTAL (fizzbang--t_bang--n_fizz)     [100%] 1 of 1
[-        ] process > PTA:ANNOTATE_SV_WITH_CNV                                          -
[-        ] process > PTA:ANNOTATE_SV_WITH_CNV_SUPPLEMENTAL                             -
[-        ] process > PTA:FILTER_BEDPE                                                  -
[-        ] process > PTA:FILTER_BEDPE_SUPPLEMENTAL                                     -
[cc/c22654] process > PTA:MULTIQC                                                       [100%] 1 of 1 ✔



## Parameters for PTA Pipeline  

| Parameter              | Default                                                                            | Description                                                                                                                                                                                                           |
| ---------------------  | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--pubdir` | `/<PATH>` | The directory that the saved outputs will be stored.
| `--organize_by` | `sample` | How to organize the output folder structure. Options: sample or analysis.
| `--cacheDir` | `/projects/omics_share/meta/containers` | This is directory that contains cached Singularity containers. JAX users should not change this parameter.
| `-w `| `/<PATH>` | The directory that all intermediary files and nextflow processes utilize. This directory can become quite large. This should be a location on /fastscratch or other directory with ample storage.
| `--csv_input` | `/<FILE_PATH>` | CSV delimited sample sheet that controls how samples are processed. The required input header is: patient,sex,status,sampleID,lane,fastq_1,fastq_2. See note below on this page for additional information on file format. 
| `--xenome_prefix` |` /projects/compsci/omics_share/human/GRCh38/supporting_files/xenome/trans_human_GRCh38_84_NOD_based_on_mm10_k25`| Xenome index for deconvolution of human and mouse reads. Used when `--pdx` is run. 
| `--pdx` | `false` | Options: false, true. If specified, 'Xenome' is run on reads to deconvolute human and mouse reads. Human only reads are used in analysis. 
| `--min_pct_hq_reads` | `0.0` | The minimum percent of high-quality reads passing when trimming the fastq files to continue with the analysis. 0.0 disables this filter.
| `--hq_pct` | `70` | The percentage of bases within a read that must be high quality for the read to pass filtering"
| `--ref_fa` | `'/projects/omics_share/human/GRCh38/genome/sequence/gatk/Homo_sapiens_assembly38.fasta'` | The reference fasta to be used throughout the process for alignment as well as any downstream analysis, points to human reference when --gen_org human. JAX users should not change this parameter.
| `--ref_fa_indices` | `'/projects/omics_share/human/GRCh38/genome/indices/gatk/bwa/Homo_sapiens_assembly38.fasta'` | Pre-compiled BWA index files. JAX users should not change this parameter.
| `--ref_fa_dict` | `'/projects/omics_share/human/GRCh38/genome/sequence/gatk/Homo_sapiens_assembly38.dict'` | FASTA dictonary file. JAX users should not change this parameter. 
| `--combined_reference_set`| `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/combined_ref_set/Homo_sapiens_assembly38.fasta'` | Several tools (GRIDSS, SVABA) requires reference and bwa index files in same directory. Links used within this directory to avoid duplication of fasta and bwa indicies. See note in directory. 
| `--mismatch_penalty` | `-B 8` | The BWA penalty for a mismatch.
| `--gold_std_indels` | `'/projects/omics_share/human/GRCh38/genome/annotation/snps_indels/Mills_and_1000G_gold_standard.indels.hg38.vcf.gz’`| Used in GATK BaseRecalibrator and variant tranche recalibration derived from the GATK resource bundle. JAX users should not change this parameter.
| `--phase1_1000G `| `'/projects/omics_share/human/GRCh38/genome/annotation/snps_indels/1000G_phase1.snps.high_confidence.hg38.vcf.gz'` | Used in GATK BaseRecalibrator derived from the GATK resource bundle. JAX users should not change this parameter.
| `--dbSNP` | `'/projects/omics_share/human/GRCh38/genome/annotation/snps_indels/dbsnp_151.vcf.gz'` | Used in variant annotation, GATK BaseRecalibrator, variant tranche recalibration, and by SVABA. JAX users should not change this parameter.
| `--dbSNP_index` | `'/projects/omics_share/human/GRCh38/genome/annotation/snps_indels/dbsnp_151.vcf.gz.tbi'` | Index associated with the dbsnp file. 
| `--chrom_contigs` | `'/projects/omics_share/human/GRCh38/genome/sequence/gatk/Homo_sapiens_assembly38.primaryChr.contig_list'` | Contig list used for scatter / gather in calling and annotation. 
| `--chrom_intervals` | `'/projects/omics_share/human/GRCh38/genome/annotation/intervals/hg38_calling_intervals/'` | Chromosome intervals used for scatter gather in calling. 
| `--call_val` | `50` | The minimum phred-scaled confidence threshold at which variants should be called.
| `--ploidy_val `| `'-ploidy 2'` | Sample ploidy used by Haplotypecaller in germline small variant calling. 
| `--excludeIntervalList` | `'/projects/compsci/omics_share/human/GRCh38/genome/annotation/intervals/hg38_haplotypeCaller_skip.interval_list'` | Germline caller exclusion list. 
| `--hapmap` | `'/projects/compsci/omics_share/human/GRCh38/genome/annotation/snps_indels/hapmap_3.3.hg38.vcf.gz'` | variant tranche recalibration requirement derived from the GATK resource bundle. 
| `--omni` | `'/projects/compsci/omics_share/human/GRCh38/genome/annotation/snps_indels/1000G_omni2.5.hg38.vcf.gz'` | variant tranche recalibration requirement derived from GATK resource bundle. 
| `--pon_bed` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/filtering/WGS_1000g_GRCh38.pon.bed'` | Panel of normal samples used in in snp and indel filtering.
| `--intervalListBed` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/filtering/SureSelect_V6plusCOSMIC.target.GRCh38_full_analysis_set_plus_decoy_hla.interval_list.bed'` | This file is used to extract small variants in non-exonic regions. Such calls are then attempted to be recovered via Lancet calls.
| `--lancet_beds_directory` | `'/projects/omics_share/human/GRCh38/genome/annotation/intervals/lancet_chr_beds/'` | Lancet interval bed files used in calling by that tool. 
| `--mappability_directory` | `'/projects/compsci/omics_share/human/GRCh38/genome/annotation/intervals/mappability'` | Bicseq2 input requirement. Derived from the tool developer resource pack. 
| `--bicseq2_chromList` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/configs/sampleId.bicseq2.config'` | Bicseq2 config requirement. Derived from the tool developer resource pack.
| `--bicseq2_no_scaling`| `false` | false: estimate 'lamda' smoothing factor from data for CNV profile calling. true: Use standard 'lamda | 4' smoothing for CNV profile calling. If BicSeq2 fails with an error, set this parameter to 'true'.
| `--germline_filtering_vcf` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/filtering/gnomad-and-ALL_GRCh38_sites.20170504.normalized.modified.PASS.vcf.gz'` | Germline reference file used in Gridss SV call filtering. Provided by the tool developer resource pack. 
| `--gripss_pon` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/gripss_pon'` | Panel of normal files for Gripss SV call filering. Provided by the tool developer resource pack.
| `--callRegions` | `'/projects/compsci/omics_share/human/GRCh38/genome/annotation/intervals/GRCh38.callregions.bed.gz'` | Manta calling regions. Provided by the tool developer resource pack.
| `--strelka_config` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/configs/configureStrelkaSomaticWorkflow.py.ini'` | Strelka input configuration. Provided by the tool developer resource pack.
| `--msisensor_model` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/msisensor2/models_hg38'` | Model files for MSI calling via MSIsensor2. Provided by the tool developer resource pack.
| `--vep_cache_directory` | `'/projects/compsci/omics_share/human/GRCh38/genome/annotation/vep_data'` | VEP annotation cache. Cache provided is for Ensembl v109.  
| `--vep_fasta` | `'/projects/compsci/omics_share/human/GRCh38/genome/sequence/ensembl/GRCh38.p13/Homo_sapiens.GRCh38.dna.primary_assembly.fa'` | VEP requires an ensembl based fasta. GRCh38.p13 is used for v97-v109.  
| `--cosmic_cgc` | `'/projects/compsci/omics_share/human/GRCh38/genome/annotation/function/cancer_gene_census_v97.csv'` | COSMIC Cancer Gene Census annotation file. Index for file required within same location. 
| `--cosmic_cancer_resistance_muts` | `'/projects/compsci/omics_share/human/GRCh38/genome/annotation/function/CosmicResistanceMutations.tsv.gz'` | COSMIC Resistance Mutations file. Index for file required within same location. 
| `--ensembl_entrez` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/annotations/GRCh39.p13_ensemblv109_entrez_id_map.csv'`| Ensembl to Entrez gene ID to HGNC symbol mapping file. used in somatic vcf finalization.
| `--cytoband` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/annotations/GRCh38.cytoBand.UCSC.chr.sorted.txt'` | File used in bicseq2 annotations
| `--dgv` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/annotations/DGV.GRCh38_hg38_variants_2020-02-25.bed'` | File used in bicseq2 annotations
| `--thousandG` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/annotations/1KGP.CNV.GRCh38.canvas.merged.bed'` | File used in bicseq2 annotations
| `--cosmicUniqueBed` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/annotations/CosmicCompleteCNA_uniqIntervals.bed'` | File used in bicseq2 annotations
| `--cancerCensusBed` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/annotations/cancer_gene_census.GRCh38-v92.bed'` | File used in bicseq2 annotations and SV annotation. 
| `--ensemblUniqueBed` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/annotations/ensembl_genes_unique_sorted.final.v93.chr.sorted.bed'` | File used in bicseq2 annotations and SV annotation.   
| `--gap` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/annotations/GRCh38.gap.UCSC.annotated.chr.sorted.bed'` | File used in SV annotation.
| `--dgvBedpe` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/annotations/DGV.GRCh38_hg38_variants_2020-02-25.bedpe'` | File used in SV annotation.
| `--thousandGVcf` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/annotations/1KGP.pruned_wAFs.PASS_and_MULTIALLELIC_Mosaic.GRCh38.vcf'` | File used in SV annotation.
| `--svPon` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/annotations/1000G-SV-PON.survivor-merged.GRCh38.filtered.bedpe'` | File used in SV annotation.
| `--cosmicBedPe` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/annotations/cosmic-sv-GRCh38-v92.bedpe'` | File used in SV annotation.
| `--na12878_bam` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/NA12878/NA12878_realigned_BQSR.bam'` | NA12878 BAM file. Used in un-paired sample analysis. 
| `--na12878_bai` | `'/projects/compsci/omics_share/human/GRCh38/supporting_files/PTA_inputs/NA12878/NA12878_realigned_BQSR.bai'` | NA12878 BAM index file. Used in un-paired sample analysis. 
| `--na12878_sampleName` | `'ERR194147_1.fastq.gz_filtered_trimmed'` | NA12878 sample name within the NA12878 BAM file. 
| `--read_type` | `PE` | Only 'PE' is accepted for this workflow. 



## CSV Input Sample Sheet

The required input header is: `patient,sex,status,sampleID,lane,fastq_1,fastq_2`. Samples can be provided either paired or un-paired. 

* The `patient` column defines how samples are paired. All combinations of normal and tumor samples that share the same `patient` ID will be paired.  
* The `sex` column is unused in the workflow at this time.  
* The `status` column defines if each sample is either `'normal': 0` or `'tumor': 1`.  
* The `sampleID` column is a unique identifies for each individual sample, which is associated with other samples based on status and patient ID.  
* The `lane` column contains lane information for individual samples. If a single sample ID is provided with multiple lanes, the seqences from each lane will be concatenated prior to analysis. 
* The `fastq_1` and `fastq_2` columns must contain absolute paths to read 1 and read 2 from an Illumina paired-end sequencing run.   


### Basic examples: 

#### An example paired analysis:

```
patient,sex,status,sampleID,lane,fastq_1,fastq_2
PATIENT_42,XX,0,NORMAL_1,L1,/path/to/normal1_R1.fastq.gz,/path/to/normal1_R2.fastq.gz
PATIENT_42,XX,1,TUMOR_1,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
```

In the example case above the following output directories will be generated:  

```
PATIENT_42--NORMAL_1: Contains all NORMAL_1 sample specific files
PATIENT_42--TUMOR_1: Contains all TUMOR_1 specific files
PATIENT_42--TUMOR_1--NORMAL_1: Contains all TUMOR_1 by NORMAL_1 specific files
```

Additional information on outputs is provided below. 


#### An example paired analysis with multiple lanes:

```
patient,sex,status,sampleID,lane,fastq_1,fastq_2
PATIENT_42,XX,0,NORMAL_1,L1,/path/to/normal1_R1.fastq.gz,/path/to/normal1_LANE1_R2.fastq.gz
PATIENT_42,XX,0,NORMAL_1,L2,/path/to/normal1_R1.fastq.gz,/path/to/normal1_LANE2_R2.fastq.gz
PATIENT_42,XX,0,NORMAL_1,L3,/path/to/normal1_R1.fastq.gz,/path/to/normal1_LANE3_R2.fastq.gz
PATIENT_42,XX,1,TUMOR_1,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
```

In the example case above the three lanes provided for the normal sample will be concatenated and the concatenated reads will be passed forward for analysis. Samples with a single lane will be passed forward for analysis. A mix of samples with multiple lanes, and single lanes can be provided. 

The following output directories will be generated:  

```
PATIENT_42--NORMAL_1: Contains all NORMAL_1 sample specific files
PATIENT_42--TUMOR_1: Contains all TUMOR_1 specific files
PATIENT_42--TUMOR_1--NORMAL_1: Contains all TUMOR_1 by NORMAL_1 specific files
```

Additional information on outputs is provided below. 

#### An example unpaired analysis: 

```
patient,sex,status,sampleID,lane,fastq_1,fastq_2
PATIENT_42,XX,1,TUMOR_1,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
```

*Note:* In cases when tumor is provided without matched normal, NA12878 is used as a proxy normal sample in somatic small variant, and somatic structural variant calling. CNV calling is done with `BicSeq2` on the tumor sample alone. Germline calling on NA12878 is not done. Sample contamination and concordance via `Conpair` is also not done against NA12878. A mix of samples with and without pairs can also be provided. 

The output directory structure of tumor only samples will be as follows:  

```
PATIENT_42--TUMOR_1: Contains all TUMOR_1 specific files
PATIENT_42--TUMOR_1--NA12878: Contains all TUMOR_1 by NA12878 specific files
```

Additional information on outputs is provided below. 


#### An example of mixed paired and unpaired analysis: 

```
patient,sex,status,sampleID,lane,fastq_1,fastq_2
PATIENT_42,XX,1,TUMOR_1,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
PATIENT_101,XX,0,NORMAL_1,L1,/path/to/normal1_R1.fastq.gz,/path/to/normal1_R2.fastq.gz
PATIENT_101,XX,1,TUMOR_1,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
```

The output directory structure of samples will be as follows:  

```
PATIENT_42--TUMOR_1: Contains all TUMOR_1 specific files
PATIENT_42--TUMOR_1--NA12878: Contains all TUMOR_1 by NA12878 specific files
PATIENT_101--TUMOR_1: Contains all TUMOR_1 specific files
PATIENT_101--TUMOR_1--NORMAL_1: Contains all TUMOR_1 by NORMAL_1 specific files
```

Additional information on outputs is provided below.  

*Note:* In cases when tumor is provided without matched normal, NA12878 is used as a proxy normal sample in somatic small variant, and somatic structural variant calling. CNV calling is done with `BicSeq2` on the tumor sample alone. Germline calling on NA12878 is not done. Sample contamination and concordance via `Conpair` is also not done against NA12878. A mix of samples with and without pairs can also be provided. 

The output directory structure of tumor only samples will be as follows:  

```
PATIENT_42--TUMOR_1: Contains all TUMOR_1 specific files
PATIENT_42--TUMOR_1--NA12878: Contains all TUMOR_1 by NA12878 specific files
```

Additional information on outputs is provided below.  

### Many samples for one patient:

The workflow supports the mapping on one to many, many to one, and many to many normal and tumor samples.  

An example one to many analysis:  

```
patient,sex,status,sampleID,lane,fastq_1,fastq_2
PATIENT_42,XX,0,NORMAL_1,L1,/path/to/normal1_R1.fastq.gz,/path/to/normal1_R2.fastq.gz
PATIENT_42,XX,1,TUMOR_1,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
PATIENT_42,XX,1,TUMOR_2,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
PATIENT_42,XX,1,TUMOR_3,L1,/path/to/tumor1_R1.fastq.gz,/path/to/tumor1_R2.fastq.gz
```

In cases of one to many, many to one, and many to many all combinations of samples will be processes against one another.  

In the example case above the following output directories will be generated:  

```
PATIENT_42--NORMAL_1: Contains all NORMAL_1 sample specific files
PATIENT_42--TUMOR_1: Contains all TUMOR_1 specific files
PATIENT_42--TUMOR_2: Contains all TUMOR_2 specific files
PATIENT_42--TUMOR_3: Contains all TUMOR_3 specific files
PATIENT_42--TUMOR_1--NORMAL_1: Contains all TUMOR_1 by NORMAL_1 specific files
PATIENT_42--TUMOR_2--NORMAL_1: Contains all TUMOR_2 by NORMAL_1 specific files
PATIENT_42--TUMOR_3--NORMAL_1: Contains all TUMOR_3 by NORMAL_1 specific files
```


# Pipeline Default Outputs 

**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run.  

**NOTE:** All files contained in 'stats' directories are captured by `MultiQC` reports.  

The pipelines will output several directories relative to files that apply to individual sample or combinations of samples.

Following the example naming in the csv section above for "an example paired analysis": 

Normal specific results: 

`PATIENT_42--NORMAL_1: Contains all NORMAL_1 sample specific files`

| Naming Convention                              | Description                                                                                                                      |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `*_haplotypecaller.gatk.filtered.vcf.gz` | Final filtered SNP and InDEL calls from haplotypecaller. |
| `*_germline_snv_indel_annotated_filtered_final.vcf` | Final filtered SNP and InDEL calls from haplotypecaller with VEP annotations. |
| `bam/*_realigned_BQSR.bam` | Final duplicate marked, BQSR realigned bam file used in calling. |
| `bam/*_realigned_BQSR.bai` | Bam index file. |
| `stats/*_stat` | BWA alignment metrics. |
| `stats/*_AlignmentMetrics.txt` | GATK Alignment metrics. |
| `stats/*_CollectWgsMetrics.txt` | GATK collect WGS metrics output. |
| `stats/*_recal_data.table` | GATK Baserecalibration table. |
| `stats/*_dup_metrics.txt` | Picard mark duplicates output. |
| `stats/*_insert_size.txt` | Estimated library insert size. |
| `stats/*_R1.fastq.gz_filtered_trimmed_fastqc.html` | FastQC report. |
| `stats/*_R2.fastq.gz_filtered_trimmed_fastqc.html` | FastQC report. |
| `stats/*R1.fastq.gz_filtered_trimmed_fastqc.zip` | FastqQC report. |
| `stats/*R2.fastq.gz_filtered_trimmed_fastqc.zip` | FastqQC report. |




**NOTE:** When tumor-only samples are run, there will be no `<PATIENT>--NA12878` directory output. As all files associated with NA12878 specifically are not relevant. 


## Tumor specific results: 

`PATIENT_42--TUMOR_1: Contains all TUMOR_1 specific files`


| Naming Convention                              | Description                                                                                                                      |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `bam/*_realigned_BQSR.bam` | Final duplicate marked, BQSR realigned bam file used in calling. ||
| `bam/*_realigned_BQSR.bai` | Bam index file. |
| `stats/*_stat` | BWA alignment metrics. |
| `stats/*_AlignmentMetrics.txt` | GATK Alignment metrics. |
| `stats/*_CollectWgsMetrics.txt` | GATK collect WGS metrics output. |
| `stats/*_recal_data.table` | GATK Baserecalibration table. |
| `stats/*_dup_metrics.txt` | Picard mark duplicates output. |
| `stats/*_insert_size.txt` | Estimated library insert size. |
| `stats/*_R1.fastq.gz_filtered_trimmed_fastqc.html` | FastQC report. |
| `stats/*_R2.fastq.gz_filtered_trimmed_fastqc.html` | FastQC report. |
| `stats/*R1.fastq.gz_filtered_trimmed_fastqc.zip` | FastqQC report. |
| `stats/*R2.fastq.gz_filtered_trimmed_fastqc.zip` | FastqQC report. |
| `msi/*msisensor` | MSI Status. "The recommended msi score cutoff value is 20% (msi high: msi score >= 20%)" |



## Paired sample results: 

`PATIENT_42--TUMOR_1--NORMAL_1: Contains all TUMOR_1 by NORMAL_1 specific files`

| Naming Convention                              | Description                                                                                                                      |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `*_concordance.txt` | Sample concordance from `Conpair`. |
| `*_contamination.txt` | Sample contamination from `Conpair`. |
| `*_cnv_annotated_final.bed` | Final CNV calls restricted to high confidence and with provided with annotations. |
| `*_cnv_annotated_supplemental.bed` | All CNV calls with annotations. |
| `*_somatic_snv_indel_annotated_filtered_final.vcf` | 
| `*_somatic_snv_indel_annotated_filtered_supplemental.vcf` | 
| `*_somatic_snv_indel_annotated_filtered_final.txt` | 
| `*_somatic_snv_indel_annotated_filtered_final.maf` | 
| `*_sv_annotated_somatic_final.bedpe` | Somatic structural variant calls with polished annotations. |
| `*_sv_annotated_somatic_high_confidence_final.bedpe` | Somatic structural variant calls restricted to high confidence calls with polished annotations. |
| `*_sv_annotated_somatic_supplemental.bedpe` | Somatic structural variant calls with all annotations. |
| `*_sv_annotated_somatic_high_confidence_supplemental.bedpe` | Somatic structural variant calls restricted to high confidence calls with all annotations. |
| `callers/*.bicseq2.png` | Bicseq2 output. |
| `callers/*.bicseq2.txt` | Bicseq2 raw CNV calls. |
| `callers/*_lancet_merged.vcf.gz` | Lancet raw SNP/InDEL calls. |
| `callers/*_manta_candidateSmallIndels.vcf.gz` | Manta raw small indel calls. |
| `callers/*_manta_candidateSV.vcf.gz` | Manta raw candidate SV calls. |
| `callers/*_manta_diploidSV.vcf.gz` | Manta raw diploid SV calls. |
| `callers/*_manta_somaticSV.vcf.gz` | Manta raw somatic SV calls. |
| `callers/*_mutect2_somatic.filtered.vcf.gz` | Mutect2 calls filtered by GATK 'filtermutectcalls'. |
| `callers/*_strelka_somatic.indels.vcf.gz` | Strelka raw InDEL calls. |
| `callers/*_strelka_somatic.snvs.vcf.gz` | Strelka raw snv calls. |
| `callers/*_.gripss.filtered.vcf.gz` | Gridss SV calls as filtered by Gripss. |
| `stats/*_mutect2_somatic.filtered.vcf.gz.filteringStats.tsv` | Filter Mutect2 Calls QC stats output. |



## Additional result output: 


| Naming Convention              | Description                                                                         |
| ------------------------------ | ------------------------------------------------------------------------------------|
| `pta_report.html`              | Nextflow autogenerated report.                                                      |
| `trace`                        | Nextflow autogenerated trace report for resource usage in tabular text format.      |
| `multiqc`                      | MultiQC report summarizing quality metrics across samples in the analysis run.      |

# Pipeline Options Outputs

If the workflow is run with `--keep_intermediate true` additonal outputs will be saved out. This option is only recommended for debugging purposes. 