# Pipeline Documentation: Genotype and CNV Analysis Workflow

**NOTE:** for the IDAT files, we will somehow need to connect each file with a sampleID for the tuple. 

## CNV Pipeline (--workflow cnv)
•   Step 1: Takes in a CSV and parse the file to verify sampleID, idat_red, and idat_green fields, checks valid gender values.
•   Step 2: IAAP CLI converts the IDAT files to gtc format 
•   Step 3 : Takes in GTC files, processes them through a series of BCFtools commands to convert them into a sorted,    normalized, and indexed VCF file.
•   Step 4: Extracts BAF and LRR values from a BCF file, formats the values, and outputs them into separate files 'bcftools_convert.BAF' and 'bcftools_convert.LRR'
•   Step 5: This Module uses the ASCAT package to analyze BAF and LRR data for identifying CNVs
•   Step 6: This module annotates CNV segments with gene information and produces visualizations.   

## CNV Flowchart

flowchart TD
    idat((IDAT Files))
    iaap[IAAP_CLI]
    bcftools_gtc2vcf[BCFTOOLS_GTC2VCF]
    bcftools_query[BCFTOOLS_QUERY_ASCAT]
    ascat[ASCAT]
    ascat_annot[ASCAT_ANNOTATION]

    o1([GTC Format Files]):::output
    o2([bcftools_convert.tsv]):::output
    o3([bcftools_convert.bcf]):::output
    o4([bcftools_convert.bcf.csi]):::output
    o5([bcftools_convert.vcf]):::output
    o6([bcftools_convert.BAF]):::output
    o7([bcftools_convert.LRR]):::output
    o8([*.txt, *.pdf, ...others]):::output
    o9([$sampleID.segments_raw.extend.txt, others]):::output

    idat --> iaap
    iaap --> o1
    o1 --> bcftools_gtc2vcf
    bcftools_gtc2vcf --> o2
    bcftools_gtc2vcf --> o3
    bcftools_gtc2vcf --> o4
    bcftools_gtc2vcf --> o5
    o3 --> bcftools_query
    bcftools_query --> o6
    bcftools_query --> o7
    o6 --> ascat
    o7 --> ascat
    ascat --> o8
    o8 --> ascat_annot
    ascat_annot --> o9

classDef output fill:#90aaff,stroke:#6c8eff,stroke-width:2px,color:#000000

