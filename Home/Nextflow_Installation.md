# Nextflow Installation
**Note: the convention for this document is to use the money sign & to delineate bash commands to be entered. Do not enter the money sign. Comments are denoted by hash tags #. Variables to be changed are denoted with brackets < >. Pseudo variables will be in all uppercases.**

**Requirements** = Linux OS, Java, Singularity

Part A: Once on Sumner, request an interactive node (must be on compute node for singularity)
`$ srun -p compute -t 02:00:00 --mem 2G --pty bash`

Part B: Install Nextflow (only needs to be completed once by each user)
`$ module load singularity`

Part C: Go to Home Directory (NOTE: THIS MUST BE THE HOME DIRECTORY)
`$ cd ~`

Part D: Download Nextflow Using Curl
`$ curl -s https://get.nextflow.io/ | bash`

Part E: Test nextflow installation
`$  ~/nextflow run hello`

> Output:
> Ciao world!
> Bonjour world!
> Hello world!
> Hola world!

