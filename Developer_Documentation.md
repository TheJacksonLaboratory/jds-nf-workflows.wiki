# Developer Information
The rest of this section is dedicated to the developer. If you look at the root directory of the repository you will see:
 
## Brief Description of Folders:

![Dev Folder Arrangement](dev_folders.png)

`bin`: this folder holds scripts that are shared among pipelines or specific to pipelins. These scripts are typically python, pearl, or other languages that will be accessed by various containers.  

`config`: this folder holds all of the pipleine.config files. These config files hold the default values for the pipeline and are a good place to see what parameter values are named or set to.  

`modules`: this folder holds the module.nf files. These files are such as gatk.nf where processes with their specified containers and publish directories reside.  

… to be continued …

`nextflow.config`: 

`main.nf`: 



## Example Module Process (`modules/quality_stats.nf`)

![Module File Example](module_file.png)

As you can see the process is called `QUALITY_STATISTICS`. By convention the process is in _all capital letters_. The tag for this process is the `sampleID` which is part of the input (line 14-15). `sampleID` is defined by each workflow for each FASTQ file (or pair of files) being processed. It is usually set as input files are first parsed (see workflow example below). The tag directive allows for association of each process with a custom label, so that it will be easier to identify them in the log file or in the trace execution report. Next, we define the compute parameters (i.e., cpus, memory [RAM], wallclock) to be used by the process, and any additional cluster options (e.g., `-q batch`). This information could be defined elsewhere, but we put it here so that these processes are fully independent.  

On line 10 the container to be used by the process is defined. In this case we are using a local container, which MUST exist the in the specified `singluarity_cache` directory. Using local containers is **NOT** preferred, and is shown here as an example. For development level pipelines, image must come from `docker hub` or `quay.io`. If a tool or R package combination is not publicly available on `bioconda`, or `docker hub` or `quay.io`, the developer must make a container and deposit it in one of the publicly accessible repositories. [Notes on container development are available for reference](Container_Development). When a pipeline is run, if a container does not already exist in the “singularity cache” directory then the container will be pulled and stored there. If the container already exists in the cache directory, that container will be used for execution. The cache location is defined for JAX users in the global nextflow.config file as `“/projects/omics_share/meta/containers”`.  

On line 12 the `publishDir` is defined. This utilizes two options in the global nextflow.config: `params.pubdir` and `params.organize_by`. The former (`params.pubdir`) is the location that the pipeline output files will be copied to. This parameter is set by the user at runtime, there is no default. This parameter will make a directory where specified. We highly suggest using output directories with ample space to collect final files.  

The second option `organize_by` is default set to `“sample”` so that each output folder is organized as the `sampleID` and all subsequent analysis outputs for said sample are stored in the folder. The alternative option is to set this to `“analysis”` where each analysis will have a folder and each samples output for said analysis will be put in that folder. For example, after trimming the sequences you may want a single folder with all of the trimmed sequences rather than a sample specific folders that you need to traverse to find all trimmed sequences.  

Note: 
1. Copy **NOT** move is the prefered method to publish outputs.  
    > e.g., `publishDir "${params.pubdir}/${ params.organize_by=='sample' ? sampleID : 'rsem' }", pattern: "*stats", mode:'copy'` where `mode:'copy'` species to copy the output to the output directory. 
    
2. Outputs can be organized into sub-directories. 
    > e.g., `publishDir "${params.pubdir}/${ params.organize_by=='sample' ? sampleID+'/stats' : 'quality_stats' }", pattern: "*fastq.gz_stat", mode:'copy'`. where `sampleID+'/stats'` specifies that the output be placed in a `stats` subdirectory when output is organized by `sample`. 

3. Certain outputs can be defined as 'intermediate' and will only be saved when requested by the user.    
    > e.g., `publishDir "${params.pubdir}/${ params.organize_by=='sample' ? sampleID : 'bwa_mem' }", pattern: "*.sam", mode:'copy', enabled: params.keep_intermediate`. where `enabled: params.keep_intermediate` specifies that the output should only be saved when `keep_intermediate` is `true`. 

4. Not all outputs in the output stream from a tool or module need be published.   


On line 14 we see the inputs. The majority of inputs are typically passed to the module as tuples with a `sampleID` which is a value, followed by the file(s) of interest. In general, one file per input is preferred so that parsing/decision making stays transparent. However, in this case we have a reads channel that may contain paired end or single end reads. The module is coded to allow for either PE or SE data, and contains a logic statement in the script section to process the data based on type (see line 24-31). The use of logic and parameter passing is discussed more decision later.  

The output section (line 17-18) describes the outputs. Again, output are preferred to be a tuple with `sampleID` and a single file of interest where possible. However, this may not always be the case. Using the `emit` argument at the end of the output allows us to utilize a simple syntax in the `workflow` so that information is transparently passed from one process to another. This will be shown and discussed further in the example workflow below, but briefly, outputs that have passed out with `emit` are accessible to downstream processes with the following syntax: `PROCESS_NAME.out.emit_name` where `PROCESS_NAME` is the name of the process, followed by `“out”`, and then `emit`name” which is what you named the output. In this case to get the trimmed fastq files we would say `QUALITY_STATISTICS.out.trimmed_fastq`, where `trimmed_fastq` was set by `emit: trimmed_fastq`.

The `script` section starts on line 21. This section is where the tool or code will be called, and final logic statements will be executed. The command call is fully dependent on the container that is to used in the process. To guide the required command, command path, and command options, it is recommended to test the container and commands to be used prior to coding the `script` step. In this example, python and with all dependencies already present in the container path. 
On line 22, `“log.info”` adds that information to the “.nextflow.log” as well as the “slurm-*jobid*.out” files. All processes should have a `log.info` line. Next there is a logic block that references a global parameter: `params.read_type`, which alters the process command that follows. This is the preferred way to manage pipeline specific parameters. Parameters for individual tools should be passed either as global parameters, or as inputs from the workflow (which are discussed below) **{MWL NOTE: ADD TEXT ON HOW TO DEAL WITH USER REQUIRED TOOL FLAG CHANGES OR PARAMETER CHANGES}**. . In this case the parameter `read_type` is set in the `“config/*pipeline_name*.config”`where pipeline_name is the name of the pipeline you intend to run, but could also be specified as a flag at run time by the user. In general, most parameters for a pipeline are specified in the pipeline specific config. The global `nextflow.config` is reserved for global configurations related to things such as HPC, and singularity execution. 

In the logic block a variable (`inputfq`) is set based on if `fq_reads` has 1 or 2 files. This gives flexiblity to the module process to use either Therefore, we can easily use either a paired end channel or a single end channel.  

The tool to be run is executed on lines 33-35. The tool script is bracketed on top and bottom by three sets of double quotes (“””). These quotes instruct Nextflow that this is the script section, and allows for the use of Nextflow variables in this block. Nextflow does allow for shell scripting to be used at run time rather than the standard Nextflow process syntax when [three single quotes](https://www.nextflow.io/docs/latest/process.html#shell) (''') are used. However, this is a rare use case and not discussed here. Nextflow variables in a script should be written with a dollar sign and closed in brackets. E.g., `${params.variable}` or `${variable}`. You can call any global, local, or [introspective](https://www.nextflow.io/docs/latest/metadata.html?highlight=introspective) variable here. 

The above text outlines the Module Processes best practice convention. This is biology, and there are always exceptions; however, such exceptions will be rare and should be resorted to only when absolutely needed.



## Example Pipeline Workflow (`workflows/rnaseq.nf`)
 
 ![Dev Folder Arrangement](workflow_file.png)

***MWL NOTE: THIS SECTION NEEDS TO BE PROOF-READ AND CORRECTED.***

A workflow is the ultimate expression of nextflow modules/processes. The workflow at its core is the pipeline. In the first line we have a shebang that states this document is to be used with nextflow. The following line (2) is where we define that we will be using Nextflows DSL2 (domain specific language 2). This is extremely important as it is DSL2 that allows us to modularize our code.  

The following section (line 4-11) is where we import modules. The syntax is simlple here where you use the “include” statement followed by curly brackets and the name of a process from the module file you want to bring in. You separate the processes to be brought in with a semicolon “;”. Next, use the “from” statement and end with the relative path to the .nf file that the process lives. Notice that Nextflow will resolve the extension for the module.  

Note, if you need to use a process multiple times you will need to alias the process. This means that you state something such as “include {PROCESS; PROCESS as ANOTHER_PROCESS; PROCESS as YET_ANOTHER_PROCESS} from ‘../modules/my_module”. This will allow you to use said process three times so long as you use the alias names. E.g. PROCESS can be used once, ANOTHER_PROCESS can be used once, and YET_ANOTHER_PROCESS can be used once.  

Next, we create our main channel for the analysis (line 13-19). If the params.read_type is set to paired end (PE) then the system will match files based on a pattern *_R{1,2}_* where we are pairing samples such as abc_R1_001 and abc_R2_001. In future releases this pattern will be controlled from the pipeline config. As of now the default is to assume _R1_ is the forward read and _R2_ is the reverse read. If single end is chosen, then each file will be treated as an independent sample.  


## How to develop and add a new pipeline to this repository. 

1. Create a new branch with the pipeline name as the branch name.
2. Checkout branch. 
3. Add new `*.nf` file in `workflows/`, where `*` is the name of pipeline. 
4. Add new `*.config` file in `config/`, where `*` is the name of pipeline.
5. Add new `bin/*` directory, where `*` is the name of pipeline.
6. Add new `help/*.nf`, where `*` is the name of pipeline.
7. Develop new modules and module processes as required. 
    Modules should:   
    1. Be Universal (not pipeline specific, unless absolutely no other choice).  
    2. Be Linked to a public container.  
    3. Contain all options and tool flags, or a method for adding command options should a user require them. 
    4. Follow the style and coding conventions outlined above in the module example.
    5. Be tested with example data. 

   **NOTE!** Existing module processes _should not be changed **WITHOUT GOOD CAUSE**_. The module process are linked to pipelines and should be regarded as immutable, unless a valid reason is given. The reason for changing a module process **MUST** be provided in the final PR and release notes, or the PR will be rejected. 

8. Develop pipeline.
    Pipeline should:
    1. Be flexible with respect to species as needed (i.e., a single pipeline for mouse and human, unless absolutely required for method).
    2. Have all parameters within the `config/*.config` file, where `*` is the name of the pipeline.
        1. Parameters should have intuitive names, and ideally comments should be used to indicate where parameters are used. 
    3. Pipeline specific scripts should be stored in `bin/*`, where `*` is the name of the pipeline. New universal scripts are stored in `bin/shared`
    4. Follow the style and coding conventions outlined above in the pipeline example.
    5. Be fully tested.  
9. Pipeline should be benchmarked with synthetic or real data. 
    1. Data, and notes on how it was generated to be provided and stored in `/projects/omics_share` 
10. Fully document the pipeline
    1. Pipeline steps. 
    2. All workflow input parameters.
    3. Any special considerations for running the pipeline. 
    4. Expected output
    5. Optional output
    6. Expected run time (if available)
    7. Follow the style and documentation conventions in use in this repo. 
11. Provide help documentation in the `help/*.nf` file, where `*` is the name of the pipeline. 
    1. Help text for all configuration parameters must be present. 
12. Update release notes
    1. New modules
    2. Existing module changes (e.g., tool additions)
    3. New pipelines. 
    4. Pipeline changes. 
13. Initial a pull request, and specify reviewers for final code review before merge. 
14. Pipeline is merged into main, and is released! 