# Whole Exome Sequencing (WES) Documentation

## Whole Exome Sequencing Pipeline (--workflow wes)
•	Step 1: Quality Statistics  
•	Step 2: Get Read Group Information  
•	Step 3: BWA-MEM Alignment  
•	Step 4: Variant Preprocessing - Part 1 (Picard sortsam/mark duplicates)  

If Mouse:  
•	Step 5: Variant Pre-Processing – Part 2 (Picard Collect HS Metrics)  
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

## Parameters for WES Pipelines
| Parameter            | Default                                                                                                                       | Description                                                                                                                                                                                                           |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--sample_folder`    | `/<PATH>`                                                                                                                     | The path to the folder that contains all the samples to be run by the pipeline. The files in this path can also be symbolic links.                                                                                    |
| `--extension`        | `.fastq.gz`                                                                                                                   | The expected extension for the input read files.                                                                                                                                                                      |
| `--pattern`          | `"*_R{1,2}*"`                                                                                                                 | The expected R1 / R2 matching pattern. The default value will match reads with names like this `READ_NAME_R1_MoreText.fastq.gz` or `READ_NAME_R1.fastq.gz`                                                            |
| `--read_type`        | `PE`                                                                                                                          | Options: `PE` and `SE`. Default: `PE`. Type of reads: paired end (PE) or single end (SE).                                                                                                                             |
| `--gen_org`          | `mouse`                                                                                                                       | Options: `mouse` and `human`.                                                                                                                                                                                         |
| `--ref_fa`           | `'/projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.toplevel.fa'`                       | The reference fasta to be used throughout the process for alignment as well as any downstream analysis, points to human reference when `--gen_org human`. JAX users should not change this parameter.                 |
| `--ref_fa_indices`   | `'/projects/omics_share/mouse/GRCm38/genome/indices/ensembl/v102/bwa/Mus_musculus.GRCm38.dna.toplevel.fa'`                                 | Pre-compiled BWA index files, points to human reference when `--gen_org human`. JAX users should not change this parameter.                                                                                           |
| `--min_pct_hq_reads` | `0.0`                                                                                                                         | The minimum percent of high-quality reads passing when trimming the fastq files.                                                                                                                                      |
| `--target_gatk`      | `'/projects/omics_share/mouse/GRCm38/supporting_files/mm10Exome_v4_12-19.1.mm10.baits_and_targets.bare.bed'`                  | A bed file with WES target intervals as defined in the capture array used in the data, points to human bed file when `--gen_org human`. NOTE: This file MUST reflect the capture array used to generate your data.    |
| `--target_picard`    | `'/projects/omics_share/mouse/GRCm38/supporting_files/mm10Exome_v4_12-19.1.mm10.baits_and_targets.bare.picard.interval_list'` | A GATK interval file covering WES target intervals. Used in calculating coverage metrics. NOTE: This file MUST reflect the capture array used to generate your data.                                                  |
| `--bait_picard`      | `'/projects/omics_share/mouse/GRCm38/supporting_files/mm10Exome_v4_12-19.1.mm10.baits_and_targets.bare.picard.interval_list'` | A GATK interval file covering WES target intervals. Used in calculating coverage metrics. This file can be the same as the interval file,  NOTE: This file MUST reflect the capture array used to generate your data. |
| `--mismatch_penalty` | `-B 8`                                                                                                                        | The BWA penalty for a mismatch.                                                                                                                                                                                       |
| `--call_val`         | `50`                                                                                                                          | The minimum phred-scaled confidence threshold at which variants should be called.                                                                                                                                     |
| `--ploidy_val`       | `"-ploidy 2"`                                                                                                                 | Sample ploidy                                                                                                                                                                                                         |
| `--dbSNP`            | `'/projects/omics_share/mouse/GRCm38/genome/annotation/snps_indels/GCA_000001635.6_current_ids.vcf.gz'`                                             | The dbSNP database contains known single nucleotide polymorphisms, and is used in the annotation of known variants. Points to human dbSNP when `--gen_org human`. JAX users should not change this parameter.                                                                                                  |
| `--gen_ver`          | `"GRCm38.99"`                                                                                                                 | snpEff genome version. Sets to 'hg38' when `--gen_org human`                                                                                                                                                          |
| `--snpEff_config`    | `"/projects/omics_share/mouse/GRCm38/genome/indices/snpEff_5_1/snpEff.config"`                                                | The configuration file used while running snpEff, points to human snpEff file when `--gen_org human`. JAX users should not change this parameter.                                                                     |
| `--gold_std_indels`  | `'/projects/omics_share/human/GRCh38/genome/annotation/snps_indels/Mills_and_1000G_gold_standard.indels.hg38.vcf.gz’`         | Human Only - Used in GATK BaseRecalibrator. JAX users should not change this parameter.                                                                                                                               |
| `--phase1_1000G`     | `'/projects/omics_share/human/GRCh38/genome/annotation/snps_indels/1000G_phase1.snps.high_confidence.hg38.vcf.gz'`            | Human Only - Used in GATK BaseRecalibrator. JAX users should not change this parameter.                                                                                                                               |
| `--dbNSFP`           | `'/projects/omics_share/human/GRCh38/genome/annotation/function/dbNSFP4.2a.gatk_formatted.txt.gz'`                            | Human Only - Used in variant annotation.                                                                                                                                                                              |
| `--cosmic`           | `'/projects/omics_share/human/GRCh38/genome/annotation/function/COSMICv95_Coding_Noncoding.gatk_formatted.vcf'`               | Human Only - Used in variant annotation.                                                                                                                                                                              |

There are additional parameters that point to required scripts for processing data and computing metrics, which should not be changed.  
`--filter_trim` = `"${projectDir}/bin/shared/filter_trim.py"`  
`--read_group_pyfile` = `"${projectDir}/bin/shared/read_group_from_fastq.py"`  
`--stats_agg` = `"${projectDir}/bin/wes/aggregate_stats_wes.py"`  
`--cosmic_annot` = `"${projectDir}/bin/shared/Cosmic_Annotation_hg38.pl"`  


# Pipeline Default Outputs 

**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run. 

| Naming Convention                              | Description                                                                                                                      |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `wes_report.html`                              | Nextflow autogenerated report                                                                                                    |
| `trace.txt`                                    | Nextflow trace of processes                                                                                                      |
| `*/*_GATKannotated.vcf`                        | (mouse only) From GATK_VARIANTANNOTATOR                                                                                          |
| `*/*_snpeff.html`                              | From SNPEFF                                                                                                                      |
| `*/*_snpeff.vcf`                               | From SNPEFF                                                                                                                      |
| `*/*_snpsift.txt`                              | Extracted fields from SNPSIFT_EXTRACTFIELDS                                                                                      |
| `*/*_variantfiltration_snp_indel_filtered.vcf` | Filtered variants from GATK_VARIANTFILTRATION                                                                                    |
| `*/*_variants_raw.vcf`                         | Haplotypes from GATK_HAPLOTYPECALLER                                                                                             |
| `*/stats/*_CoverageMetrics.txt`                | Coverage metrics from PICARD_COLLECTHSMETRICS                                                                                    |
| `*/stats/*_dup_metrics.txt`                    | Duplicate metrics from PICARD_MARKDUPLICATES                                                                                     |
| `*/stats/*.fastq.gz_stat`                      | Statistics output from quality trimming using QUALITY_STATS process                                                              |
| `*/stats/*_summary_stats.txt`                  | Concatenated stats from AGGREGATE_STATS. Includes stats from: QUALITY_STATISTICS, PICARD_COLLECTHSMETRICS, PICARD_MARKDUPLICATES |
| `*/*_GATKcombined.vcf`                         | (human only) INDEL and SNP merged vcf from GATK_MERGEVCF                                                                         |
| `*/*_SNP.vcf`                                  | (human only)                                                                                                                     |
| `*/*_INDEL.vcf`                                | (human only)                                                                                                                     |
| `*/*_selectedvariants_INDEL.vcf`               | (human only) selected variants from GATK_SELECTVARIANTS                                                                          |
| `*/*_selectedvariants_SNP.vcf`                 | (human only) selected variants from GATK_SELECTVARIANTS                                                                          |
| `*/*_snpeff_INDEL.vcf`                         | (human only) from SNPEFF_HUMAN                                                                                                   |
| `*/*_snpeff_SNP.vcf`                           | (human only) from SNPEFF_HUMAN                                                                                                   |
| `*/*_INDEL_filtered.vcf`                       | (human only) filtered INDEL vcf from GATK_VARIANTFILTRATION                                                                      |
| `*/*_SNP_filtered.vcf`                         | (human only) filtered SNP vcf from GATK_VARIANTFILTRATION                                                                        |
| `*/*_variants_raw.gvcf`                        | (human only) output from GATK_HAPLOTYPECALLER                                                                                    |
| `*/stats/*_recal_data.table`                   | (human only) recalibrated table for BQSR from GATK_BASERECALIBRATOR                                                              |


# Pipeline Options Outputs

These output will only be saved when `--keep_intermediate true` is specified. 

| Naming Convention            | Description (`--keep_intermediate true`)      |
| ---------------------------- | --------------------------------------------- |
| `*/*_read_group.txt`         | Read groups for fastq files from READ\_GROUPS |
| `*/*.sam`                    | Sam alignment file from BWA\_MEM              |
| `*/bam/*_sortsam.bam`        | Sorted bam from PICARD\_SORTSAM               |
| `*/bam/*_realigned_BQSR.bam` | (human only) output from GATK\_APPLYBQSR      |