# Generate RNA-Seq Index Pipeline Documentation

## Generate RNA-Seq Index Pipeline (`--workflow generate_rnaseq_index`)

    •	Optional Step 0: Generate custom transcriptome (if provided `--custom_gene_fasta`)
    •	Step 1: Generate Bowtie2 index set  
    •	Step 2: Generate STAR reference set for lengths 75, 100, 125, and 150  
    •	Step 3: Generate PICARD dict file
    •	Step 4: Generate RefFlat file
    •	Step 5: Generate Kalisto index  

## Index Generation

```mermaid
flowchart TB
    subgraph " "

    p1((Reference FASTA))
    p2((Reference GTF))
    end

    subgraph " "
    v9[RSEM_PREPAREREFERENCE_BOWTIE2]
    v11[RSEM_PREPAREREFERENCE_STAR]
    v14[PICARD_CREATESEQUENCEDICTIONARY]
    v15[GENERATE_RRNA_INTERVALS]
    v17[UCSC_GTFTOGENEPRED]
    v19[KALLISTO_INDEX]
    o3([Sequence Dictionary]):::output
    o4([rRNA Intervals]):::output
    o5([Bowtie2 Index Files]):::output
    o6([STAR Index Files]):::output
    o7([RefFlat File]):::output
    o8([Kalisto Index]):::output
    end

    p1 ---> v14
    p2 ---> v15
    v14 --> o3
    v15 --> o4

    p1 ---> v9
    p2 ---> v9
    p1 ---> v11
    p2 ---> v11
    v9 --> o5
    v11 --> o6

    p2 ---> v17
    v17 --> o7
    v9 --Transcripts--> v19
    v19 --> o8

    classDef output fill:#90aaff,stroke:#6c8eff,stroke-width:2px,color:#000000
```


## Index Generation with Custom FASTA via `--custom_gene_fasta`

```mermaid
flowchart TB
    subgraph " "
    p0((Custom FASTA))
    p1((Reference FASTA))
    p2((Reference GTF))
    end

    subgraph " "
    v1[MAKE_CUSTOM_TRANSCRIPTOME]
    v9[RSEM_PREPAREREFERENCE_BOWTIE2]
    v11[RSEM_PREPAREREFERENCE_STAR]
    v14[PICARD_CREATESEQUENCEDICTIONARY]
    v15[GENERATE_RRNA_INTERVALS]
    v17[UCSC_GTFTOGENEPRED]
    v19[KALLISTO_INDEX]
    o1([Custom FASTA]):::output
    o2([Custom GTF]):::output
    o3([Sequence Dictionary]):::output
    o4([rRNA Intervals]):::output
    o5([Bowtie2 Index Files]):::output
    o6([STAR Index Files]):::output
    o7([RefFlat File]):::output
    o8([Kalisto Index]):::output
    end

    p0 --> v1
    p1 --> v1
    p2 --> v1
    v1 --> o1
    v1 --> o2
    o1 ---> v14
    o2 ---> v15
    v14 --> o3
    v15 --> o4

    o1 ---> v9
    o2 ---> v9
    o1 ---> v11
    o2 ---> v11
    v9 --> o5
    v11 --> o6

    o2 ---> v17
    v17 --> o7
    v9 --Transcripts--> v19
    v19 --> o8

    classDef output fill:#90aaff,stroke:#6c8eff,stroke-width:2px,color:#000000
```


## Parameters for Generate RNASeq Index Pipeline  

* `--pubdir`  
  	* Default: `/<PATH>`  
	* Comment: The directory that the saved outputs will be stored.  

* `-w`  
	* Default: `/<PATH>`  
	* Comment: The directory that all intermediary files and nextflow processes utilize. This directory can become quite large. This should be a location on /fastscratch or other directory with ample storage.  

* `--ref_fa`  
	* Default: `/projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.toplevel.fa`  
	* Comment: The reference used in index generation. GRCm38 is default, GRCm39: `/projects/omics_share/mouse/GRCm39/genome/sequence/ensembl/v105/Mus_musculus.GRCm39.dna.primary_assembly.fa` and GRCh38 (human) `/projects/omics_share/human/GRCh38/genome/sequence/ensembl/v104/Homo_sapiens.GRCh38.dna.primary_assembly.fa` are also available.

* `--ref_gtf`  
	* Default: `/projects/omics_share/mouse/GRCm38/transcriptome/annotation/ensembl/v102/Mus_musculus.GRCm38.102.gtf`  
	* Comment: The reference used in index generation. GRCm38 is default, GRCm39: `/projects/omics_share/mouse/GRCm39/transcriptome/annotation/ensembl/v105/Mus_musculus.GRCm39.105.gtf` and GRCh38 (human) `/projects/omics_share/human/GRCh38/transcriptome/annotation/ensembl/v104/Homo_sapiens.GRCh38.104.gtf` are also available.

* `--custom_gene_fasta`  
	* Default: `null`  
	* Comment: The path to a fasta file with additonal transcript sequences to add to the index. Will be annotated based on the name provided in the sequnece name field. For example: ">New_Gene_42", where New_Gene_42 will be the name of the gene, transcript, and exon. 

* `--star_read_lengths`
    * Default: `'50, 75, 100, 125, 150'`
    * Comment: A comma delimited string of read lengths to be used in the `STAR` index generation step.

* `--ref_gff`  
	* Default: `null`  
	* Comment: Used in cases where no GTF is available. When specifiying GFF, set `--ref_gtf FALSE` (case sensitive) in the Nextflow command when using this param. The workflow first converts to GTF using AGAT_GFFTOGTF before continuing. 

* `--ref_gff3`  
	* Default: `null`  
	* Comment: Used in cases where no GTF is available. When specifiying GFF, set `--ref_gtf FALSE` (case sensitive) in the Nextflow command when using this param. The workflow first converts to GTF using AGAT_GFFTOGTF before continuing. 

* `--mgi`  
	* Default: `null`  
	* Comment: If specified, the MGI GTF (either provided or converted) is appended to include 'biotype' annotations. 

* `--annotation_source`  
	* Default: `ensembl`  
	* Comment: Source of transcriptome annotation. Used for internal run tracking or setting default parameters to "MGI" when `--mgi` is set to true. Options include "ensembl" and "MGI".

* `--ref_table`  
	* Default: `ensembl`  
	* Comment: A tab delimited file that provides a map between ensembl and MGI IDs. Format: Ensembl_ID Ensembl_Name Biotype MGI_ID. (e.g., ENSMUSG00000025907      Rb1cc1  biotype=protein_coding  MGI:1341850). Used when `--mgi` is set to true.


# Pipeline Default Outputs 

**NOTE:** `*` Represents a wild card that is a placeholder for values that will be filled by input file names and/or parameters when the pipeline is run. 

| Naming Convention                              | Description                                                                                                                      |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `trace/`                                       | Directory that contains a Nextflow trace file of processes used in run.
| `*report*.html`                                | Nextflow report of run metrics.
| `bowtie2/*`                                    | Directory that contains all Bowtie2 index files.
| `star/*`                                       | Directory that contains all STAR index files. 
| `kallisto_index/kallisto_index`                | Kallisto index file. Used with the RNAseq parameter `--strandedness_ref`.
| `custom_transcriptome/*`                       | (Optional) Directory containing custom FASTA and GTF files when `--custom_gene_fasta` is provided. 
| `*.refFlat.txt`                                | refFlat files used with RNAseq parameter `--ref_flat`
| `*.dict`                                       | Picard dict file used with RNAseq parameter `--picard_dict`
| `*.rRNA_intervals.list`                        | rRNA intervals file used with RNAseq parameter `--ribo_intervals`


# Using indicies with RNASeq Workflow

Following completion of the index generation, your custom files can be used with the RNASeq workflow by setting the following parameters: 

```
--rsem_ref_prefix <baseName of fasta file. either reference input or custom name>
--rsem_ref_files /${pubdir}/
--rsem_star_prefix <baseName of fasta file. either reference input or custom name>

--picard_dict /${pubdir}/*.dict
--ref_flat /${pubdir}/*.refFlat.txt'
--ribo_intervals /${pubdir}/*.rRNA.interval_list'

--strandedness_ref /${pubdir}/kallisto_index/kallisto_index
--strandedness_gtf <either original reference GTF or custom GTF output from workflow>
```

Note that the `${pubdir}` statment corresponds to the output location from the generate rnaseq index `-pubdir`