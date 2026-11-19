# Pipeline Documentation: 

Each pipeline functions based on a standardized framework, which was inspired by [NF-core, an open-source group developing Nextflow (NF) pipelines](https://nf-co.re/). The framework we have established allows a user to call any pipeline from this repository from a single script using with a restricted vocabulary of parameters.   

Currently Supported Workflows: 

<summary>Amplicon Sequencing</summary>

* [xGen Sample Identification `amplicon`](Fingerprint-Amplicon-Pipeline-ReadMe)  
* [Generic PCR/Target `amplicon_generic`](Generic-Amplicon-Pipeline-ReadMe)  

<summary>RNA Sequencing</summary>

* [RNA Sequencing `rnaseq`](RNA-Pipeline-ReadMe)  
* [Generate RNAseq Index `generate_rnaseq_index`](Generate-RNASeq-Index-Pipeline-ReadMe)  
* [Small-RNA Sequencing `smrnaseq`](SMRNA-Pipeline-ReadMe)  
* [RNA Fusion `rna_fusion`](RNA-Fusion-Pipeline-ReadMe)  

<summary>Whole Exome Sequencing</summary>

* [Whole Exome Sequencing `wes`](WES-Pipeline-ReadMe)  
* [Somatic Whole Exome Sequencing `somatic_wes`](Somatic-WES-Pipeline-ReadMe)  
* [Somatic Paired Tumor Whole Exome Sequencing `somatic_wes_pta`](Somatic-WES-PTA-Pipeline-ReadMe)  

<summary>Whole Genome Sequencing</summary>

* [Whole Genome Sequencing `wgs`](WGS-Pipeline-ReadMe)  
* [Whole Genome Long-Read Sequencing `wgs_long_read`](WGS-Long-Read-Pipeline-ReadMe)
* [Joint GVCF Calling `joint_gvcf_calling`](Joint-GVCF-Calling-Pipeline-ReadMe)  
* [Paired Tumor Analysis `pta`](PTA-Pipeline-ReadMe)  

<summary>Structural Variant and Copy Number Analysis</summary>

* [WGS SV and CNV from BAM `wgs_sv_bam`](MMRSVD-Germline-SV-Pipeline-ReadMe)  
* [MMRSVD Germline SV `germline_sv`](MMRSVD-Germline-SV-Pipeline-ReadMe)  
* [CNV Array `cnv_array`](CNV-Array-Pipeline-ReadMe)  

<summary>Specialized Sequencing Methods</summary>

* [Genetic Ancestry `ancestry`](Ancestry-Pipeline-ReadMe)  
* [Mitochondria Variant Calling `mitochondria_variant_calling`](Mitochondria-Variant-Calling-Pipeline-ReadMe)  
* [ATAC Sequencing `atac`](ATAC-Pipeline-ReadMe)  
* [ChIP Sequencing `chipseq`](ChIP-Pipeline-ReadMe)  
* [RRBS `rrbs`](RRBS-Pipeline-ReadMe)  

<summary>Genetic Diversity Analysis Suite</summary>

* [EMASE: `emase`](EMASE-Pipeline-ReadMe)  
* [GBRS: `gbrs`](GBRS-Pipeline-ReadMe)  
* [Generate Pseudoreference: `generate_pseudoreference`](Generate-Pseudoreference-Pipeline-ReadMe)  
* [Prepare EMASE Inputs: `prepare_emase`](Prepare-EMASE-Pipeline-ReadMe)  
* [Prepare DO GBRS Inputs: `prep_do_gbrs_inputs`](Prepare-DO-GBRS-Input-Pipeline-ReadMe)
* [Low-coverage WGS Haplotype Reconstruction: `lcwgs`](Low-Coverage-WGS-HR-ReadMe)
* [Haplotype Reconstruction: `haplotype_reconstruction`](Haplotype-Reconstruction-Pipeline-ReadMe)
* [QTL Mapping: `qtl_mapping`](QTL-Mapping-Pipeline-ReadMe)

<summary>Simulated Suite</summary>

* [Generate RNAseq SimReads: `generate_rnaseq_simreads`](Generate-RNASeq-SimReads-Pipeline-ReadMe)
* [Generate WES SimReads: `generate_wes_simreads`](Generate-WES-SimReads-Pipeline-ReadMe)
* [Generate WGS SimReads: `generate_wgs_simreads`](Generate-WGS-SimReads-Pipeline-ReadMe)

<summary>Support Workflows</summary>

* [BAM to FASTQ: `bam_to_fastq`](BAM-to-Fastq-Pipeline-ReadMe)  


# Quick Start for JAX Users

1)	Secure shell login to Sumner2:    
`ssh login.sumner2.jax.org`

2) Connect to a compute node:  
`srun -p compute -q batch -N 1 -n 1 --mem 2G -t 08:00:00 --pty bash` 
Note: This instance is only to obtain the pipelines and launch Slurm pipeline jobs. It is not for running pipelines, therefore the request time reservation is only 1 hour.

2)	Clone Repo (or Pull Updated Repo):   
`git clone https://github.com/TheJacksonLaboratory/jds-nf-workflows.git && cd jds-nf-workflows`  

3)	Start test data in rna pipeline:  

An example run script is provided in this repo:   
`sbatch run.sh` 

Where `run.sh` contains:   

```
#!/bin/bash

#SBATCH --job-name=CS_nextflow_example
#SBATCH -p compute
#SBATCH -q batch
#SBATCH -t 72:00:00
#SBATCH --mem=20G
#SBATCH --ntasks=1

cd $SLURM_SUBMIT_DIR

# LOAD NEXTFLOW
module use --append /projects/omics_share/meta/modules
module load nextflow/26.04.6 

# RUN TEST PIPELINE
nextflow main.nf \
-profile sumner2 \
--workflow rnaseq \
--gen_org mouse \
--sample_folder 'test/rna/mouse' \
--pubdir '/flashscratch/${USER}/outputDir' \
-w '/flashscratch/${USER}/outputDir/work'
```

**Notes:** 

1. By default the example `run.sh` script runs the rna workflow, using a provided set of 10,000 simulated paired end mouse RNA reads. To run a different pipeline, change the `--workflow` and `--sample_folder` parameters to the desired pipeline for testing.  

   * Supported options for workflow are list at the top of this page.  

   The inputs and parameters for these pipelines are outlined below. For analyses with real data, we recommend that you do not run pipelines from within the cloned git directory. Place the run script in an appropriate working directory, and modify the Nextflow command to contain the complete path of `main.nf` (i.e., `~/nextflow /home/USERNAME/main.nf <... Additional Options ...>`)

2. By default the example `run.sh` script uses `-profile sumner` this sets the pipeline to use HPC options related to `sumner`. If using non-Jax systems, a properly formatted profile for your particular HPC environment will be required.  

3. Example run scripts with information on how to quickly start each pipeline and data type are provided in the [`run_scripts`](https://github.com/TheJacksonLaboratory/jds-nf-workflows/tree/main/run_scripts) directory within the main repository. 

4. Example 10,000 paired end reads for mouse and human for all data types (i.e., RNA, WES, WGS) are provided in [`test`](https://github.com/TheJacksonLaboratory/jds-nf-workflows/tree/main/test) directory within the main repository. These small datasets can be used to validate that the pipelines are functional. 

5. For all pipelines, running the flag `--help` (e.g, `~/nextflow <PATH>/<TO>/main.nf --workflow rna --help`) will print help documentation for that pipeline and quit. 


# Quick Start for JAX Users - Alternate Method

The pipelines can also be accessed using the `nextflow pull` command. 

1)	Secure shell login to Sumner:   
`ssh login.sumner.jax.org`

2) Connect to a compute node:  
`srun -p compute -q batch -N 1 -n 1 --mem 2G -t 01:00:00 --pty bash` 
Note: This instance is only to obtain the pipelines and launch Slurm pipeline jobs. It is not for running pipelines, therefore the request time reservation is only 1 hour.

3) Load Nextflow module  
`module use --append /projects/omics_share/meta/modules`  
`module load nextflow/26.04.6`

Alternative method for local Nextflow install: See [Nextflow Installation](Nextflow-Installation/Nextflow-Installation)  

3) The pipeline can be run as follows: 

```
nextflow run TheJacksonLaboratory/jds-nf-workflows -r v0.9.5 --workflow rnaseq --gen_org mouse --sample_folder '/home/${USER}/.nextflow/assets/TheJacksonLaboratory/jds-nf-workflows/test/rna/mouse' --pubdir '/flashscratch/${USER}/outputDir' -w '/flashscratch/${USER}/outputDir/work'
```

4) Pipelines are by default pulled to: `/home/<USERNAME>/.nextflow/assets/TheJacksonLaboratory/jds-nf-workflows` and to run the test data, you must add your user change this to reflect your user name. 

5) The above command will run release `v0.9.5` for any other release, change this tag to the release number. [Project release numbers are found on GitHub](https://github.com/TheJacksonLaboratory/jds-nf-workflows/releases) 

6) Additional information on using nextflow run with remote repositories is provided by the [Nextflow documentation](https://www.nextflow.io/docs/latest/sharing.html). 


# Users External to JAX
For users external to JAX, reference data used by the workflows is available via Globus transfer on [request](ngsOps@jax.org). The `--reference_cache` parameter can be used to point workflows at your local reference cache location. Support for additional HPC environments beyond SLURM is also by request. 

# Global Pipeline Configs (`nextflow.config`)

These parameters are utilized by all pipelines

* `--profile`  
	* Default: `sumner2`  
	* Comment: This is the main parameter that will set runtime options relating to the HPC environment being used.  

* `--workflow`  
	* Default: `Not_Specified`  
	* Comment: This specifies the workflow to be run. See wiki sidebard for available workflows.  

* `--reference_cache`  
	* Default: `/projects/omics_share`  
	* Comment: This is the location of all reference files specified in workflow configs.   

* `--help`  
	* Default: NA  
	* Comment: When this flag is used, pipeline will print help information and quit.    

* `--save_multiqc_inputs`
	* Default: `false`
	* Comment: If specified for a workflow that uses MultiQC, all MultiQC inputs are saved. When samples are batched across Nextflow runs, having all QC inputs allows a global MultiQC run to aggregate all samples into a single report. 