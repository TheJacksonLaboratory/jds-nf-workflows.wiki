# Whole Genome Sequencing (WGS) Documentation

Whole Genome Sequencing Pipeline (`--workflow wgs`)  
•	Step 1: Quality Statistics  
•	Step 2: Get Read Group Information  
•	Step 3: BWA-MEM Alignment  
•	Step 4: Picard SortSam and Mark Duplicates  
•	Step 5: GATK Realign Target Creator and Indel Realigner  

If Mouse:   
•	Step 6: Collect Alignment Summary Metrics  
•	Step 7: Create Chromosome Channel  
•	Step 8: GATK Haplotype Caller on Each Chromosome  
•	Step 9: Merge VCFs  

If Human:  
•	Step 6: Base Recalibrator and Apply BQSR  
•	Step 7: Create Chromosome Channel  
•	Step 8: GATK Haplotype Caller on Each Chromosome  
•	Step 9: Merge VCFs  

Both Mouse and Human:  
•	Step 10: GATK Select Variants SNP and INDEL (separately)  
•	Step 11: VCF Annotate SNP and INDEL  

If Mouse:  
•	Step 12: SnpEff   
•	Step 13: GATK Variant Annotator  
•	Step 14: SnpSift Extract Fields  

If Human:  
•	Step 12: Cosmic Annotation SNP and INDEL (separately)  
•	Step 13: SnpEff and DBNSFP (Cat to One/Line)  
•	Step 14: SnpSift Extract Fields  

Both Mouse and Human:  
•	Step 15: Aggregate Stats  


## Parameters for WGS Pipeline

| Parameter            | Default                                                                                                                       | Description                                                                                                                                                                                                                              |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--sample_folder`    | `/<PATH>`                                                                                                                     | The path to the folder that contains all the samples to be run by the pipeline. The files in this path can also be symbolic links.                                                                                                       |
| `--extension`        | `.fastq.gz`                                                                                                                   | The expected extension for the input read files.                                                                                                                                                                                         |
| `--pattern`          | `"*_R{1,2}*"`                                                                                                                 | The expected R1 / R2 matching pattern. The default value will match reads with names like this `READ_NAME_R1_MoreText.fastq.gz` or `READ_NAME_R1.fastq.gz`                                                                               |
| `--read_type`        | `PE`                                                                                                                          | Options: `PE` and `SE`. Default: `PE`. Type of reads: paired end (PE) or single end (SE).                                                                                                                                                |
| `--gen_org`          | `mouse`                                                                                                                       | Options: `mouse` and `human`.                                                                                                                                                                                                            |
| `--ref_fa`           | `'/projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.toplevel.fa'`                       | The reference fasta to be used throughout the process for alignment as well as any downstream analysis, points to human reference when `--gen_org human`. JAX users should not change this parameter.                                    |
| `--ref_fa_indices`   | `'/projects/omics_share/mouse/GRCm38/genome/indices/ensembl/v102/bwa/Mus_musculus.GRCm38.dna.toplevel.fa'`                                 | Pre-compiled BWA index files, points to human reference when `--gen_org human`. JAX users should not change this parameter.                                                                                                              |
| `--chrom_contigs`    | `'/projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.toplevel.contig_list'`              | A list of all chromosomes, unplaced, and unlocalized contigs present in the reference file, points to human reference when `--gen_org human`. Used to scatter variant calling by chromosome. JAX users should not change this parameter. |
| `--min_pct_hq_reads` | `0.0`                                                                                                                         | The minimum percent of high-quality reads passing when trimming the fastq files.                                                                                                                                                         |
| `--mismatch_penalty` | `-B 8`                                                                                                                        | The BWA penalty for a mismatch.                                                                                                                                                                                                          |
| `--call_val`         | `50`                                                                                                                          | The minimum phred-scaled confidence threshold at which variants should be called.                                                                                                                                                        |
| `--ploidy_val`       | `"-ploidy 2"`                                                                                                                 | Sample ploidy                                                                                                                                                                                                                            |
| `--dbSNP`            | `'/projects/omics_share/mouse/GRCm38/genome/annotation/snps_indels/GCA_000001635.6_current_ids.vcf.gz'`                                             | The dbSNP database contains known single nucleotide polymorphisms, and is used in the annotation of known variants. Points to human dbSNP when `--gen_org human`.                                                                                                                      |
| `--gen_ver`          | `"GRCm38.99"`                                                                                                                 | snpEff genome version. Sets to 'hg38' when `--gen_org human`                                                                                                                                                                             |
| `--snpEff_config`    | `"/projects/omics_share/mouse/GRCm38/genome/indices/snpEff_5_1/snpEff.config"`                                                | The configuration file used while running snpEff, points to human snpEff file when `--gen_org human`. JAX users should not change this parameter.                                                                                        |
| `--gold_std_indels`  | `'/projects/omics_share/human/GRCh38/genome/annotation/snps_indels/Mills_and_1000G_gold_standard.indels.hg38.vcf.gz’`         | Human Only - Used in GATK BaseRecalibrator. JAX users should not change this parameter.                                                                                                                                                  |
| `--phase1_1000G`     | `'/projects/omics_share/human/GRCh38/genome/annotation/snps_indels/1000G_phase1.snps.high_confidence.hg38.vcf.gz'`            | Human Only - Used in GATK BaseRecalibrator. JAX users should not change this parameter.                                                                                                                                                  |
| `--dbNSFP`           | `'/projects/omics_share/human/GRCh38/genome/annotation/function/dbNSFP4.2a.gatk_formatted.txt.gz'`                            | Human Only - Used in variant annotation.                                                                                                                                                                                                 |
| `--cosmic`           | `'/projects/omics_share/human/GRCh38/genome/annotation/function/COSMICv95_Coding_Noncoding.gatk_formatted.vcf'`               | Human Only - Used in variant annotation.                                                                                                                                                                                                 |

There are additional parameters that point to required scripts for processing data and computing metrics, which should not be changed.  
`--filter_trim` = `"${projectDir}/bin/shared/filter_trim.py"`  
`--read_group_pyfile` = `"${projectDir}/bin/shared/read_group_from_fastq.py"`  
`--stats_agg` = `"${projectDir}/bin/wes/aggregate_stats_wes.py"`  
`--cosmic_annot` = `"${projectDir}/bin/shared/Cosmic_Annotation_hg38.pl"`  

# Pipeline Default Outputs 

**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run. 

| Naming Convention                          | Description                                                                                                                                           |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `wgs_report.html`                          | Nextflow autogenerated report                                                                                                                         |
| `trace.txt`                                | Nextflow trace of processes                                                                                                                           |
| `*/*_GATKannotated.vcf`                    | From GATK_VARIANTANNOTATOR                                                                                                                            |
| `*/*_GATKcombined_raw.vcf`                 | (mouse only optional for human) from GATK_MERGEVCF_LIST                                                                                               |
| `*/*_selectedvariants_INDEL.vcf`           | Selected INDEL variants from GATK_SELECTVARIANTS                                                                                                      |
| `*/*_selectedvariants_SNP.vcf`             | Selected SNP variants from GATK_SELECTVARIANTS                                                                                                        |
| `*/*_snpeff.html`                          | From SNPEFF                                                                                                                                           |
| `*/*_snpeff.vcf`                           | From SNPEFF                                                                                                                                           |
| `*/*_snpsift.txt`                          | Extracted fields from SNPSIFT_EXTRACTFIELDS                                                                                                           |
| `*/*_variantfiltration_INDEL_filtered.vcf` | Filtered INDEL from GATK_VARIANTFILTRATION                                                                                                            |
| `*/*_variantfiltration_SNP_filtered.vcf`   | Filtered SNP from GATK_VARIANTFILTRATION                                                                                                              |
| `*/stats/*_AlignmentMetrics.txt`           | Alignment metrics from PICARD_COLLECTALIGNMENTSUMARYMETRICS                                                                                           |
| `*/stats/*_dup_metrics.txt`                | Duplicate metrics from PICARD_MARKDUPLICATES                                                                                                          |
| `*/stats/*.fastq.gz_stat`                  | Statistics output from quality trimming using QUALITY_STATS process                                                                                   |
| `*/stats/*_summary_stats.txt`              | Concatenated summary stats from AGGREGATE_STATS. Includes stats from: QUALITY_STATISTICS, PICARD_MARKDUPLICATES, PICARD_COLLECTALIGNMENTSUMARYMETRICS |
| `*/*_GATKcombined.vcf`                     | (human only) INDEL and SNP merged vcf from GATK_MERGEVCF                                                                                              |
| `*/*_INDEL.vcf`                            | (human only)                                                                                                                                          |
| `*/*_SNP.vcf`                              | (human only)                                                                                                                                          |
| `*/*_snpeff_INDEL.vcf`                     | (human only) from SNPEFF_HUMAN                                                                                                                        |
| `*/*_snpeff_SNP.vcf`                       | (human only) from SNPEFF_HUMAN                                                                                                                        |
| `*/stats/*_recal_data.table`               | (human only) (human only) recalibrated table for BQSR from GATK_BASERECALIBRATOR                                                                      |

# Pipeline Options Outputs

These output will only be saved when `--keep_intermediate true` is specified. 

| Naming Convention            | Description (`--keep_intermediate true`)            |
| ---------------------------- | --------------------------------------------------- |
| `*/*_read_group.txt`         | Read groups for fastq files from READ\_GROUPS       |
| `*/*.sam `                   | Sam alignment file from BWA\_MEM                    |
| `*/*.aligner.intervals`      | Aligner intervals from GATK\_REALIGNERTARGETCREATOR |
| `*/bam/*_sortsam.bam`        | Sorted bam from PICARD\_SORTSAM                     |
| `*/bam/*_realigned_BQSR.bam` | (human only) output from GATK\_APPLYBQSR            |