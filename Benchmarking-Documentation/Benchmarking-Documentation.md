# Benchmarking Documentation 

A clean copy of the benchmarking run scripts and directory structure is located here: `/projects/omics_share/meta/benchmarking/CLEAN_BENCHMARK_FOLDERS` 

To run all jobs, copy this folder to `./RUNTIME_FOLDERS` and run the script `start_all_runs.sh` 

## Notes on the generation of individual datasets: 

### [WES](WES-Benchmarking/WES-Benchmarking)  
### [WGS](WGS-Benchmarking/WGS-Benchmarking)  
### [RNA](RNA-Benchmarking/RNA-Benchmarking)  
### [RRBS](RRBS-Benchmarking/RRBS-Benchmarking)  
### [ATAC](ATAC-Benchmarking/ATAC-Benchmarking)  
### [ChIP](ChIP-Benchmarking/ChIP-Benchmarking)   



<!---
MWL NOTE: Turned off until HTML support can be worked out. 
## Run time summaries for benchmark data: 

### WES

WES is simulated at ~60X coverage for each WES array. The following are Nextflow run reports from the WGS pipeline.

#### [WES - Mouse](RunTimes/mouse_wes_report.html)   
#### [WES - Human](RunTimes/human_wes_report.html)   

### WGS

WGS is simulated at ~10X coverage for each species. The following are Nextflow run reports from the WES pipeline.

#### [WGS - Mouse](RunTimes/mouse_wgs_report.html)  
#### [WGS - Human](RunTimes/human_wgs_report.html)  

### RNA

There are two RNA samples run concurrently during benchmarking: 1million reads, and 30millions reads. The following are Nextflow run reports from the RNAseq pipeline.

#### [RNA - Mouse](RunTimes/mouse_rnaseq_report.html)  
#### [RNA - Human](RunTimes/human_rnaseq_report.html)   