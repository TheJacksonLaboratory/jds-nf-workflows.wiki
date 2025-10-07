# Whole Genome Sequencing (WGS) Long Read Pipeline Documentation

## Whole Genome Sequencing Long Read Pipeline (`--workflow wgs_long_read`)

```         
•   Step 1: FastP-long read and adapter trimming
•   Step 2: PBMM2 Call Alignment
•   Step 3: Samtools Stats and Mosdepth
•   Step 4: Create Chromosome Channel
•   Step 5: Google DeepVariant on Each Chromosome
•   Step 6: Merge VCFs and GVCFs
•   Step 7: Merge VCFs and GVCFs
```

If Mouse:

```         
•   Step 8: SnpEff and dbSNP  
•   Step 9: SnpSift Extract Fields
```

If Human:

```         
•   Step 8: Cosmic Annotation SNP 
•   Step 9: SnpEff and DBNSFP  
•   Step 10: SnpSift Extract Fields
```

Both Mouse and Human:

```         
• Step 11: Call SVs with PBSV and Sniffles2
• Step 12: Collapse SVs into BEDPE format
• Step 13: Annotate SV calls from various databases
• Step 14: Aggregate Stats
• Step 15: MultiQC report generation
```

**Note:**
- PacBio long read data uses a single input FASTQ per sample; paired-end and lane concepts do not apply.

- For `other` genomes, dbSNP and annotation steps are skipped.

## WGS Long Read Flowchart

``` mermaid
flowchart TB

    p1((Sample))
    p2[FASTP_LONG]
    p3[PBMM2_CALL]
    p4[SAMTOOLS_MERGE]
    p5[SAMTOOLS_INDEX]
    p6[SAMTOOLS_STATS]
    p7[MOSDEPTH]
    p8[DEEPVARIANT]
    p9[BCFTOOLS_MERGEDEEPVAR]
    p10[SNPSIFT_ANNOTATE_DBSNP]

    note1((Human?))
    note2((Mouse?))

    p10 --> note1
    p10 --> note2
    note1 --> p11
    note2 --> p16

    subgraph " "
    
    p11[SNPSIFT_ANNOTATE_COSMIC]
    p12[SNPEFF]
    p13[SNPSIFT_DBNSFP]

    p11 --> p12
    p12 --> p13

    end


    subgraph " "

    p16[SNPEFF]
    
    end


    p14[SNPEFF_ONEPERLINE]
    p15[SNPSIFT_EXTRACTFIELDS]
    p17[PBSV_DISCOVER]
    p18[PBSV_CALL]
    p19[SNIFFLES]
    p20[SV_MERGE]
    p21[ANNOTATE_SV]
    p22[ANNOTATE_GENES_SV]
    p23[MULTIQC]

    p1 --> p2
    p2 --> p3
    p3 --> p4
    p4 --> p5
    p5 --> p6
    p5 --> p7


    p5 --> p8
    p8 --> p9
    p9 --> p10

    p13 --> p14
    p14 --> p15
    p16 --> p14

    p5 --> p17
    p5 --> p19

    p17 --> p18
    p18 --> p20
    p19 --> p20
    p20 --> p21
    p21 --> p22
    p6 --> p23
    p7 --> p23
    


classDef output fill:#90aaff,stroke:#6c8eff,stroke-width:2px,color:#000000
```

## Parameters for WGS Long Read Pipeline

-   `--pubdir`
    -   Default: `/<PATH>`
    -   Comment: Directory where the saved outputs will be stored.
-   `--cacheDir`
    -   Default: `/projects/omics_share/meta/containers`
    -   Comment: Directory containing cached Singularity containers.
-   `-w`
    -   Default: `/<PATH>`
    -   Comment: Directory for all intermediary files and Nextflow processes. This can become large; use a location with ample storage (e.g., `/flashscratch`).
-   `--csv_input`
    -   Default: `null`
    -   Comment: CSV manifest file with header: `sampleID,fastq_1`.
-   `--merge_inds`
    -   Default: `false`
    -   Comment: Merge BAMs to the `ind` level prior to calling (e.g., `Ind_42` from multiple samples).
-   `--data_type`
    -   Default: `'pacbio'`
    -   Comment: This should not be changed. This is provided for eventual expansion to ONT data. 
-   `--pbmode`
    -   Default: `CCS`
    -   Comment: PacBio mode. Options: `CCS` or `CLR`.
-   `--run_gvcf`
    -   Default: `false`
    -   Comment: If `true`, GVCF output will be generated.
-   `--gen_org`
    -   Default: `mouse`
    -   Comment: Genome organism. Options: `mouse`, `human`, `other`.
-   `--genome_build`
    -   Default: `'GRCm38'`
    -   Comment: Mouse-specific. Options: `GRCm38`, `GRCm39`. For human, defaults to `GRCh38`.
-   `--ref_fa`
    -   Mouse: `/projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.toplevel.fa`
    -   Human: `/projects/omics_share/human/GRCh38/genome/sequence/gatk/Homo_sapiens_assembly38.fasta`
    -   Comment: Reference FASTA for alignment and downstream analysis.
-   `--chrom_contigs`
    -   Mouse: `/projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.toplevel.primaryChr.contig_list`
    -   Human: `/projects/omics_share/human/GRCh38/genome/sequence/gatk/Homo_sapiens_assembly38.primaryChr.contig_list`
    -   Comment: List of chromosomes/contigs in the reference. Used for chromosome-scattered variant calling.
-   `--quality_phred`
    -   Default: `15`
    -   Comment: Minimum base quality (Phred score) required. Default: Q15.
-   `--unqualified_perc`
    -   Default: `40`
    -   Comment: Maximum percent of unqualified bases allowed (0–100). Default: 40%.
-   `--deepvariant`
    -   Default: `true`
    -   Comment: Workflow currently only supports DeepVariant. Must be `true`.
-   `--deepvariant_model_type`
    -   Default: `PACBIO`
    -   Comment: DeepVariant model type parameter. Currently only PACBIO is supported. This is provided for eventual expansion to ONT data.
-   `--minimap2_index`
    -   Default: `/<PATH>`
    -   Comment: Minimap2 index for reference genome.
-   `--dbSNP`
    -   Mouse: `/projects/omics_share/mouse/GRCm38/genome/annotation/snps_indels/GCA_000001635.6_current_ids.vcf.gz`
    -   Human: `/projects/omics_share/human/GRCh38/genome/annotation/snps_indels/dbsnp_151.vcf.gz`
    -   Comment: dbSNP database for known SNP annotation.
-   `--dbSNP_index`
    -   Default: `/<PATH>`
    -   Comment: Index file for dbSNP VCF.
-   `--gen_ver`
    -   Mouse: `GRCm38.99`
    -   Human: `hg38`
    -   Comment: snpEff genome version.
-   `--snpEff_config`
    -   Mouse: `/projects/omics_share/mouse/GRCm38/genome/indices/snpEff_5_1/snpEff.config`
    -   Human: `/projects/omics_share/human/GRCh38/genome/indices/snpEff_5_1/snpEff.config`
    -   Comment: snpEff configuration file.
-   `--gold_std_indels`
    -   Default: `/projects/omics_share/human/GRCh38/genome/annotation/snps_indels/Mills_and_1000G_gold_standard.indels.hg38.vcf.gz`
    -   Comment: Human only. Used in GATK BaseRecalibrator.
-   `--phase1_1000G`
    -   Default: `/projects/omics_share/human/GRCh38/genome/annotation/snps_indels/1000G_phase1.snps.high_confidence.hg38.vcf.gz`
    -   Comment: Human only. Used in GATK BaseRecalibrator.
-   `--dbNSFP`
    -   Default: `/projects/omics_share/human/GRCh38/genome/annotation/function/dbNSFP4.2a.gatk_formatted.txt.gz`
    -   Comment: Human only. Used in variant annotation.
-   `--cosmic`
    -   Default: `/projects/omics_share/human/GRCh38/genome/annotation/function/COSMICv95_Coding_Noncoding.gatk_formatted.vcf`
    -   Comment: Human only. Used in variant annotation.
-   `--tandem_repeats`
    -   Default: `/<PATH>`
    -   Comment: BED file of centromere/telomere coordinates to exclude from alignment.
-   `--pbsv_tandem`
    -   Default: `null`
    -   Comment: Optional tandem repeat annotation BED file for PBSV SV calling.
-   `--min_sv_length`
    -   Default: `<INT>`
    -   Comment: Minimum SV length to report.
-   `--sv_slop`
    -   Default: `<INT>`
    -   Comment: Number of bases to extend SV breakpoints for merging.
-   `--sizemargin`
    -   Default: `0.8`
    -   Comment: Error margin for SV size matching.
-   `--known_del`
    -   Default: `/<PATH>`
    -   Comment: BED file of known deletions for SV annotation.
-   `--known_ins`
    -   Default: `/<PATH>`
    -   Comment: BED file of known insertions for SV annotation.
-   `--known_inv`
    -   Default: `/<PATH>`
    -   Comment: BED file of known inversions for SV annotation.
-   `--exclude_regions`
    -   Default: `/<PATH>`
    -   Comment: BED file of regions to exclude from SV calling.
-   `--ensemblUniqueBed`
    -   Default: `/<PATH>`
    -   Comment: BED file of unique Ensembl genes for SV annotation.
-   `--gap`
    -   Default: `/<PATH>`
    -   Comment: BED file with gap genomic regions for SV annotation.
-   `--dgvBedpe`
    -   Default: `/<PATH>`
    -   Comment: Database of Genomic Variants BEDPE file for SV annotation.
-   `--thousandGVcf`
    -   Default: `/<PATH>`
    -   Comment: 1000 Genomes SV VCF for SV annotation.
-   `--svPon`
    -   Default: `/<PATH>`
    -   Comment: SV Panel of Normals BEDPE for SV annotation.
-   `--cosmicBedPe`
    -   Default: `/<PATH>`
    -   Comment: COSMIC SV BEDPE for SV annotation.


| Naming Convention                                         | Description                                                                                                       |
| ----------------------------------                        | --------------------------------------                                                                            |
| `wgs_long_read_report_*.html`                             | Nextflow autogenerated report                                                                                     |
| `multiqc`                                                 | MultiQC report summarizing quality metrics across samples in the analysis run.                                    |
| `*/bam/*.bam`                                             | Final BAM alignment file                                                                                          |
| `*/bam/*.bai`                                             | Final BAM index file                                                                                              |
| `*/*_sorted_deepvariant.vcf.gz`                           | VCF output from Google DeepVariant                                                                                |
| `*/*_sorted_deepvariant.gvcf.gz`                          | GVCF output from Google DeepVariant. When run_gvcf = true.                                                        |
| `*/*SNP_INDEL_filtered_unannotated_final.vcf`             | Final VCF file, with filtered unannotated INDEL and SNP calls                                                     |
| `*/*_deepvariant_snpeff.vcf`                              | Final VCF file, with filtered SNPeff annotated INDEL and SNP calls (Mouse and Human only). See SNPEff notes below |
| `*/*_snpsift_finalTable.txt`                              | Extracted fields from final VCF, in tabular format. From SNPSIFT_EXTRACTFIELDS. (Mouse and Human only)            |
| `*/*/merged_sv/*mergedCall.MDLS.bedpe`                    | Unannotated merged SV calls in .bedpe format                                                                      |
| `*/*/merged_sv/*mergedCall.MDLS.supplemental.bedpe`       | Unannotated merged SV calls in .bedpe format with supplemental information                                        |
| `*/*/merged_sv/*MDLS_sv_annotated_genes.bede`             | Annotated merged SV calls in .bed format                                                                          |
| `*/*/merged_sv/*MDLS_sv_annotated_genes_supplemental.bed` | Annotated merged SV calls in .bed format with supplemental information                                            |
| `*/*/unmerged_calls/*.pbsv_calls.vcf`                     | Raw SV calls from pbsv                                                                                            |
| `*/*/unmerged_calls/*.sniffles_sorted_prefix.vcf`         | Raw SV calls from Sniffles2                                                                                       |
| `*/*/samtools/*`                                          | Coverage and alignment statistics from samtools stats and mosdepth                                                |

## CSV Input Sample Sheet

```         
sampleID,fastq_1,sex,ind
foo,/path/to/sample/sample.fastq.gz,F,foo
```

When `--merge_inds` is specified, the first three samples would be merged into 'Ind_A' prior to calling.

```         
sampleID,fastq_1,sex,ind
sample_42,/path/to/sample/sample42.fastq.gz,F,foo
sample_101,/path/to/sample/sample101.fastq.gz,F,foo
Sample_10191,/path/to/sample/sample10191.fastq.gz,F,foo
```
