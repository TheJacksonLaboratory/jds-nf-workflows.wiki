# Pipeline Documentation: 



# Quick Start
1)	Secure shell login to Sumner: 
`ssh login.sumner.jax.org`

2)	Install `Nextflow` in Home Directory:
See [Nextflow Installation](Nextflow_Installation)  

3)	Clone Repo (or Pull Updated Repo):  
`git clone https://bitbucket.org/jacksonlaboratory/ngs-ops-nf-pipelines.git`  

4)	Start the pipeline: 
An example run script is provided in this repo:   
`sbatch run.sh` 

Where `run.sh` contains: 
`~/nextflow main.nf --workflow toy_example --pubdir '/fastscratch/outputDir' -w '/fastscratch/outputDir/work'`

**Note:** 

By default this script runs an example workflow. To run a different pipeline, change the `--workflow` parameter to the desired pipeline. Currently supported options are `wgs`, `wes`, and `rnaseq`. The inputs and parameters for these pipelines are outlined below. For production level analyses, we recommend that you do not run pipelines from within the `ngs-ops-nf-pipelines` directory. Place the run script in an appropriate working directory, and modify the Nextflow command to contain the ocmplete path of `main.nf` (i.e., `~/nextflow /fastscratch/gs-ops-nf-pipelines/main.nf <... Additional Options ...>`)

5)	Move on to More Complex Tasks!  

Now that you understand how to use the toy example you can move on to more complex tasks. 


# Pipeline Information 

Additional information for each pipeline is contained on individual pages: 

[RNA sequencing]()

[Whole Exome Sequencing ]()

[Whole Genome Sequencing 
]()

NOTE: For Jax users, you will need access to the Repo as well as access to the singularity cache.


# Nextflow Framework

## General User Information
Each pipeline functions based on a “framework”. In large this framework is inspired by nfcore, an open-source group developing Nextflow (NF) pipelines. This allows us to call any of our pipelines from a single script with a semi-restricted vocabulary.   

For the average user you will only be concerned with the “run_scripts” folder and altering a few parameters in the script that has been prepared for you. Please see Pipeline Level Documentation for your desired pipeline more information.  

For more advanced users, if you change the `--workflow toyexample` parameter in the run.sh script from `--workflow toyexample` to `--workflow rnaseq` the RNASeq pipeline will run using all its defaults which are specified in the config/rnaseq.config file. Once this line is added to the file you can run the script using “sbatch run.sh” This will run the script via Slurm. See our list of pipelines and their parameter names.   

As easy as it was to switch to a new pipeline by changing this one parameter you can specify the path to the sequences of interest by simply adding  “--folder_path /path/to/fastq” where /path/to/fastq is the path that the paired end reads or their symbolic links reside. By default, the pipelines are set to paired end “--read_type PE” this can easily be changed to single end by adding “--read_type SE” to the run.sh file. Also, the default for this pipeline is “--gen_org mouse” this can easily be changed to human using “--gen_org human”
For more defaults and pattern matching for paired end sequences see the pipeline level documentation for your desired pipeline. Alternatively, all the information for defaults is stored in the config file for said pipeline. For example, rnaseq defaults and names are found in the “config/rnaseq.config” file.


