# Whole Genome Sequencing (WGS) Long Read Pipeline Documentation

## Whole Genome Sequencing Long Read Pipeline (--workflow wgs_long_read)

    •	Step 1: FastP-long read and adapter trimming
    •	Step 2: PBMM2 Call Alignment
    •	Step 3: Samtools Stats and Mosdepth
    •	Step 4: Create Chromosome Channel
    •	Step 5: Google DeepVariant on Each Chromosome
    •	Step 6: Merge VCFs and GVCFs
    •	Step 7: Merge VCFs and GVCFs

If Mouse:   

    •	Step 8: SnpEff and dbSNP  
    •	Step 9: SnpSift Extract Fields

If Human:  

    •	Step 8: Cosmic Annotation SNP 
    •	Step 9: SnpEff and DBNSFP  
    •	Step 10: SnpSift Extract Fields

Both Mouse and Human:  
    •	Step 11: Call SVs with PBSV and Sniffles2
    •	Step 12: Collapse SVs into BEDPE format
    •	Step 13: Annotate SV calls from various databases
    •	Step 14: Aggregate Stats
    •	Step 15: MultiQC report generation 


**Note:**  
- PacBio long read data uses a single input FASTQ per sample; paired-end and lane concepts do not apply.
- For `other` genomes, dbSNP and annotation steps are skipped.


## WGS Long Read Flowchart

```mermaid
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
* `--pbmode`  
    * Default: `CCS`  
    * Comment: CCS or CLR

* `--min_sv_length`  
    * Default: `200`  
    * Comment: Minimum length of SVs to report.

* `--sv_slop`  
    * Default: `1000`  
    * Comment: Number of bases to extend SV breakpoints to merge.

* `--sizemargin`  
    * Default: `0.8`
    * Comment: Error margin in allowable size to prevent matching of SVs of different sizes.

* `--exclude_regions`  
    * Default: `/<PATH>`  
    * Comment: BED file of regions to exclude from SV calling.

* `--ref_fa_dict`  
    * Default: `/<PATH>`  
    * Comment: Reference fasta dictionary file for SV calling.

* `--combined_reference_set`  
    * Default: `/<PATH>`  
    * Comment: Reference fasta for Svaba (must be in same directory as BWA index).

* `--ensemblUniqueBed`  
    * Default: `/<PATH>`  
    * Comment: BED file of unique Ensembl genes for annotation.


### Additional Mouse-Specific Parameters

* `--known_del`  
    * Default: `/<PATH>`  
    * Comment: BED file of known deletions for annotation.

* `--known_ins`  
    * Default: `/<PATH>`  
    * Comment: BED file of known insertions for annotation.

* `--known_inv`  
    * Default: `/<PATH>`  
    * Comment: BED file of known inversions for annotation.


### Additional Human-Specific Parameters

* `--dgv`  
    * Default: `/<PATH>`  
    * Comment: Database of Genomic Variants annotation file for CNV annotation.

* `--thousandG`  
    * Default: `/<PATH>`  
    * Comment: 1000 Genomes CNV annotation file.

* `--cosmicUniqueBed`  
    * Default: `/<PATH>`  
    * Comment: COSMIC unique intervals for CNV annotation.

* `--ensemblUniqueBed`  
    * Default: `/<PATH>`  
    * Comment: Ensembl unique genes for CNV and SV annotation.

* `--gap`  
    * Default: `/<PATH>`  
    * Comment: Gap annotation file for SV annotation.

* `--dgvBedpe`  
    * Default: `/<PATH>`  
    * Comment: DGV BEDPE file for SV annotation.

* `--thousandGVcf`  
    * Default: `/<PATH>`  
    * Comment: 1000 Genomes SV VCF for SV annotation.

* `--svPon`  
    * Default: `/<PATH>`  
    * Comment: SV Panel of Normals BEDPE for SV annotation.

* `--cosmicBedPe`  
    * Default: `/<PATH>`  
    * Comment: COSMIC SV BEDPE for SV annotation.





## CSV Input Sample Sheet





## Pipeline Default Outputs


## Notes



