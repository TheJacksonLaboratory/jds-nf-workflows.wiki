# ATAC Benchmark Testing

The availablity of ATAC data simulators was lacking, and/or too challenging to quickly use. 

As a baseline benchmark, prior results were used to compare against. Some differences are expected due to version changes, but overall such changes should be minimal. 

# Library Load


```R
library(rtracklayer)
library(dplyr)
library(ggplot2)
library(tidyr)
library(stringr)
```

# Mouse

Intersect 'Truth' against 'Test'


```
bedtools intersect -wa -wb \
-a /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/ATAC/prior_results/129S1/1054-L_GT20_03811_TCCTGAGC-CTAAGCCT_cat_peaks_countMatrix.mm10.bed \
-b /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/129S1/1054-L_GT20_03811_TCCTGAGC-CTAAGCCT_cat/1054-L_GT20_03811_TCCTGAGC-CTAAGCCT_cat_peaks_countMatrix.mm10.bed \
> /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/129S1_truth_inter_new.bed

bedtools intersect -wa -wb \
-a /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/ATAC/prior_results/AJ/1033-L_GT20_03812_TACGCTGC-CTCTCTAT_cat_peaks_countMatrix.mm10.bed \
-b /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/AJ/1033-L_GT20_03812_TACGCTGC-CTCTCTAT_cat/1033-L_GT20_03812_TACGCTGC-CTCTCTAT_cat_peaks_countMatrix.mm10.bed \
> /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/AJ_truth_inter_new.bed

bedtools intersect -wa -wb \
-a /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/ATAC/prior_results/B6/1011-L_GT20_03816_TACGCTGC-AAGGAGTA_cat_peaks_countMatrix.mm10.bed \
-b /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/B6/1011-L_GT20_03816_TACGCTGC-AAGGAGTA_cat/1011-L_GT20_03816_TACGCTGC-AAGGAGTA_cat_peaks_countMatrix.mm10.bed \
> /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/B6_truth_inter_new.bed

bedtools intersect -wa -wb \
-a /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/ATAC/prior_results/CAST/1019-L_GT20_02595_AGGCAGAA-ACTGCATA_cat_peaks_countMatrix.mm10.bed \
-b /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/CAST/1019-L_GT20_02595_AGGCAGAA-ACTGCATA_cat/1019-L_GT20_02595_AGGCAGAA-ACTGCATA_cat_peaks_countMatrix.mm10.bed \
> /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/CAST_truth_inter_new.bed

bedtools intersect -wa -wb \
-a /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/ATAC/prior_results/NOD/1377-L_GT20_05343_CGAGGCTG-TCGACTAG_cat_peaks_countMatrix.mm10.bed \
-b /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/NOD/1377-L_GT20_05343_CGAGGCTG-TCGACTAG_cat/1377-L_GT20_05343_CGAGGCTG-TCGACTAG_cat_peaks_countMatrix.mm10.bed \
> /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/NOD_truth_inter_new.bed

bedtools intersect -wa -wb \
-a /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/ATAC/prior_results/NZO/1136-L_GT20_05352_AAGAGGCA-TTCTAGCT_cat_peaks_countMatrix.mm10.bed \
-b /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/NZO/1136-L_GT20_05352_AAGAGGCA-TTCTAGCT_cat/1136-L_GT20_05352_AAGAGGCA-TTCTAGCT_cat_peaks_countMatrix.mm10.bed \
> /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/NZO_truth_inter_new.bed

bedtools intersect -wa -wb \
-a /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/ATAC/prior_results/PWK/1035-L_GT20_02600_AGGCAGAA-CTAAGCCT_cat_peaks_countMatrix.mm10.bed \
-b /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/PWK/1035-L_GT20_02600_AGGCAGAA-CTAAGCCT_cat/1035-L_GT20_02600_AGGCAGAA-CTAAGCCT_cat_peaks_countMatrix.mm10.bed \
> /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/PWK_truth_inter_new.bed

bedtools intersect -wa -wb \
-a /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/ATAC/prior_results/WSB/1160-L_GT20_04910_TCCTGAGC-TCGACTAG_cat_peaks_countMatrix.mm10.bed \
-b /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/WSB/1160-L_GT20_04910_TCCTGAGC-TCGACTAG_cat/1160-L_GT20_04910_TCCTGAGC-TCGACTAG_cat_peaks_countMatrix.mm10.bed \
> /projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/WSB_truth_inter_new.bed
```


```R
s129S1_data_results <- read.table('/projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/129S1_truth_inter_new.bed',
                                  col.names = c('Chrom_Truth', 'Start_Truth', 'End_Truth', 'Count_Truth', 'Length_Truth', 'Chrom_Test', 'Start_Test', 'End_Test', 'Count_Test', 'Length_Test'))

AJ_data_results <- read.table('/projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/AJ_truth_inter_new.bed',
                              col.names = c('Chrom_Truth', 'Start_Truth', 'End_Truth', 'Count_Truth', 'Length_Truth', 'Chrom_Test', 'Start_Test', 'End_Test', 'Count_Test', 'Length_Test'))

B6_data_results <- read.table('/projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/B6_truth_inter_new.bed',
                              col.names = c('Chrom_Truth', 'Start_Truth', 'End_Truth', 'Count_Truth', 'Length_Truth', 'Chrom_Test', 'Start_Test', 'End_Test', 'Count_Test', 'Length_Test'))

CAST_data_results <- read.table('/projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/CAST_truth_inter_new.bed',
                                col.names = c('Chrom_Truth', 'Start_Truth', 'End_Truth', 'Count_Truth', 'Length_Truth', 'Chrom_Test', 'Start_Test', 'End_Test', 'Count_Test', 'Length_Test'))

NOD_data_results <- read.table('/projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/NOD_truth_inter_new.bed',
                               col.names = c('Chrom_Truth', 'Start_Truth', 'End_Truth', 'Count_Truth', 'Length_Truth', 'Chrom_Test', 'Start_Test', 'End_Test', 'Count_Test', 'Length_Test'))

NZO_data_results <- read.table('/projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/NZO_truth_inter_new.bed',
                               col.names = c('Chrom_Truth', 'Start_Truth', 'End_Truth', 'Count_Truth', 'Length_Truth', 'Chrom_Test', 'Start_Test', 'End_Test', 'Count_Test', 'Length_Test'))

PWK_data_results <- read.table('/projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/PWK_truth_inter_new.bed',
                               col.names = c('Chrom_Truth', 'Start_Truth', 'End_Truth', 'Count_Truth', 'Length_Truth', 'Chrom_Test', 'Start_Test', 'End_Test', 'Count_Test', 'Length_Test'))

WSB_data_results <- read.table('/projects/compsci/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/ATAC_mouse_nxf_bench/WSB_truth_inter_new.bed',
                               col.names = c('Chrom_Truth', 'Start_Truth', 'End_Truth', 'Count_Truth', 'Length_Truth', 'Chrom_Test', 'Start_Test', 'End_Test', 'Count_Test', 'Length_Test'))

```


```R
plot(s129S1_data_results$Count_Truth, s129S1_data_results$Count_Test, xlab = 'Original Analysis', ylab = 'NXF Pipeline', main = '129S1 Test Data',  xlim = c(0,2000), ylim = c(0, 2000))
```


    
![png](output_6_0.png)
    



```R
plot(AJ_data_results$Count_Truth, AJ_data_results$Count_Test, xlab = 'Original Analysis', ylab = 'NXF Pipeline', main = 'AJ Test Data',  xlim = c(0,2000), ylim = c(0, 2000))
```


    
![png](output_7_0.png)
    



```R
plot(B6_data_results$Count_Truth, B6_data_results$Count_Test, xlab = 'Original Analysis', ylab = 'NXF Pipeline', main = 'B6 Test Data',  xlim = c(0,2000), ylim = c(0, 2000))
```


    
![png](output_8_0.png)
    



```R
plot(CAST_data_results$Count_Truth, CAST_data_results$Count_Test, xlab = 'Original Analysis', ylab = 'NXF Pipeline', main = 'CAST Test Data',  xlim = c(0,2000), ylim = c(0, 2000))
```


    
![png](output_9_0.png)
    



```R
plot(NOD_data_results$Count_Truth, NOD_data_results$Count_Test, xlab = 'Original Analysis', ylab = 'NXF Pipeline', main = 'NOD Test Data',  xlim = c(0,2000), ylim = c(0, 2000))
```


    
![png](output_10_0.png)
    



```R
plot(NZO_data_results$Count_Truth, NZO_data_results$Count_Test, xlab = 'Original Analysis', ylab = 'NXF Pipeline', main = 'NZO Test Data',  xlim = c(0,2000), ylim = c(0, 2000))
```


    
![png](output_11_0.png)
    



```R
plot(PWK_data_results$Count_Truth, PWK_data_results$Count_Test, xlab = 'Original Analysis', ylab = 'NXF Pipeline', main = 'PWK Test Data',  xlim = c(0,2000), ylim = c(0, 2000))
```


    
![png](output_12_0.png)
    



```R
plot(WSB_data_results$Count_Truth, WSB_data_results$Count_Test, xlab = 'Original Analysis', ylab = 'NXF Pipeline', main = 'WSB Test Data',  xlim = c(0,2000), ylim = c(0, 2000))
```


    
![png](output_13_0.png)
    


# Human

Adjust the count matrix to bed format - 'Truth'  

```
tail -n +3 /projects/compsci/omics_share/human/GRCh38/supporting_files/benchmarking_data/ATAC/prior_results/Islet10_ATAC_001_R1.fastq.gz_peaks_countMatrix.txt \
| awk -F $'\\t' 'BEGIN {OFS = FS} { print $2, $3, $4, $7, $6 }' \
> /projects/compsci/omics_share/human/GRCh38/supporting_files/benchmarking_data/ATAC/prior_results/Islet10_ATAC_001_R1.fastq.gz_peaks_countMatrix.bed
```

Adjust the count matrix to bed format - 'Test'  

```
tail -n +3 /projects/compsci/omics_share/human/GRCh38/supporting_files/benchmarking_data/RESULTS/ATAC_human_nxf_bench/Islet10_ATAC_001/Islet10_ATAC_001_peaks_countMatrix.txt \
| awk -F $'\\t' 'BEGIN {OFS = FS} { print $2, $3, $4, $7, $6 }' \
> /projects/compsci/omics_share/human/GRCh38/supporting_files/benchmarking_data/RESULTS/ATAC_human_nxf_bench/Islet10_ATAC_001/Islet10_ATAC_001_peaks_countMatrix.bed
```

Intersect 'Truth' against 'Test'  

```
bedtools intersect -r -f 0.9 -wa -wb \
-a /projects/compsci/omics_share/human/GRCh38/supporting_files/benchmarking_data/ATAC/prior_results/Islet10_ATAC_001_R1.fastq.gz_peaks_countMatrix.bed \
-b /projects/compsci/omics_share/human/GRCh38/supporting_files/benchmarking_data/RESULTS/ATAC_human_nxf_bench/Islet10_ATAC_001/Islet10_ATAC_001_peaks_countMatrix.bed > /projects/compsci/omics_share/human/GRCh38/supporting_files/benchmarking_data/RESULTS/ATAC_human_nxf_bench/Islet10_truth_inter_new.bed
```


```R
human_data_results = read.table('/projects/compsci/omics_share/human/GRCh38/supporting_files/benchmarking_data/RESULTS/ATAC_human_nxf_bench/Islet10_truth_inter_new.bed',
                     col.names = c('Chrom_Truth', 'Start_Truth', 'End_Truth', 'Count_Truth', 'Length_Truth', 'Chrom_Test', 'Start_Test', 'End_Test', 'Count_Test', 'Length_Test'))
```


```R
plot(human_data_results$Count_Truth, human_data_results$Count_Test, xlab = 'Original Analysis', ylab = 'NXF Pipeline', main = 'Human Test Data')
```


    
![png](output_17_0.png)
    
