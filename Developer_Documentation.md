# Developer Information
The rest of this section is dedicated to the developer. If you look at the root directory of the repository you will see:
 
## Brief Description of Folders:

![Dev Folder Arrangement](dev_folders.png)

`bin`: this folder holds scripts that are shared among pipelines or specific to pipelins. These scripts are typically python, pearl, or other languages that will be accessed by various containers.  

`config`: this folder holds all pipeline configuration (config) files. These config files hold the default values for the pipeline and are a good place to see what parameter values are named or set to. 

`modules`: this folder holds the module.nf files. These files are such as gatk.nf where processes with their specified containers and publish directories reside.  

… to be continued …

`nextflow.config`: The global configuration file used by all workflows. This file is reserved for configurations related to things such as HPC, and singularity execution. 

`main.nf`: 



## Example Module Process (`modules/quality_stats.nf`)

```
process QUALITY_STATISTICS {

  tag "$sampleID"

  cpus 1
  memory 30.GB
  time '24:00:00'
  clusterOptions '-q batch'

  container 'python_2.7.sif'

  publishDir "${params.pubdir}/${ params.organize_by=='sample' ? sampleID+'/stats' : 'quality_stats' }", pattern: "*fastq.gz_stat", mode:'copy'

  input:
  tuple val(sampleID), file(fq_reads)

  output:
  tuple val(sampleID), file("*.fastq.gz_stat"), emit: quality_stats
  tuple val(sampleID), file("*filtered_trimmed"), emit: trimmed_fastq

  script:
  log.info "----- Quality Stats Running on: ${sampleID} -----"

  if (params.read_type == "SE"){
    mode_HQ="-S -M"
    inputfq="${fq_reads[0]}"
  }
  if (params.read_type == "PE"){
    mode_HQ="-M"
    inputfq="${fq_reads[0]} ${fq_reads[1]}"
  }

  """
  python ${params.filter_trim} $mode_HQ ${params.min_pct_hq_reads}  $inputfq
  """
}
```

Line 1: Names the process `QUALITY_STATISTICS`. By convention the process is in _all capital letters_. 

Line 2: sets the tag for this process to `sampleID`. A tag is required. By convention it is set to `sampleID`. 

`sampleID` is defined by each workflow for each FASTQ file (or pair of files) being processed. It is usually set as input files are first parsed (see workflow example below). The tag directive allows for association of each process with a custom label, so that it will be easier to identify them in the log file or in the trace execution report. 

Lines 3-6: defines the compute parameters (i.e., cpus, memory [RAM], wallclock) to be used by the process, and any additional cluster options (e.g., `-q batch`). This information is required for each process, and should be a logical (i.e., set parameters to expeceted run times and memory usage. If you don't know how long a process will take, assess that in process testing. **DO NOT** set max time and ram as it will impact the number of concurant jobs a user can run).

Line 10: defines the container to be used by the process. In this case we are using a local container, which for **MUST** exist the in the specified `singularity_cache` directory. Using local containers is **NOT** the best or preferred practice. It is shown here as an example. For development level pipelines, image must come from `docker hub` or `quay.io`. If a tool or R package combination is not publicly available on `bioconda`, `docker hub` or `quay.io`, the developer must make a container and deposit it in one of the publicly accessible repositories. [Notes on container development are available for reference](Container_Development). When a pipeline is run, if a container does not already exist in the “singularity cache” directory then the container will be pulled and stored there. If the container already exists in the cache directory, that container will be used for execution. The cache location is defined for JAX users in the global nextflow.config file as `“/projects/omics_share/meta/containers”`.  

Line 12: the `publishDir` is defined. This utilizes two options in the global nextflow.config: `params.pubdir` and `params.organize_by`. The former (`params.pubdir`) is the location that the pipeline output files will be copied to. This parameter is set by the user at runtime, there is no default. This parameter will make a directory where specified. We highly suggest using output directories with ample space to collect final files.  

The second option `organize_by` is default set to `“sample”` so that each output folder is organized as the `sampleID` and all subsequent analysis outputs for said sample are stored in the folder. The alternative option is to set this to `“analysis”` where each analysis will have a folder and each samples output for said analysis will be put in that folder. For example, after trimming the sequences you may want a single folder with all of the trimmed sequences rather than a sample specific folders that you need to traverse to find all trimmed sequences.  

Notes on output: 
1. Copy **NOT** move is the preferred method to publish outputs.  
    > e.g., `publishDir "${params.pubdir}/${ params.organize_by=='sample' ? sampleID : 'rsem' }", pattern: "*stats", mode:'copy'` where `mode:'copy'` species to copy the output to the output directory. 
    
2. Outputs can be organized into sub-directories. 
    > e.g., `publishDir "${params.pubdir}/${ params.organize_by=='sample' ? sampleID+'/stats' : 'quality_stats' }", pattern: "*fastq.gz_stat", mode:'copy'`. where `sampleID+'/stats'` specifies that the output be placed in a `stats` subdirectory when output is organized by `sample`. 

3. Certain outputs can be defined as 'intermediate' and will only be saved when requested by the user.    
    > e.g., `publishDir "${params.pubdir}/${ params.organize_by=='sample' ? sampleID : 'bwa_mem' }", pattern: "*.sam", mode:'copy', enabled: params.keep_intermediate`. where `enabled: params.keep_intermediate` specifies that the output should only be saved when `keep_intermediate` is `true`. 

4. Not all outputs in the output stream from a tool or module need be published.   


Line 14: captures inputs. The majority of inputs are typically passed to the module as tuples with a `sampleID` which is a value, followed by the file(s) of interest. In general, one file per input is preferred so that parsing/decision making stays transparent. However, in this case we have a reads channel that may contain paired end or single end reads. The module is coded to allow for either PE or SE data, and contains a logic statement in the script section to process the data based on type (see line 24-31). The use of logic and parameter passing is discussed more decision later.  

Lines 17-18: describes the outputs. Again, output are preferred to be a tuple with `sampleID` and a single file of interest where possible. However, this may not always be the case. Using the `emit` argument at the end of the output allows us to utilize a simple syntax in the `workflow` so that information is transparently passed from one process to another. This will be shown and discussed further in the example workflow below, but briefly, outputs that have passed out with `emit` are accessible to downstream processes with the following syntax: `PROCESS_NAME.out.emit_name` where `PROCESS_NAME` is the name of the process, followed by `“out”`, and then `emit`name” which is what you named the output. In this case to get the trimmed fastq files we would say `QUALITY_STATISTICS.out.trimmed_fastq`, where `trimmed_fastq` was set by `emit: trimmed_fastq`.

Lines 21-36: is the `script` section. This section is where the tool or code will be called, and final logic statements will be executed. The command call is fully dependent on the container that is to used in the process. To guide the required command, command path, and command options, it is recommended to test the container and commands to be used prior to coding the `script` step. In this example, python and with all dependencies already present in the container path. 

Line 22 calls the `“log.info”` statement, which adds that information to the “.nextflow.log” as well as the “slurm-*jobid*.out” files. This is a required command. 

Lines 24-31: is a logic block that references a global parameter: `params.read_type`. This logic sets a parameter used in the command that follows. The use of logic blocks and passed parameters is the preferred way to manage pipeline specific, or optional tool/command parameters. Parameters for individual tools should be passed either as global parameters, or as inputs from the workflow (which are discussed below). 

In this case it is expected that the global parameter `read_type` will be set by a configuration file (see for example `“config/rnaseq.config”`), or as a flag at run time by the user. This logic block sets the variable `inputfq`, which is a list of reads and will have 1 or 2 read files based on if `fq_reads` has 1 or 2 files. A second variable is also set in this logic block `mode_HQ`, which takes a slightly different command structure for SE or PE data. The use of such logic blocks, passed parameters, and variables gives flexibility to the module process. It allows for one process to function in this case for either paired end or single end data inputs. 

> Note: You can pass strings to the process from the workflow, which provides another way to modify commands within a process. An empty variable can be used as a place holder in a process for any additional optional parameters not captured in the command block.  
>
>    For example, a variable such as `command_options` can be added as an expected process input: 
>
  ```
  process EXAMPLE_PROCESS {
    ...
    input:
    tuple val(sampleID), file(input)
    val(command_options)
    ...
    script:
    ...
    """
    python ${params.filter_trim} ${command_options} ${params.min_pct_hq_reads}  $inputfq
    """
  }
  ```
> When this process is called from a workflow:   
> `EXAMPLE_PROCESS(input_channel, '-a addional_command_flags -b options -c')`  
> the string `'-a addional_command_flags -b options -c'` will be set to the variable `command_options` in `EXAMPLE_PROCESS`. 

Lines 33-35: contains the code that executes the tool. In this case, a python script set by another global parameter `${params.filter_trim}`.

The tool script is bracketed on top and bottom by three sets of double quotes (“””). These quotes instruct Nextflow that this is the script section, and allows for the use of Nextflow variables in this block. Nextflow does allow for shell scripting to be used at run time rather than the standard Nextflow process syntax when [three single quotes](https://www.nextflow.io/docs/latest/process.html#shell) (''') are used. However, this is a rare use case and not discussed here. Nextflow variables in a script should be written with a dollar sign and closed in brackets. E.g., `${params.variable}` or `${variable}`. You can call any global, local, or [introspective](https://www.nextflow.io/docs/latest/metadata.html?highlight=introspective) variable here. 

The above text outlines the Module Processes best practice convention. There are always exceptions; however, such exceptions will be rare and should be resorted to only when absolutely needed.



## Example Pipeline Workflow (`workflows/rnaseq.nf`)
 
```
#!/usr/bin/env nextflow
nextflow.enable.dsl=2

// import modules
include {help} from '../bin/help/rnaseq'
include {param_log} from '../bin/log/rnaseq'
include {READ_GROUPS} from '../modules/read_groups'
include {SUMMARY_STATS} from '../modules/summary_stats'
include {BAMTOOLS_STATS} from '../modules/bamtools'
include {RSEM_ALIGNMENT_EXPRESSION} from '../modules/rsem'
include {QUALITY_STATISTICS} from '../modules/quality_stats'
include {PICARD_ADDORREPLACEREADGROUPS;
         PICARD_REORDERSAM;
         PICARD_COLLECTRNASEQMETRICS;
         PICARD_SORTSAM} from '../modules/picard'
include {GATK_DEPTHOFCOVERAGE as GATK_DEPTHOFCOVERAGE_CTP;
         GATK_DEPTHOFCOVERAGE as GATK_DEPTHOFCOVERAGE_PROBES} from '../modules/gatk'
include {FORMAT_GATK as FORMAT_GATK_CTP;
         FORMAT_GATK as FORMAT_GATK_PROBES;
         COVCALC_GATK as COVCALC_GATK_CTP;
         COVCALC_GATK as COVCALC_GATK_PROBES} from '../bin/rnaseq/gatk_formatter'

// help if needed
if (params.help){
    help()
    exit 0
}

// log paramiter info
param_log()

// prepare reads channel *
if (params.read_type == 'PE'){
  read_ch = Channel.fromFilePairs("${params.sample_folder}/${params.pattern}${params.extension}",checkExists:true )
}
else if (params.read_type == 'SE'){
  read_ch = Channel.fromFilePairs("${params.sample_folder}/*${params.extension}",checkExists:true, size:1 )
}

// if channel is empty give error message and exit
read_ch.ifEmpty{ exit 1, "ERROR: No Files Found in Path: ${params.sample_folder} Matching Pattern: ${params.pattern}"}

// downstream resources (only load once so do it here)
rsem_ref_files = file("${params.rsem_ref_files}/*")

// main workflow
workflow RNASEQ {

  // Step 1: Qual_Stat
  QUALITY_STATISTICS(read_ch)

  // Step 2: RSEM
  RSEM_ALIGNMENT_EXPRESSION(QUALITY_STATISTICS.out.trimmed_fastq, rsem_ref_files)

  //Step 3: Get Read Group Information
  READ_GROUPS(QUALITY_STATISTICS.out.trimmed_fastq, "picard")

  // Step 4: Picard Alignment Metrics
  PICARD_ADDORREPLACEREADGROUPS(READ_GROUPS.out.read_groups,
                                RSEM_ALIGNMENT_EXPRESSION.out.bam)
  PICARD_REORDERSAM(PICARD_ADDORREPLACEREADGROUPS.out.bam)

  // Step 5: Picard Alignment Metrics
  PICARD_SORTSAM(PICARD_REORDERSAM.out.bam)
  // need to sort out ref_flat and ribo_intervals (may break mouse now)
  PICARD_COLLECTRNASEQMETRICS(PICARD_SORTSAM.out.bam)

  // Step 6: Summary Stats
  SUMMARY_STATS(RSEM_ALIGNMENT_EXPRESSION.out.rsem_stats,
                QUALITY_STATISTICS.out.quality_stats,
                PICARD_COLLECTRNASEQMETRICS.out.picard_metrics)

  // If gen_org human
  if ("${params.gen_org}" == 'human'){
    // Step 7: GATK Coverage Stats
      // CTP
        GATK_DEPTHOFCOVERAGE_CTP(PICARD_SORTSAM.out.bam, PICARD_SORTSAM.out.bai, params.ctp_genes)
        FORMAT_GATK_CTP(GATK_DEPTHOFCOVERAGE_CTP.out.txt, params.ctp_genes)
        COVCALC_GATK_CTP(FORMAT_GATK_CTP.out.txt, "CTP")

      // PROBES
        GATK_DEPTHOFCOVERAGE_PROBES(PICARD_SORTSAM.out.bam, PICARD_SORTSAM.out.bai, params.probes)
        FORMAT_GATK_PROBES(GATK_DEPTHOFCOVERAGE_PROBES.out.txt, params.probes)
        COVCALC_GATK_PROBES(FORMAT_GATK_CTP.out.txt, "PROBES")

  }
}
```

The above is the `rnaseq.nf` workflow file. A workflow is the combination of Nextflow modules and processes into a logical flow of analytical steps. Note that the terms workflow and pipeline are interchangeable. 

Line 1: is the shebang that specifies that this is a Nextflow script. 

Line 2: establishes that Nextflow DSL2 (domain specific language 2) is used. DSL2 is an expanded version of Nextflow, which allows for the use of modules in the workflow code. This is a required Statement. 

Lines 5-21: import the modules for the workflow. The import syntax relies on the verb `include`, which is followed by curly brackets and the name of a process, and the location of the module file in which the process resides. It is best practice to import all required processes from a module file in one statement, e.g.,   
```
include {PICARD_ADDORREPLACEREADGROUPS;  
         PICARD_REORDERSAM;  
         PICARD_COLLECTRNASEQMETRICS;  
         PICARD_SORTSAM} from '../modules/picard'  
``` 

Where a semicolon “;” separates process names, and the `from` verb outside the closing bracket specifies the relative path to the module `.nf` file contains the process. Notice that Nextflow will resolve the extension for the module, and you do not need to specify `.nf`.  

NOTE: Nextflow can run a named process only once, and if require the use of a process multiple times, you must alias the name of that process.  For example: 
```
include {PROCESS; 
        PROCESS as ANOTHER_PROCESS; 
        PROCESS as YET_ANOTHER_PROCESS} from ‘../modules/my_module”
```

The above syntax will allow you to use said `PROCESS` three times, once for each name or aliased name. That is `PROCESS` can be used once, `ANOTHER_PROCESS` can be used once, and `YET_ANOTHER_PROCESS` can be used once.  

Lines 24-27: provide the syntax for outputting the help documentation, when `help` is specificed in the `nextflow run` statement. This is a required code block. 

Line 30: emits a log for the run. This is a required statement.  

Lines 33-38 contain a logic block for dealing with SE vs PE inputs. If data are paired, 2 files are expected to match a sampleID string, if data are single end, only 1 file is expected. 

This line: 
`read_ch = Channel.fromFilePairs("${params.sample_folder}/*${params.extension}",checkExists:true, size:1 )` 
sets the variable `read_ch` to a tuple that contains the [`sampleID`, `Read 1 file path`].  

This line: 
`read_ch = Channel.fromFilePairs("${params.sample_folder}/${params.pattern}${params.extension}",checkExists:true )` 
sets the variable `read_ch` to a tuple that contains the [`sampleID`, `Read 1 file path`, `Read 2 file path`].  

This is the expected way to import sequence data to a workflow. 

Lines 41: checks if `read_ch` has files. If the user specified an empty directory, or a directory without fastq files, or did not set the proper matching string or file ending, this line gracefully exits the pipeline with an error message. This is a required line. 

Line 44: deals with setting a reference data parameter. 

Line 47-87: is the main workflow. 

The workflow consists of linking process calls: 

For example: `QUALITY_STATISTICS(read_ch)` calls the process outlined in the section above. The output from this chanel is specified by the `emit` statement(s) within the process: `QUALITY_STATISTICS.out.trimmed_fastq`. That output is used as the input for the next process: `RSEM_ALIGNMENT_EXPRESSION(QUALITY_STATISTICS.out.trimmed_fastq, rsem_ref_files)`. The linking of process, output to input to output to input etc. is continued until all required computational steps are included in the workflow. 

A few additional notes on this workflow, and workflow standards in general: 

Line 56:  `READ_GROUPS(QUALITY_STATISTICS.out.trimmed_fastq, "picard")`
This passed the `trimmed_fastq` from `QUALITY_STATISTICS` to `READ_GROUPS`, but also passed the string `"picard"` as an input. This type of string addition allows for flexible logic and commands in the `READ_GROUPS` (and other) processes. See additional notes in the module section above on using strings are variables within the process itself. 

Line 74: is a logic block that preforms different processes if a pipeline is run with `"${params.gen_org}" == 'human'`. The use of logic blocks of this nature provides flexibility to the workflow when multiple differing sets of related analyses are required based on species, strain or other analysis factors. 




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
9. Ensure all reference files are deposited in `/projects/omics_share` in the appropriate way. 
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