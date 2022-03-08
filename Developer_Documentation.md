# Developer Information
The rest of this section is dedicated to the developer. If you look at the root directory of the repository you will see:
 
## Brief Description of Folders:
`bin`: this folder holds scripts that are shared among pipelines or specific to pipelins. These scripts are typically python, pearl, or other languages that will be accessed by various containers.  

`config`: this folder holds all of the pipleine.config files. These config files hold the default values for the pipeline and are a good place to see what parameter values are named or set to.  

`modules`: this folder holds the module.nf files. These files are such as gatk.nf where processes with their specified containers and publish directories reside.  

… to be continued …



## Example Module Process (`modules/quality_stats.nf`)

As you can see the process is called QUALITY_STATISTICS. By convention the process is in all capital letters. The tag for this process is the sampleID which is part of the input (line 14-15).  Next, we define the values to be used by the Slurm process, e.g., the number of cpus, the memory (RAM), the time wall, and the cluster options. This information could be defined elsewhere, but we put it here so that these processes are as immutable and reproducible as possible.  

On line 10 we define the container to be used by the process. In this case we are using an image made in house, though it is preferable to use an image from docker hub or quay.io. If this container does not already exist in the “cache” then the container will be pulled and stored. If the container already exists, then it will just point at that container. The cache location is defined in the global nextflow.config file as “/projects/omics_share/meta/containers”.  

On line 12 we see the publishDir being defined. This utilizes two options in the global nextflow.config: params.pubdir and params.organize_by. The former (params.pubdir) is the location that the output files of interest will be copied to. By default, the directory is set to ../*pipeline_name* where *pipeline_name* is the name of your pipeline. This simply makes a folder in the directory above the repo folder you pulled and is named after the pipeline of interest. We highly suggest using “--pubdir /path/to/place/with/lots/of/space” where /path/to/place/with/lots/of/space is the directory where you have plenty of storage. In the scripts in the run_scripts folder has this parameter stated and ready for editing.  

The second option organize_by is default set to “sample” so that each output folder is organized as the sampleID and all subsequent analysis outputs for said sample are stored in the folder. The alternative option is to set this to “analysis” where each analysis will have a folder and each samples output for said analysis will be put in that folder. For example, after trimming the sequences you may want a single folder with all of the trimmed sequences rather than a dozen folders that you need to crawl through for the trimmed sequences.  

Intermediate files do not always need to be saved. For this reason, we are working on a way to optionally save these files. This will be sent with the next release. For now, we provide cleanup statements.  

On line 14 we see the inputs. The inputs are typically tuples with a sampleID which is a value, followed by the file(s) of interest. In general, we try to keep it to one file per input so that parsing/decision making stays transparent. In this rare case we have a reads channel that may be paired end or single end; thus, we allow for either and the parsing occurs through a decision in the script section (see line 24-31). We will discuss this decision later.  

The output section (line 17-18) describes the outputs. Again, we prefer output to be a tuple with sampleID and a single file of interest where possible, though this is not always the case. Using the “emit” argument at the end of the output allows us to utilize a simple syntax in the “workflow” so that information is transparently passed from one process to another. The syntax is simply “PROCESS_NAME.out.emit_name” where PROCESS_NAME is the name of the process, followed by “out”, and then “emit_name” which is what you named the output. In this case to get the trimmed fastq files we would say “QUALITY_STATISTICS.out.trimmed_fastq”. We will look at this more when we look at workflows.  

Next, we get to the “script” section on line 21. This section is where our code will be called, and final decision trees will be implemented. The code to be called is dependent on the container that is to be used. In our case it is a python 2.7 container with all dependencies already present. The “log.info” simply adds the information to the “.nextflow.log” as well as the “slurm-*jobid*.out” files. We then see that there is a short decision tree that is decided based on “params.read_type”. In this case this parameter is set in the “config/*pipeline_name*.config” where pipeline_name is the name of the pipeline you intend to run. Most decisions for a pipeline will be made inside of the pipeline specific config. Relatively few decisions are made in the global nextflow.config.
In the decision process we see that we set a variable (inputfq) to be used in the final script. Therefore, we can easily use either a paired end channel or a single end channel.  

The true script to be run is line 33-35. It starts and ends with three sets of double quotes (“””) this is important because the double quotes allow us to use our variables inside of the script. If we use three single quotes (‘’’) instead of the double quotes the variables will not be accessible, but the code will compile and then break at execution, so be careful! Variables in a script should be written with a dollar sign and closed in brackets. E.g., ${params.variable} or ${variable}. This also makes it possible to call scripts or reference files from the bin folder or from the local environment.  

This concludes how processes should be set up by convention. It is not to say that there are exceptions. But this is best practice.



## Example Pipeline Workflow (`workflows/rnaseq.nf`)
 

A workflow is the ultimate expression of nextflow modules/processes. The workflow at its core is the pipeline. In the first line we have a shebang that states this document is to be used with nextflow. The following line (2) is where we define that we will be using Nextflows DSL2 (domain specific language 2). This is extremely important as it is DSL2 that allows us to modularize our code.  

The following section (line 4-11) is where we import modules. The syntax is simlple here where you use the “include” statement followed by curly brackets and the name of a process from the module file you want to bring in. You separate the processes to be brought in with a semicolon “;”. Next, use the “from” statement and end with the relative path to the .nf file that the process lives. Notice that Nextflow will resolve the extension for the module.  

Note, if you need to use a process multiple times you will need to alias the process. This means that you state something such as “include {PROCESS; PROCESS as ANOTHER_PROCESS; PROCESS as YET_ANOTHER_PROCESS} from ‘../modules/my_module”. This will allow you to use said process three times so long as you use the alias names. E.g. PROCESS can be used once, ANOTHER_PROCESS can be used once, and YET_ANOTHER_PROCESS can be used once.  

Next, we create our main channel for the analysis (line 13-19). If the params.read_type is set to paired end (PE) then the system will match files based on a pattern *_R{1,2}_* where we are pairing samples such as abc_R1_001 and abc_R2_001. In future releases this pattern will be controlled from the pipeline config. As of now the default is to assume _R1_ is the forward read and _R2_ is the reverse read. If single end is chosen, then each file will be treated as an independent sample.  


