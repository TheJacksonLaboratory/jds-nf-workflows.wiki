# ATAC Sequencing (ATAC) Documentation

## Reduced Representation Bisulfite Sequencing Pipeline (--workflow atac)

•	Step 1: Trim FASTQ reads   
•	Step 2: FASTQC quality statistics    
•	Step 3: Align to reference    
•	Step 4: Sort alignments    
•	Step 5: Filter duplicate reads from alignments    
•	Step 6: Calculate mitochondrial percentage and remove MT reads.    
•	Step 7: Filter non-unique and include only 'properly mapped reads' alignments    
•	Step 8: Run deeptools alignmentSieve to offset reads by +4 bp on + strand, and −5 bp on the – strand. Tn5 transposase has been shown to bind as a dimer and insert two adaptors separated by 9 bp.    
•	Step 9: Re-sort shifted bam    

Mouse - NON-B6 Strains: 
•	Step 10: Liftover mapped read coordinates using chain file. Sort bam by coordinates, and remove reads that failed to liftover. Sort and Re-index lifted BAM.   

Mouse - B6 Strains:   

•	Step 10: Index BAM file  

Human:  
•	Step 10: Index BAM file  

•	Step 11: Peak calling with MACS2   
•	Step 12: Calculate fraction of reads in peak, peak depths, and final QC metrics.   

## Parameters for RRBS Pipeline  

| Parameter                 | Default                                                                            | Description                                                                                                                                                                                                           |
| ---------------------     | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--sample_folder`         | `/<PATH>`                                                                          | The path to the folder that contains all the samples to be run by the pipeline. The files in this path can also be symbolic links.
| `--extension`             | `.fastq.gz`                                                                        | The expected extension for the input read files.
| `--pattern`               | `"*_R{1,2}*"`                                                                      | The expected R1 / R2 matching pattern. The default value will match reads with names like this `READ_NAME_R1_MoreText.fastq.gz` or `READ_NAME_R1.fastq.gz`
| `--read_type`             | `PE`                                                                               | Options: `PE` and `SE`. Default: `PE`. Type of reads: paired end (PE) or single end (SE).
| `--concat_lanes`          | `false`                                                                            | Options: `false` and `true`. Default: `false`. If this boolean is specific, FASTQ files will be concatenated by sample. Used in cases where samples are divided across individual sequencing lanes.
| `--gen_org`               | `mouse`                                                                            | Options: `mouse` and `human`.
| `--effective_genome_size` | `2652783500`                                                                       | The length of the “mappable” genome. Mouse only - Please see : 'https://deeptools.readthedocs.io/en/develop/content/feature/effectiveGenomeSize.html'.
| `--chain`                 | `null`                                                                             | Mouse Reference Strain chain file. Needed for final liftover to GRCm38 when running non-B6 samples. See RShiny App (https://rshiny.jax.org/omics_share/) for available values. 
| `--bowtie2Index`          | `'/projects/omics_share/mouse/GRCm38/genome/indices/ensembl/v102/bowtie2/Mus_musculus.GRCm38.dna.primary_assembly.fa'` | Pre-compiled Bowtie2 index file. Default is GRCm38 for mouse and GRCh38 for human. If using pseudo-reference, set appropriate chain file for final result liftover. See RShiny App (https://rshiny.jax.org/omics_share/) for available indicies.
| `--bowtieVSensitive`      | `true`                                                                             | Options: `true` and `false`. Default: `true`. When `true`, use `very-sensitive` Bowtie2 alignment setting.
| `--bowtieMaxInsert`       | `1000`                                                                             | The maximum fragment length for valid paired-end alignments.
| `--cutadaptMinLength`     | `20`                                                                               | The minimum length to discard processed reads.
| `--cutadaptQualCutoff`    | `20`                                                                               | The quality cutoff used to trim low-quality ends from reads.
| `--cutadaptAdapterR1`     | `'CTGTCTCTTATACACATCTCCGAGCCCACGAGAC'`                                             | Specification of a 3’ adapter or a linked adapter. Default value is Illumina based adapter. 
| `--cutadaptAdapterR2`     | `'CTGTCTCTTATACACATCTGACGCTGCCGACGA'`                                              | Specification of a 5’ adapter or a linked adapter.
| `--tmpdir`                | `'/fastscratch/${USER}'`                                                           | Temporary directory to store intermediate files generated outside of the standard Nextflow cache location.


# Pipeline Default Outputs 

**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run. 

| Naming Convention                              | Description                                                                                                                      |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `atac_report.html`        | Nextflow autogenerated report. 
| `trace.txt`               | Nextflow trace of processes.
| `*.bigwig`                | ATAC Peaks in BigWig format.
| `*countMatrix.mm10.bed`   | Mouse only, the ATAC peak count matrix in true BED format, in GRCm38 (mm10) coordinates.
| `*countMatrix.txt`        | Mouse: Count matrix in `featureCounts` output format, in GRCm38 (mm10) coordinates. Human: Count matrix in `featureCounts` output format, in GRCh38 (hg38) coordinates. 
| `*narrowPeak`             | Narrow Peak file from MACS2. See http://genome.ucsc.edu/FAQ/FAQformat.html#format12 for formatting. 
| `*summits.bed`            | Summits file from MACS2. A BED file which contains the peak summits locations for every peak. The 5th column in this file is the same as what is in the narrowPeak file.
| `summary_QC_metrics.txt`  | A summary of QC metrics. 
| `bam`                     | Directory containing alignments pre- and post-read shift. 
| `stats`                   | Directory containing all individual stats files output by the pipeline. 
