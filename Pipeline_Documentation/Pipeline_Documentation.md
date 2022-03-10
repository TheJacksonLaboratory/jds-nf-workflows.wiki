# Pipeline Documentation: 

Each pipeline functions based on a standardized framework, which was inspired by [NF-core, an open-source group developing Nextflow (NF) pipelines](https://nf-co.re/). The framework we have established allows a user to call any pipeline from this repository from a single script using with a restricted vocabulary of parameters.   

## Quick Start for JAX Users

1)	Secure shell login to Sumner: 
`ssh login.sumner.jax.org`

2)	Install `Nextflow` in Home Directory:
See [Nextflow Installation](Nextflow_Installation)
- Note: Nextflow can be installed anywhere, but for the purposes of the documentation it is assumed to be located in the home directory (e.g. `~/nextflow`)

3)	Clone Repo (or Pull Updated Repo):  
`git clone https://bitbucket.org/jacksonlaboratory/ngs-ops-nf-pipelines.git`  

4)	Start the pipeline: 
An example run script is provided in this repo:   
`sbatch run.sh` 

Where `run.sh` contains: 
`~/nextflow main.nf --workflow toy_example --pubdir '/fastscratch/outputDir' -w '/fastscratch/outputDir/work'`

**Note:** 

By default this script runs an example workflow. To run a different pipeline, change the `--workflow` parameter to the desired pipeline. Currently supported options are `wgs`, `wes`, and `rnaseq`. The inputs and parameters for these pipelines are outlined below. For analyses with real data, we recommend that you do not run pipelines from within the `ngs-ops-nf-pipelines` directory. Place the run script in an appropriate working directory, and modify the Nextflow command to contain the complete path of `main.nf` (i.e., `~/nextflow /fastscratch/gs-ops-nf-pipelines/main.nf <... Additional Options ...>`)

5)	Try running a full pipeline!  

Now that you understand how to use the toy example you can move on to running a full pipeline 



# Pipeline Level Documentation

Additional information for each pipeline is contained on individual pages: 

[RNA sequencing](Pipeline_ReadMe/RNA_sequencing_Documentation)

[Whole Exome Sequencing ](Pipeline_ReadMe/Whole_Exome_Sequencing_Documentation)

[Whole Genome Sequencing](Pipeline_ReadMe/Whole_Genome_Sequencing_Documentation)

### Global Pipeline Configs (`nextflow.config`)

These parameters are utilized by all pipelines


| Parameter       | Default                                 | Description                                                                                                                                                                                        |
| --------------- | --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--workflow`    | `toy_example`                           | This is the main parameter that will set the pipeline in motion. Options: `toy_example`, `wgs`, `wes`, `rnaseq`                                                                                    |
| `--help`        | NA                                      | When this flag is used, pipeline will print help information and quit.                                                                                                                             |
| `--gen_org`     | `mouse`                                 | This specifies either `mouse` or `human` pipeline version be run. See individual pipeline documentation for more information on species-level differences in analysis pipelines.                   |
| `--pubdir`      | `/<PATH>`                               | The directory that the saved outputs will be stored.                                                                                                                                               |
| `--organize_by` | `sample`                                | How to organize the output folder structure. Options: `sample` or `analysis`                                                                                                                       |
| `cacheDir`      | `/projects/omics_share/meta/containers` | This is directory that contains cached Singularity containers. JAX users should not change this parameter.                                                                                         |
| `-w`            | `/<PATH>`                               | The directory that all intermediary files and nextflow processes utilize. This directory can become quite large. This should be a location on `/fastscratch` or other directory with ample storage.|
	





