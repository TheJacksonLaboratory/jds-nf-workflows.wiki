
## How to develop and add a new pipeline to this repository. 

1. Create a new branch with the pipeline name as the branch name.
2. Checkout branch. 
3. Add new `*.nf` file in `workflows/`, where `*` is the name of pipeline. 
4. Add new `*.config` file in `config/`, where `*` is the name of pipeline.
5. Add new `bin/*` directory, where `*` is the name of pipeline.
6. Add new `help/*.nf`, where `*` is the name of pipeline.
7. Add new pipeline logic to `main.nf`
8. Develop new modules and module processes as required. 
    Modules should:   
    - Be universal (not pipeline specific, unless absolutely no other choice).  
    - Be linked to a publicly accessible container.  
    - Contain all options and tool flags, or a method for adding command options should a user require them. 
    - Follow the style and coding conventions outlined above in the module example.
    - Be tested with example data. 

   **NOTE!** Existing modules are intended to be immutable, barring bug-fixes. A justification for changing a module must be provided in the final PR and release notes, or the PR will be rejected. 

9. Develop pipeline, which should:
    - Be flexible with respect to species as needed (i.e., a single pipeline for mouse and human, unless absolutely required for method).
    - Have all parameters within the `config/*.config` file, where `*` is the name of the pipeline.
        - Parameters should have intuitive names, and ideally comments should be used to indicate where parameters are used. 
    - Pipeline specific scripts should be stored in `bin/*`, where `*` is the name of the pipeline. New universal scripts are stored in `bin/shared`
    - Follow the style and coding conventions outlined above in the pipeline example.
    - Be fully tested.  
10. Ensure all reference files are deposited in `/projects/omics_share` in the appropriate way. 
11. Pipeline should be benchmarked with synthetic or real data. 
    - Test data, and notes on how it was generated to be provided and stored in `/projects/omics_share` 
12.  Fully document the pipeline, specifying:
    - pipeline steps. 
    - all workflow input parameters.
    - any special considerations for running the pipeline.
    - expected output.
    - optional output.
    - expected run time (if available).
13.  Provide help documentation in the `help/*.nf` file, where `*` is the name of the pipeline. 
    - Help text for all configuration parameters must be present. 
14.  Update release notes
    - New modules
    - Existing module changes (e.g., tool additions)
    - New pipelines. 
    - Pipeline changes. 
15.  Initial a pull request, and specify reviewers for final code review before merge. 
16.  Pipeline is merged into main, and is released! 