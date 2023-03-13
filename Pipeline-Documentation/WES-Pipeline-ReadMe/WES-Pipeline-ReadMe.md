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

## Parameters for WES Pipeline  

| Parameter            | Default                                                                                                                       | Description                                                                                                                                                                                                           |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--sample_folder`    | `/<PATH>`                                                                                                                     | The path to the folder that contains all the samples to be run by the pipeline. The files in this path can also be symbolic links.                                                                                    |
| `--extension`        | `.fastq.gz`                                                                                                                   | The expected extension for the input read files.                                                                                                                                                                      |
| `--pattern`          | `"*_R{1,2}*"`                                                                                                                 | The expected R1 / R2 matching pattern. The default value will match reads with names like this `READ_NAME_R1_MoreText.fastq.gz` or `READ_NAME_R1.fastq.gz`                                                            |
| `--read_type`        | `PE`                                                                                                                          | Options: `PE` and `SE`. Default: `PE`. Type of reads: paired end (PE) or single end (SE).                                                                                                                             |
| `--concat_lanes`     | `false`                                                                                                                       | Options: `false` and `true`. Default: `false`. If this boolean is specific, FASTQ files will be concatenated by sample. Used in cases where samples are divided across individual sequencing lanes.                   |
| `--gen_org`          | `mouse`                                                                                                                       | Options: `mouse` and `human`.                                                                                                                                                                                         |
| `--ref_fa`           | `'/projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.toplevel.fa'`                       | The reference fasta to be used throughout the process for alignment as well as any downstream analysis, points to human reference when `--gen_org human`. JAX users should not change this parameter.                 |
| `--ref_fa_indices`   | `'/projects/omics_share/mouse/GRCm38/genome/indices/ensembl/v102/bwa/Mus_musculus.GRCm38.dna.toplevel.fa'`                    | Pre-compiled BWA index files, points to human reference when `--gen_org human`. JAX users should not change this parameter.                                                                                           |
| `--min_pct_hq_reads` | `0.0`                                                                                                                         | The minimum percent of high-quality reads passing when trimming the fastq files.                                                                                                                                      |
| `--target_gatk`      | `'/projects/omics_share/mouse/GRCm38/supporting_files/mm10Exome_v4_12-19.1.mm10.baits_and_targets.bare.bed'`                  | A bed file with WES target intervals as defined in the capture array used in the data, points to human bed file when `--gen_org human`. NOTE: This file MUST reflect the capture array used to generate your data.    |
| `--target_picard`    | `'/projects/omics_share/mouse/GRCm38/supporting_files/mm10Exome_v4_12-19.1.mm10.baits_and_targets.bare.picard.interval_list'` | A GATK interval file covering WES target intervals. Used in calculating coverage metrics. NOTE: This file MUST reflect the capture array used to generate your data.                                                  |
| `--bait_picard`      | `'/projects/omics_share/mouse/GRCm38/supporting_files/mm10Exome_v4_12-19.1.mm10.baits_and_targets.bare.picard.interval_list'` | A GATK interval file covering WES target intervals. Used in calculating coverage metrics. This file can be the same as the interval file,  NOTE: This file MUST reflect the capture array used to generate your data. |
| `--mismatch_penalty` | `-B 8`                                                                                                                        | The BWA penalty for a mismatch.                                                                                                                                                                                       |
| `--call_val`         | `50`                                                                                                                          | The minimum phred-scaled confidence threshold at which variants should be called.                                                                                                                                     |
| `--ploidy_val`       | `"-ploidy 2"`                                                                                                                 | Sample ploidy                                                                                                                                                                                                         |
| `--dbSNP`            | `'/projects/omics_share/mouse/GRCm38/genome/annotation/snps_indels/GCA_000001635.6_current_ids.vcf.gz'`                       | The dbSNP database contains known single nucleotide polymorphisms, and is used in the annotation of known variants. Points to human dbSNP when `--gen_org human`. JAX users should not change this parameter.         |
| `--gen_ver`          | `"GRCm38.99"`                                                                                                                 | snpEff genome version. Sets to 'hg38' when `--gen_org human`                                                                                                                                                          |
| `--snpEff_config`    | `"/projects/omics_share/mouse/GRCm38/genome/indices/snpEff_5_1/snpEff.config"`                                                | The configuration file used while running snpEff, points to human snpEff file when `--gen_org human`. JAX users should not change this parameter.                                                                     |
| `--gold_std_indels`  | `'/projects/omics_share/human/GRCh38/genome/annotation/snps_indels/Mills_and_1000G_gold_standard.indels.hg38.vcf.gz’`         | Human Only - Used in GATK BaseRecalibrator. JAX users should not change this parameter.                                                                                                                               |
| `--phase1_1000G`     | `'/projects/omics_share/human/GRCh38/genome/annotation/snps_indels/1000G_phase1.snps.high_confidence.hg38.vcf.gz'`            | Human Only - Used in GATK BaseRecalibrator. JAX users should not change this parameter.                                                                                                                               |
| `--dbNSFP`           | `'/projects/omics_share/human/GRCh38/genome/annotation/function/dbNSFP4.2a.gatk_formatted.txt.gz'`                            | Human Only - Used in variant annotation.                                                                                                                                                                              |
| `--cosmic`           | `'/projects/omics_share/human/GRCh38/genome/annotation/function/COSMICv95_Coding_Noncoding.gatk_formatted.vcf'`               | Human Only - Used in variant annotation.                                                                                                                                                                              |


# Pipeline Default Outputs  

**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run. 

| Naming Convention                              | Description                                                                                                                      |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `wes_report.html`                              | Nextflow autogenerated report                                                                                                    |
| `trace.txt`                                    | Nextflow trace of processes                                                                                                      |
| `*/*_snpeff_dbNSFPanno.vcf`                    | From SNPEFF. The filtered VCF with dbNSFP annotations.                                                                           |
| `*/*_variantfiltration_snp_indel_filtered.vcf` | Filtered variants from GATK_VARIANTFILTRATION                                                                                    |
| `*/*_variants_raw.vcf`                         | Haplotypes from GATK_HAPLOTYPECALLER                                                                                             |
| `*/stats/*_CoverageMetrics.txt`                | Coverage metrics from PICARD_COLLECTHSMETRICS                                                                                    |
| `*/stats/*_dup_metrics.txt`                    | Duplicate metrics from PICARD_MARKDUPLICATES                                                                                     |
| `*/stats/*.fastq.gz_stat`                      | Statistics output from quality trimming using QUALITY_STATS process                                                              |
| `*/stats/*_summary_stats.txt`                  | Concatenated stats from AGGREGATE_STATS. Includes stats from: QUALITY_STATISTICS, PICARD_COLLECTHSMETRICS, PICARD_MARKDUPLICATES |
| `*/*_GATKannotated.vcf`                        | (mouse only) Final VCF file from GATK_VARIANTANNOTATOR. Includes SNPeff annotations.                                             |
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
| `*/*_GATKcombined.vcf`                         | (human only) Final VCF file, with filtered annotated INDEL and SNP calls                                                         |
| `*/*_snpsift_finalTable.txt`                   | (mouse and human) Extracted fields from final VCF, in tabular format. From SNPSIFT_EXTRACTFIELDS                                 |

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


# Pipeline Options Outputs

These output will only be saved when `--keep_intermediate true` is specified. 

| Naming Convention            | Description (`--keep_intermediate true`)      |
| ---------------------------- | --------------------------------------------- |
| `*/*_read_group.txt`         | Read groups for fastq files from READ\_GROUPS |
| `*/*.sam`                    | Sam alignment file from BWA\_MEM              |
| `*/bam/*_sortsam.bam`        | Sorted bam from PICARD\_SORTSAM               |
| `*/bam/*_realigned_BQSR.bam` | (human only) output from GATK\_APPLYBQSR      |