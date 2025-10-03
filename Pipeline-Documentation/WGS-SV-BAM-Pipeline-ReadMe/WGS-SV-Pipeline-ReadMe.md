# Whole Genome Structural Variant Calling From BAM (WGS_SV_BAM) Documentation

**NOTE:** For samples without existing alignment (i.e., raw fastq), the WGS workflow can be used for structural variant and copy number calling via: `--workflow wgs --run_mt_calling`. See the [WGS wiki](WGS-Pipeline-ReadMe) documentation for more details. 

## Whole Genome Structural Variant and Copy Number Calling From BAM Pipeline (`--workflow wgs_sv_bam`)   

    •	Step 1: Manta Calling and VCF header adjustment   
    •	Step 2: Delly Calling and VCF header adjustment  
    •	Step 3: Smoove (Lumpy) calling (Duphold applied) and VCF header adjustment  
    •	Step 4: Svaba calling and VCF header adjustmnent  
    •	Step 5: Duphold applied to Manta, Delly, and Svaba calls  
    •	Step 6: Duphold filter applied to Manta, Delly, Lumpy, and Svaba calls  
    •	Step 7: SV calls are merged. Merge is done sequentially in the following order: Manta, Delly, Lumpy, Svaba
    •	Step 8: Annotate SV with databases (species specific). Support and Supplemental files are generated. Supplemental only contain more supporitng information.
    •	Step 9: Annotated SV with gene information (species specific). Support and Supplemental files are generated. Supplemental only contain more supporitng information.
    •	Step 10: Annotated SV with CNV breakpoints. Support and Supplemental files are generated. Supplemental only contain more supporitng information.
    •	Step 11: Filter merged annotated SV callset to generate high confidence call set. Support and Supplemental files are generated. Supplemental only contain more supporitng information.

```mermaid
flowchart TB

    v0((Sample BAM))

    subgraph " "

    v2(["SMOOVE_CALL & DUPHOLD"])
    v3(["REHEAD_SORT_LUMPY"])

    v4(["MANTA_CALL"])
    v5(["REHEAD_SORT_MANTA"])

    v6(["SVABA"])
    v7(["SVABA_SV_UPDATE_DICTIONARY"])
    v8(["REHEAD_SORT_SVABA"])

    v9(["DELLY_CALL_GERMLINE"])
    v10(["REHEAD_SORT_DELLY"])
    
    v14(["DUPHOLD_DELLY"])
    v15(["DUPHOLD_MANTA"])
    v16(["DUPHOLD_SVABA"])

    v17(["BCFTOOLS_DUPHOLD_FILTER_DELLY"])
    v18(["BCFTOOLS_DUPHOLD_FILTER_MANTA"])
    v19(["BCFTOOLS_DUPHOLD_FILTER_LUMPY"])
    v20(["BCFTOOLS_DUPHOLD_FILTER_SVABA"])

    v21(["SV_MERGE"])
    
    v22(["ANNOTATE_SV"])
    v23(["ANNOTATE_GENES_SV"])
    v24(["ANNOTATE_SV_WITH_CNV"])
    v25(["FILTER_BEDPE"])

    v26(["ANNOTATE_SV_SUPPLEMENTAL"])
    v27(["ANNOTATE_GENES_SV_SUPPLEMENTAL"])   
    v28(["ANNOTATE_SV_WITH_CNV_SUPPLEMENTAL"])
    v29(["FILTER_BEDPE_SUPPLEMENTAL"])

    o1([SVABA Calls]):::output
    o2([Manta Calls]):::output
    o3([Smoove/Lumpy Calls]):::output
    o4([Delly Calls]):::output
    o6([Merged Calls]):::output
    o7([Annotated Calls]):::output
    o8([Annotated Calls<br>with Supp. Info]):::output
    o9([Annotated Calls<br>with CNV Intersection]):::output
    o10([Annotated Calls<br>with Supp. Info<br>and CNV Intersection]):::output
    o11([High confidence Calls]):::output
    o12([High Confidence Calls<br>with Supp. Info]):::output

    end

    subgraph " "

    v11(["DELLY_CNV_GERMLINE"])
    v12(["BCFTOOLS_QUERY_DELLY_CNV"])
    v13(["ANNOTATE_DELLY_CNV"])

    o5([Delly CNV Segments]):::output
    
    end

    v0 --> v2
    v2 ---> v3

    v0 --> v4
    v4 ---> v5

    v0 --> v6
    v6 --> v7
    v7 --> v8

    v0 --> v9
    v9 ---> v10

    v0 --> v11
    v11 -----> v12
    v12 ---> v13

    v5 --> v15
    v8 --> v16
    v10 --> v14

    v3 ---> v19
    v14 --> v20
    v15 --> v18
    v16 --> v17

    v17 --> v21
    v18 --> v21
    v19 --> v21
    v20 --> v21

    v21 --> v22
    v22 --> v23
    v13 ---> v24
    v23 --> v24
    v24 --> v25

    v21 --> v26
    v26 --> v27
    v13 ---> v28
    v27 --> v28
    v28 --> v29


    v17 --> o1
    v18 --> o2
    v19 --> o3
    v20 --> o4
    v21 --> o6
    v22 --> o7
    v26 --> o8
    v24 --> o9
    v28 --> o10
    v25 --> o11
    v29 --> o12
    v13 --> o5

    classDef output fill:#90aaff,stroke:#6c8eff,stroke-width:2px,color:#000000
```

**Note that SAMTOOLS_FADIX and connections to the reference `fai` were removed from the above mermaid plot for clarity.**


## Parameters for WGS SV BAM Pipeline
* `--min_sv_length`  
    * Default: `200`  
    * Comment: Minimum length of SVs to report.

* `--cnv_distance_limit`  
    * Default: `10000`  
    * Comment: Maximum distance allowed between SV and nearest CNV.

* `--sv_slop`  
    * Default: `500`  
    * Comment: Number of bases to extend SV breakpoints to merge.

* `--smoove_support`  
    * Default: `3`  
    * Comment: Minimum number of supporting reads for SV calling with smoove.

* `--exclude_regions`  
    * Default: `/<PATH>`  
    * Comment: BED file of regions to exclude from SV calling.

* `--callRegions`  
    * Default: `/<PATH>`  
    * Comment: BED file of regions to call SVs, used with MANTA.

* `--ref_fa_dict`  
    * Default: `/<PATH>`  
    * Comment: Reference fasta dictionary file for SV calling.

* `--delly_exclusion`  
    * Default: `/<PATH>`  
    * Comment: TSV file of regions to exclude for Delly SV calling.

* `--delly_mappability`  
    * Default: `/<PATH>`  
    * Comment: Mappability file for Delly SV calling.

* `--cnv_window`  
    * Default: `10000`  
    * Comment: Window size for CNV calling.

* `--cnv_min_size`  
    * Default: `10000`  
    * Comment: Minimum CNV size to report.

* `--combined_reference_set`  
    * Default: `/<PATH>`  
    * Comment: Reference fasta for Svaba (must be in same directory as BWA index).

* `--cytoband`  
    * Default: `/<PATH>`  
    * Comment: Cytoband annotation file for CNV annotation.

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


# Pipeline Default Outputs 

**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run. 

| Naming Convention                                                 | Description                                                                                                                                            |
| -------------------------------------------------------------     | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| unmerged_calls/*manta_sorted.vcf                                  | VCF containing raw Manta calls
| unmerged_calls/*delly_sv_sorted.vcf                               | VCF containing raw Delly calls
| unmerged_calls/*lumpy_sorted.vcf                                  | VCF containing Lummpy calls. Note that these calls are derived from Smoove, which is a wrapper around Lumpy. Smoove also applies Duphold.
| unmerged_calls/*svaba_sorted.vcf                                  | VCF containing raw Svaba calls
| duphold/*manta_duphold.vcf                                        | VCF containing Manta calls with Duphold annotations
| duphold/*manta_dupholdFiltered.vcf                                | VCF containing Manta calls filtered based on Duphold recommendations
| duphold/*delly_sv_dupholdFiltered.vcf                             | VCF containing Delly calls with Duphold annotations
| duphold/*delly_sv_duphold.vcf                                     | VCF containing Delly calls filtered based on Duphold recommendations
| duphold/*lumpy_dupholdFiltered.vcf                                | VCF containing Lumpy calls filtered based on Duphold recommendations. Duphold annotations are applied to `unmerged_calls/*lumpy_sorted.vcf`
| duphold/*svaba_duphold.vcf                                        | VCF containing Svaba calls with Duphold annotations
| duphold/*svaba_dupholdFiltered.vcf                                | VCF containing Svaba calls filtered based on Duphold recommendations
| cnv/*delly_cnv_segmentation.bed                                   | BED file containing CNV segements provided by Delly
| cnv/*cnv_annotated_final.bed                                      | BED file containing CNV segements provided by Delly, annotated with cytoband and associated gene information
| cnv/*cnv_annotated_supplemental.bed                               | BED file containing CNV segements provided by Delly, annotated with cytoband and associated gene information. Extended supp. info. provided
| merged_sv/*mergedCall.MDLS.bedpe                                  | BEDPE file containing the merged callset, and associated support information. Calls are merged sequentially, in order of: Manta, Delly, Lumpy, Svaba. 
| merged_sv/*mergedCall.MDLS.supplemental.bedpe                     | BEDPE file containing the merged callset, and extended support information. Calls are merged sequentially, in order of: Manta, Delly, Lumpy, Svaba. 
| merged_sv/*MDLS_sv_annotation_genes_cnv.bedpe                     | BEDPE file containing the merged callset, and associated support information. Calls are annotated with additional databases depending on species.
| merged_sv/*MDLS_sv_annotation_genes_cnv_supplemental.bedpe        | BEDPE file containing the merged callset, and extended support information. Calls are annotated with additional databases depending on species.
| merged_sv/*MDLS_sv_annotated_high_confidence.bedpe                | BEDPE file containing final high confidence variants, and associated support and annotation information. See note below.
| merged_sv/*MDLS_sv_annotated_high_confidence_supplemental.bedpe   | BEDPE file containing final high confidence variants, and extended support and annotation information. See note below.

**Note on "High Confidence" call set:** A structural variant call is considered "high confidence" if it is supported by 2+ variant callers **OR** 1+ variant caller with either SV breakpoint being adjacent to a CNV breakpoint. Adjacency between SV and CNV breakpoints is defined by the `--cnv_distance_limit` parameter.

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