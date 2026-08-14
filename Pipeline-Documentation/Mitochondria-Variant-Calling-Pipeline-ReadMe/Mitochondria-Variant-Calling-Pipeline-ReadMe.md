# Mitochondria Variant Calling Documentation 

**NOTE:** For samples without existing alignment (i.e., raw fastq), the WGS workflow can be used for mitochondiral variant calling via: `--workflow wgs --run_sv`. See the [WGS wiki](WGS-Pipeline-ReadMe) documentation for more details. 

## Mitochondira Variant Calling Pipeline (`--workflow mitochondria_variant_calling`)  

This workflow is adapted from the `Mitochondrial short variant discovery (SNVs + Indels)` [GATK Best Practices workflow](https://gatk.broadinstitute.org/hc/en-us/articles/4403870837275-Mitochondrial-short-variant-discovery-SNVs-Indels). 

The available workflow 

    •	Step 1: Extract MT reads from input BAM
    •	Step 2: Revert to unmapped BAM file
    •	Step 3: Convert BAM to FASTQ
    •	Step 4: Map FASTQ to mitochondiral reference
    •	Step 5: Map FASTQ to shifted mitochondrial reference
        -- Due to the circular nature of the mitochondira, 
           mapping is done to a shifted referenece (8Kb shift)
           to allow for better mapping at the edges of the reference sequence.
           This is recommended in the GATK workflow for `Mutect2` calling, 
           but is not suggested for either `Mity` or `Mutserve`
    •	Step 6/7: Markduplicates for reads mapped to mitochondrial reference 
                  and shifted mitochondiral reference
    •	Step 8/9: Coordinate sort BAMs
    •	Step 10: Call variants with `Mity`: https://github.com/KCCG/mity 
                 using reads mapped to the mitochondrial reference
    •	Step 11: Call variants with `Mutserve`: https://github.com/seppinho/mutserve 
                 using reads mapped to the mitochondrial reference
    •	Step 12/13: Call variants with Mutect2 using reads mapped to the mitochondrial 
                 reference and shifted mitochondrial reference
    •	Step 14: Merge Mutect2 stats
    •	Step 15: Lift Mutect2 calls from the shifted mitochondrial reference to mitochondrial coordinates
    •	Step 16 (human): Pre-filter Mutect2 variants, compute sample contamination with 
                 Haplocheck and filter with FilterMutectCalls
    •	Step 16 (mouse): Filter Mutect2 variants with FilterMutectCalls
    •	Step 17: Left align filtered Mutect2 variants, and filter variants to include only `PASS` calls.
    •	Step 18: Compute mitochondrial base coverage
    •	Step 19: Prep VCF files from Mutect2, Mity, and Mutserve for merging
    •	Step 20: Merge variants
    •	Step 21: Compute average allele frequency across callers
    •	Step 22: Annotate variants with dbSNP, COSMIC (human), dbNSFP (human), and SnpEFF
    •	Step 23: Extract variants to table


## Mitochondira Variant Calling - Flowchart

```mermaid
flowchart TB

    v0(("BAM/BAI"))
    v1[GATK_PRINTREADS]

    v2[PICARD_REVERTSAM]
    v3[PICARD_SAMTOFASTQ]

    v4[BWA_MEM_MT]
    v5[BWA_MEM_SHIFTED_MT]

    v6[PICARD_MERGEBAMALIGNMENT_MT]
    v7[PICARD_MERGEBAMALIGNMENT_SHIFTED_MT]

    v8[PICARD_MARKDUPLICATES_MT]
    v9[PICARD_MARKDUPLICATES_SHIFTED_MT]

    v10[PICARD_SORTSAM_MT]
    v11[PICARD_SORTSAM_SHIFTED_MT]

    v12[MITY_RUNALL]
    v13[MUTSERVE]

    v14[PICARD_COLLECTWGSMETRICS]

    v15[GATK_MUTECT2_MT]
    v16[GATK_MUTECT2_SHIFTEDMT]

    v17[GATK_MERGEMUTECTSTATS]
    v18[PICARD_LIFTOVERVCF_MERGEVCF]

    v19[GATK_FILTERMUECTCALLS]

    v20[GATK_LEFTALIGNANDTRIMVARIANTS]

    v21[PICARD_MT_COVERAGEATEVERYBASE]

    v22[PREP_MTDNA_VCF]
    v23[BCFTOOLS_MERGECALLERS]
    v24[COMPUTE_AVG_AF]
    v25[SNPSIFT_ANNOTATE_DBSNP]
    v26[SNPEFF]
    v27[SNPEFF_ONEPERLINE]
    v28[SNPSIFT_EXTRACTFIELDS]

    i1([MT BAM])
    i2([Shifted MT BAM])

    o1([Mutect 2 Variant Calls]):::output
    o2([Mity Variant Calls]):::output
    o3([Mutserve Variant Calls]):::output
    o4([Coverage Metrics]):::output
    o5([Complete MT Coverage Stats]):::output
    o6([Merged VCF]):::output
    o7([dbSNP Annotated VCF]):::output
    o8([SnpEFF Annotated VCF]):::output
    o9([Variant Table]):::output


    v0 --> v1
    v1 --> v2
    v2 --> v3
    v3 --> v4
    v3 --> v5
    v4 --> v6
    v5 --> v7
    v2 -.SAM Header.-> v6
    v2 -.SAM Header.-> v7
    v6 --> v8
    v7 --> v9
    v8 --> v10
    v9 --> v11
    v10 --> i1
    v11 --> i2

    i1 --> v12
    v12 --> o2
    i1 --> v13
    v13 --> o3
    i1 --> v14
    v14 --> o4
    i1 --> v15
    i2 --> v16
    v15 --> |Mutect2 Filter Stats| v17
    v16 --> |Mutect2 Filter Stats| v17
    v15 --> |VCF| v18
    v16 --> |VCF| v18
    v17 --> v19
    v18 --> v19
    v19 --> v20 
    v20 --> o1

    i1 --> v21
    v21 --> o5

    o1 --> v22
    o2 --> v22
    o3 --> v22

    v22 --> v23
    v23 --> v24
    v24 --> v25
    v25 --> v26
    v26 --> v27
    v27 --> v28

    v23 --> o6
    v25 --> o7
    v26 --> o8
    v28 --> o9

classDef output fill:#90aaff,stroke:#6c8eff,stroke-width:2px,color:#000000
```

## Parameters for Mitochondria Variant Calling Pipeline

Defaults settings for mouse shown beflow. Human specific references are loaded when `--gen_org human` is called.

* `--pubdir`  
  	* Default: `/<PATH>`                                                                                                                                   
	* Comment: The directory that the saved outputs will be stored.

* `-w`  
	* Default: `/<PATH>`                                                                                                                                    
	* Comment: The directory that all intermediary files and nextflow processes utilize. This directory can become quite large. This should be a location on /fastscratch or other directory with ample storage.

* `--csv_input`  
	* Default: null  
	* Comment: CSV delimited sample sheet that controls how samples are processed. The required input header is: sampleID,bam,bai. See the repository wiki (https://github.com/TheJacksonLaboratory/jds-nf-workflows/wiki) for additional information.  

* `--gen_org`  
	* Default: `mouse`  
	* Comment: Options: `mouse`, `human`. At this time, only mouse and human are supported.   

* `--genome_build`  
	* Default: `GRCm38`  
	* Comment: Mouse specific. Options: GRCm38 or GRCm39. If gen_org == human, build defaults to GRCh38.     

* `--mt_contig_name`  
    * Default: `'chrM'`  
    * Comment: Name of the mitochondrial contig in the reference genome.

* `--mt_fasta`  
    * Default: `/<REFERENCE_CACHE>//mouse/GRCm38/genome/sequence/ensembl/GRCm38.p6/mtdna/Mus_musculus.GRCm38.dna.MT.fa`  
    * Comment: Path to the mitochondrial FASTA file.

* `--mt_genome`  
    * Default: `/<REFERENCE_CACHE>/mouse/GRCm38/genome/sequence/ensembl/GRCm38.p6/Mus_musculus.GRCm38.dna.primary_assembly.genome`  
    * Comment: Path to the mitochondrial genome file.

* `--mt_shifted_fasta`  
    * Default: `/<REFERENCE_CACHE>/mouse/GRCm38/genome/sequence/ensembl/GRCm38.p6/mtdna/Mus_musculus.GRCm38.dna.MT.shifted8k.fa`  
    * Comment: Path to the shifted mitochondrial FASTA file. Fasta coordinates are shifted to allow reads to map in regions that would otherwise be at the end of the reference sequence

* `--shift_back_chain`  
    * Default: `/<REFERENCE_CACHE>/mouse/GRCm38/genome/indices/ensembl/v102/bwa/Mus_musculus.GRCm38.dna.MT.shifted8k`  
    * Comment: Path to the chain file for shifting back MT coordinates. Fasta coordinates are shifted to allow reads to map in regions that would otherwise be at the end of the reference sequence, and this file allows for adjustment back to reference positions.  

* `--mt_fasta_index`  
    * Default: `/<REFERENCE_CACHE>/mouse/GRCm38/genome/indices/ensembl/v102/bwa/Mus_musculus.GRCm38.dna.MT`  
    * Comment: Path to the mitochondrial BWA FASTA index.

* `--mt_shifted_fasta_index`  
    * Default: `/<REFERENCE_CACHE>/mouse/GRCm38/genome/indices/ensembl/v102/bwa/Mus_musculus.GRCm38.dna.MT.shifted8k`  
    * Comment: Path to the shifted mitochondrial BWA FASTA index.

* `--mt_shifted_fasta_index`  
    * Default: `/<REFERENCE_CACHE>/mouse/GRCm38/genome/indices/ensembl/v102/bwa/Mus_musculus.GRCm38.dna.MT.shifted8k`  
    * Comment: Path to the shifted mitochondrial BWA FASTA index.

* `--filter_ambiguous_reads`  
    * Default: `/<REFERENCE_CACHE>/mouse/GRCm38/genome/indices/ensembl/v102/bwa/Mus_musculus.GRCm38.dna.MT.shifted8k`  
    * Comment: If specified the `samtools` bitwise filter: `-F 2304` removes all non primary alignment (0x100) and reads that are marked as supplementary alignment (0x800). In testing, we found such reads were more likely multi-mapped to nuclear DNA and were possible NUMT reads. .

* `--exclusion_sites`  
    * Default: `/<REFERENCE_CACHE>/mouse/GRCm38/genome/annotation/intervals/Mus_musculus.GRCm38.dna.MT.exclusion.bed`  
    * Comment: BED file of exclusion (i.e., blacklist) sites for chrM. This is used by Mutect2 for site filtering.

* `--max_allele_count`  
    * Default: `4`  
    * Comment: Maximum number of alleles to consider in Mutect2 calling.

* `--non_control_region_interval_list`  
    * Default: `/<REFERENCE_CACHE>/human/GRCh38/genome/annotation/intervals/non_control_region.chrM.interval_list`  
    * Comment: Interval list for non-control regions of chrM. Mutect2 calls in the non-control region of the un-shifted MT sequence.  

* `--control_region_shifted_interval_list`  
    * Default: `/<REFERENCE_CACHE>/human/GRCh38/genome/annotation/intervals/control_region_shifted.chrM.interval_list`  
    * Comment: Interval list for shifted control regions of chrM. Mutect2 calls in the control region of the shifted MT sequence.

* `--gen_ver`  
    * Default: `'GRCm38.99'`  
    * Comment: Genome version used for SnpEFF annotation.

* `--dbSNP`  
    * Default: `/<REFERENCE_CACHE>/mouse/GRCm38/genome/annotation/snps_indels/GCA_000001635.6_current_ids.vcf.gz`  
    * Comment: dbSNP VCF file for annotation.

* `--dbSNP_index`  
    * Default: `/<REFERENCE_CACHE>/mouse/GRCm38/genome/annotation/snps_indels/GCA_000001635.6_current_ids.vcf.gz.tbi`  
    * Comment: Index for dbSNP VCF.

* `--dbNSFP`  
    * Default: `/<REFERENCE_CACHE>/human/GRCh38/genome/annotation/function/dbNSFP4.2a.gatk_formatted.txt.gz`  
    * Comment: dbNSFP annotation file.

* `--snpEff_config`  
    * Default: `/<REFERENCE_CACHE>/mouse/GRCm38/genome/indices/snpEff_5_1/snpEff.config`  
    * Comment: snpEff configuration file.

* `--cosmic`  
    * Default: `/<REFERENCE_CACHE>/human/GRCh38/genome/annotation/function/COSMICv95_Coding_Noncoding.gatk_formatted.vcf.gz`  
    * Comment: COSMIC VCF file for annotation. Used only when `--gen_org` == human. 

* `--cosmic_index`  
    * Default: `/<REFERENCE_CACHE>/human/GRCh38/genome/annotation/function/COSMICv95_Coding_Noncoding.gatk_formatted.vcf.gz.tbi`  
    * Comment: Index for COSMIC VCF. Used only when `--gen_org` == human. 

* `--multiqc_config_mt`  
    * Default: `/<REFERENCE_CACHE>/bin/shared/multiqc/mt_variant_calling.yaml`  
    * Comment: MultiQC configuration file


# Pipeline Default Outputs 
**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run. 
 
| Naming Convention                                         | Description                                                                                                  |
| -----------------------------------------                 | ------------------------------------------------------------------------------------------------------------ |
| `*.html`                                                  | Nextflow autogenerated report                                                                                |
| `trace.txt`                                               | Nextflow trace of processes                                                                                  |
| `mt_callers/*mutect2.exclusionFiltered.final.vcf.gz{tbi}` | Mutect2 variant calls following GATK FilterMutectCalls                                                       |
| `mt_callers/*mutect2.splitAndPassOnly.vcf.gz{tbi}`        | Mutect2 variant calls following GATK FilterMutectCalls, and multi-allelic calls split, and PASS filtered     |
| `mt_callers/*mutserve.norm.vcf.gz{.tbi}`                  | MutServe variant calls                                                                                       |
| `mt_callers/*mity.normalise.vcf.gz{.tbi}`                 | Mity variant calls                                                                                           |
| `mt_callers/*per_base_coverage.tsv`                       | Per base coverage of the mitochondrial                                                                       |
| `mt_callers/*mtdna_mergedCallers.vcf`                     | Merged calls from Mutect2, Mity, and Mutserve.                                                                |
| `mt_callers/stats/*dup_metrics.txt`                       | Metrics from GATK MarkDuplicates                                                                             |
| `mt_callers/stats/*theoretical_sensitivity.mt.txt`        | Theoretical sensitiy metrics from GATK CollectWGSMetrics                                                     |
| `mt_callers/stats/*CollectWgsMetrics.mt.txt`              | Metrics from GATK CollectWGSMetrics                                                                          |
| `mt_callers/stats/*d.filtered.vcf.gz.filteringStats.tsv`  | Metrics from GATK FilterMutectCalls                                                                          |
| `*mtdna_mergedCallers_avgAF_dbsnpID.vcf`                  | Merged variants annotated with dbSNP IDs                                                                     |
| `*mtdna_mergedCallers_annotated.vcf`                      | Merged variants annotated with SnpEFF, and if human COSMIC and DBNSFP.                                       |
| `*snpsift_finalTable.mtdna.txt`                           | Table of variants extracted from `*mtdna_mergedCallers_annotated`                                            |

## CSV Input Sample Sheet

The required input header is: `sampleID,bam,bai`.

* The `sampleID` column is a unique identifies for each individual sample, which is associated with other samples based on status and patient ID.  
* The `bam` and `bai` column must contain absolute paths or URLs to a BAM and associated BAM index file.   


### An example csv file:

```
sampleID,bam,bai
Sample_42,/path/to/sample_42.bam,/path/to/sample_42.bam.bai
Sample_101,/path/to/sample_101.bam,/path/to/sample_101.bam.bai
Sample_10191,/path/to/sample_10191.bam,/path/to/sample_10191.bam.bai
```