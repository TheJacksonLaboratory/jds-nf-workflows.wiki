# Pipeline Documentation: 

Each pipeline functions based on a standardized framework, which was inspired by [NF-core, an open-source group developing Nextflow (NF) pipelines](https://nf-co.re/). The framework we have established allows a user to call any pipeline from this repository from a single script using with a restricted vocabulary of parameters.   

# Quick Start for JAX Users

1)	Secure shell login to Sumner:    
`ssh login.sumner.jax.org`

2) Connect to a compute node:  
`srun -p compute -q batch -N 1 -n 1 --mem 2G -t 01:00:00 --pty bash` 
Note: This instance is only to obtain the pipelines and launch Slurm pipeline jobs. It is not for running pipelines, therefore the request time reservation is only 1 hour.

2)	Clone Repo (or Pull Updated Repo):   
`git clone https://github.com/TheJacksonLaboratory/cs-nf-pipelines.git && cd cs-nf-pipelines`  

3)	Start test data in rna pipeline:  

An example run script is provided in this repo:   
`sbatch run.sh` 

Where `run.sh` contains:   

```
#!/bin/bash

#SBATCH --job-name=CS_nextflow_example
#SBATCH -p compute
#SBATCH -q batch
#SBATCH -t 01:00:00
#SBATCH --mem=2G
#SBATCH --ntasks=1

cd $SLURM_SUBMIT_DIR

# LOAD NEXTFLOW
module use --append /projects/omics_share/meta/modules
module load nextflow

# RUN TEST PIPELINE
nextflow main.nf \
-profile sumner \
--workflow rnaseq \
--gen_org mouse \
--sample_folder 'test/rna/mouse' \
--pubdir '/fastscratch/outputDir' \
-w '/fastscratch/outputDir/work'
```

**Notes:** 

1. By default the example `run.sh` script runs the rna workflow, using a provided set of 10,000 simulated paired end mouse RNA reads. To run a different pipeline, change the `--workflow` and `--sample_folder` parameters to the desired pipeline for testing.  

   * Currently supported options for workflow are `wgs`, `wes`, and `rnaseq`.  

   The inputs and parameters for these pipelines are outlined below. For analyses with real data, we recommend that you do not run pipelines from within the cloned git directory. Place the run script in an appropriate working directory, and modify the Nextflow command to contain the complete path of `main.nf` (i.e., `~/nextflow /home/USERNAME/main.nf <... Additional Options ...>`)

2. By default the example `run.sh` script uses `-profile sumner` this sets the pipeline to use HPC options related to `sumner`. If using `elion` specify `-profile elion`. 

3. Example run scripts with information on how to quickly start each pipeline and data type are provided in the [`run_scripts`](https://github.com/TheJacksonLaboratory/cs-nf-pipelines/tree/main/run_scripts) directory within the main repository. 

4. Example 10,000 paired end reads for mouse and human for all data types (i.e., RNA, WES, WGS) are provided in [`test`](https://github.com/TheJacksonLaboratory/cs-nf-pipelines/tree/main/test) directory within the main repository. These small datasets can be used to validate that the pipelines are functional. 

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
`module load nextflow`

Alternative method for local Nextflow install: See [Nextflow Installation](Nextflow-Installation/Nextflow-Installation)  

3) The pipeline can be run as follows: 

```
nextflow run TheJacksonLaboratory/cs-nf-pipelines -r v0.1.0 --workflow rnaseq --gen_org mouse --sample_folder '/home/<USERNAME>/.nextflow/assets/TheJacksonLaboratory/cs-nf-pipelines/test/rna/mouse' --pubdir '/fastscratch/outputDir' -w '/fastscratch/outputDir/work'
```

4) Pipelines are by default pulled to: `/home/<USERNAME>/.nextflow/assets/TheJacksonLaboratory/cs-nf-pipelines` and to run the test data, you must add your user change this to reflect your user name. 

5) The above command will run release `v0.1.0` for any other release, change this tag to the release number. [Project release numbers are found on GitHub](https://github.com/TheJacksonLaboratory/cs-nf-pipelines/releases) 

6) Additional information on using nextflow run with remote repositories is provided by the [Nextflow documentation](https://www.nextflow.io/docs/latest/sharing.html). 

# Global Pipeline Configs (`nextflow.config`)

These parameters are utilized by all pipelines

| Parameter       | Default                                 | Description                                                                                                                                                                                        |
| --------------- | --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--profile`     | `sumner`                                | This is the main parameter that will set runtime options relating to the HPC enrvironment being used. Currently supported options are `sumner` and `elion`                                         |
| `--workflow`    | `rnaseq`                                | This is the main parameter that will set the pipeline in motion. Options: `wgs`, `wes`, `rnaseq`                                                                                                   |
| `--help`        | NA                                      | When this flag is used, pipeline will print help information and quit.                                                                                                                             |
| `--gen_org`     | `mouse`                                 | This specifies either `mouse` or `human` pipeline version be run. See individual pipeline documentation for more information on species-level differences in analysis pipelines.                   |
| `--pubdir`      | `/<PATH>`                               | The directory that the saved outputs will be stored.                                                                                                                                               |
| `--organize_by` | `sample`                                | How to organize the output folder structure. Options: `sample` or `analysis`                                                                                                                       |
| `-cacheDir`     | `/projects/omics_share/meta/containers` | This is directory that contains cached Singularity containers. JAX users should not change this parameter.                                                                                         |
| `-w`            | `/<PATH>`                               | The directory that all intermediary files and nextflow processes utilize. This directory can become quite large. This should be a location on `/fastscratch` or other directory with ample storage.|
	

# Pipeline Level Documentation

Additional information for each pipeline is contained on individual pages: 

[RNA sequencing](RNA-Pipeline-ReadMe/RNA-Pipeline-ReadMe)

[Whole Exome Sequencing ](WES-Pipeline-ReadMe/WES-Pipeline-ReadMe)

[Whole Genome Sequencing](WGS-Pipeline-ReadMe/WGS-Pipeline-ReadMe)

[Reduced Representation Bisulfite Sequencing](RRBS-Pipeline-ReadMe/RRBS-Pipeline-ReadMe)

[ATAC Sequencing](ATAC-Pipeline-ReadMe/ATAC-Pipeline-ReadMe)


