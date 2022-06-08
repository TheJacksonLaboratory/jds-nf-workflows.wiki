# RRBS Benchmark Testing

Two RRBS simulation tools were tested: 

1. [RRBSsim](https://github.com/xwBio/RRBSsim)
2. [Sherman](https://www.bioinformatics.babraham.ac.uk/projects/sherman/)

In testing these tools:  
1. RRBSsim produced highly duplicated (~90%) libraries, and proved difficult to validate. This tool would be prefered if simulation is attempted again. 
2. Sherman does not provide a 'truth set' output, and proved difficult to validate the resulting methylation calls. 

Therefore, simulation tools were abandoned and the pipeline was tested against published results. These data were obtained from GEO and SRA. Accession numbers are noted below.

# Library Load


```R
library(dplyr)
library(ggplot2)
library(tidyr)
library(stringr)
library(data.table)
```

    
    Attaching package: ‘dplyr’
    
    
    The following objects are masked from ‘package:stats’:
    
        filter, lag
    
    
    The following objects are masked from ‘package:base’:
    
        intersect, setdiff, setequal, union
    
    
    
    Attaching package: ‘data.table’
    
    
    The following objects are masked from ‘package:dplyr’:
    
        between, first, last
    
    


# Mouse RRBS

Dataset 1: 

GEO Data was taken from: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM4626846

SRA reads were taken from: https://www.ncbi.nlm.nih.gov/sra?term=SRX8582110

Note 1 : The calls from the NXF pipeline are +1 bp relative to the published GEO data.
Note 2 : The above data used bismark for alignment, and methyldackel for calls. It is therefore not 1:1 with our method. These data are kept in case we eventually try methyldackel. 

Dataset 2: 

GEO Data was taken from: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM3940770

SRA reads were taken from: https://www.ncbi.nlm.nih.gov/sra?term=SRR9681755

Note 1 : Compairing The GEO results, to primary testing showed that Bismark Deduplication was not used prior to methylation extraction. 



## Truth Set


```R
Mm_RRBS_truth <- read.table('/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RRBS/SRA/GSM3940770_RRBS-Control-3W-WK-6.bismark.cov', 
                            skip = 1, 
                            col.names = c('Chrom', 'Start', 'End', 'Meth_Perc', 'score_1', 'score_2'))

```


```R
head(Mm_RRBS_truth)
```


<table class="dataframe">
<caption>A data.frame: 6 × 6</caption>
<thead>
	<tr><th></th><th scope=col>Chrom</th><th scope=col>Start</th><th scope=col>End</th><th scope=col>Meth_Perc</th><th scope=col>score_1</th><th scope=col>score_2</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>chr19</td><td>3079679</td><td>3079679</td><td> 91.80328</td><td>112</td><td>10</td></tr>
	<tr><th scope=row>2</th><td>chr19</td><td>3079682</td><td>3079682</td><td>100.00000</td><td>122</td><td> 0</td></tr>
	<tr><th scope=row>3</th><td>chr19</td><td>3079728</td><td>3079728</td><td>100.00000</td><td>121</td><td> 0</td></tr>
	<tr><th scope=row>4</th><td>chr19</td><td>3079791</td><td>3079791</td><td> 41.66667</td><td> 50</td><td>70</td></tr>
	<tr><th scope=row>5</th><td>chr19</td><td>3079909</td><td>3079909</td><td>100.00000</td><td> 33</td><td> 0</td></tr>
	<tr><th scope=row>6</th><td>chr19</td><td>3079916</td><td>3079916</td><td> 60.60606</td><td> 20</td><td>13</td></tr>
</tbody>
</table>




```R
Mm_RRBS_truth$Chrom<-gsub("chr","",as.character(Mm_RRBS_truth$Chrom))
```


```R
head(Mm_RRBS_truth)
```


<table class="dataframe">
<caption>A data.frame: 6 × 6</caption>
<thead>
	<tr><th></th><th scope=col>Chrom</th><th scope=col>Start</th><th scope=col>End</th><th scope=col>Meth_Perc</th><th scope=col>score_1</th><th scope=col>score_2</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>19</td><td>3079679</td><td>3079679</td><td> 91.80328</td><td>112</td><td>10</td></tr>
	<tr><th scope=row>2</th><td>19</td><td>3079682</td><td>3079682</td><td>100.00000</td><td>122</td><td> 0</td></tr>
	<tr><th scope=row>3</th><td>19</td><td>3079728</td><td>3079728</td><td>100.00000</td><td>121</td><td> 0</td></tr>
	<tr><th scope=row>4</th><td>19</td><td>3079791</td><td>3079791</td><td> 41.66667</td><td> 50</td><td>70</td></tr>
	<tr><th scope=row>5</th><td>19</td><td>3079909</td><td>3079909</td><td>100.00000</td><td> 33</td><td> 0</td></tr>
	<tr><th scope=row>6</th><td>19</td><td>3079916</td><td>3079916</td><td> 60.60606</td><td> 20</td><td>13</td></tr>
</tbody>
</table>



## NXF Calls


```R
Mm_RRBS_nxf <- read.table('/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/RRBS_mouse_nxf_bench/SRR9681755/bismark_results/SRR9681755_val_1_bismark_bt2_pe.bismark.cov', 
                            skip = 1, 
                            col.names = c('Chrom', 'Start', 'End', 'Meth_Perc', 'score_1', 'score_2'))
```


```R
head(Mm_RRBS_nxf)
```


<table class="dataframe">
<caption>A data.frame: 6 × 6</caption>
<thead>
	<tr><th></th><th scope=col>Chrom</th><th scope=col>Start</th><th scope=col>End</th><th scope=col>Meth_Perc</th><th scope=col>score_1</th><th scope=col>score_2</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>1</td><td>3014742</td><td>3014742</td><td>100</td><td> 5</td><td>0</td></tr>
	<tr><th scope=row>2</th><td>1</td><td>3014865</td><td>3014865</td><td>  0</td><td> 0</td><td>6</td></tr>
	<tr><th scope=row>3</th><td>1</td><td>3014929</td><td>3014929</td><td>100</td><td> 7</td><td>0</td></tr>
	<tr><th scope=row>4</th><td>1</td><td>3014975</td><td>3014975</td><td>100</td><td> 7</td><td>0</td></tr>
	<tr><th scope=row>5</th><td>1</td><td>3020689</td><td>3020689</td><td>100</td><td>10</td><td>0</td></tr>
	<tr><th scope=row>6</th><td>1</td><td>3020690</td><td>3020690</td><td>100</td><td> 6</td><td>0</td></tr>
</tbody>
</table>



## Join Calls


```R
joined_Mm_calls <- dplyr::left_join(Mm_RRBS_truth, Mm_RRBS_nxf, by=c('Chrom', 'Start', 'End'))
```


```R
head(joined_Mm_calls)
```


<table class="dataframe">
<caption>A data.frame: 6 × 9</caption>
<thead>
	<tr><th></th><th scope=col>Chrom</th><th scope=col>Start</th><th scope=col>End</th><th scope=col>Meth_Perc.x</th><th scope=col>score_1.x</th><th scope=col>score_2.x</th><th scope=col>Meth_Perc.y</th><th scope=col>score_1.y</th><th scope=col>score_2.y</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>19</td><td>3079679</td><td>3079679</td><td> 91.80328</td><td>112</td><td>10</td><td> 91.59664</td><td>109</td><td>10</td></tr>
	<tr><th scope=row>2</th><td>19</td><td>3079682</td><td>3079682</td><td>100.00000</td><td>122</td><td> 0</td><td>100.00000</td><td>119</td><td> 0</td></tr>
	<tr><th scope=row>3</th><td>19</td><td>3079728</td><td>3079728</td><td>100.00000</td><td>121</td><td> 0</td><td>100.00000</td><td>119</td><td> 0</td></tr>
	<tr><th scope=row>4</th><td>19</td><td>3079791</td><td>3079791</td><td> 41.66667</td><td> 50</td><td>70</td><td> 42.37288</td><td> 50</td><td>68</td></tr>
	<tr><th scope=row>5</th><td>19</td><td>3079909</td><td>3079909</td><td>100.00000</td><td> 33</td><td> 0</td><td>100.00000</td><td> 32</td><td> 0</td></tr>
	<tr><th scope=row>6</th><td>19</td><td>3079916</td><td>3079916</td><td> 60.60606</td><td> 20</td><td>13</td><td> 59.37500</td><td> 19</td><td>13</td></tr>
</tbody>
</table>




```R
samp <- sample(nrow(joined_Mm_calls), 10000, replace = FALSE)

random_10000 <- joined_Mm_calls[samp,]
```


```R
plot(random_10000$Meth_Perc.x, random_10000$Meth_Perc.y, xlab = 'GEO Dataset', ylab = 'NXF Pipeline', main = 'Mouse Test Data')
```


    
![png](output_18_0.png)
    


# Human RRBS

GEO Data was taken from: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM4082740

SRA reads were taken from: https://www.ncbi.nlm.nih.gov/sra?term=SRX6862244 

Note 1 : Compairing The GEO results, to primary testing showed that Bismark Deduplication was not used prior to methylation extraction. 

## Truth Set


```R
Hs_RRBS_truth <- read.table('/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/RRBS/SRA/GSM4082740_281_W766F_father_ICSI-ET.CpG.bismark.cov', 
                            skip = 1, 
                            col.names = c('Chrom', 'Start', 'End', 'Meth_Perc', 'count_1', 'count_2'))
```


```R
head(Hs_RRBS_truth)
```


<table class="dataframe">
<caption>A data.frame: 6 × 6</caption>
<thead>
	<tr><th></th><th scope=col>Chrom</th><th scope=col>Start</th><th scope=col>End</th><th scope=col>Meth_Perc</th><th scope=col>count_1</th><th scope=col>count_2</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>chr19</td><td>103586</td><td>103586</td><td> 96.61017</td><td>57</td><td> 2</td></tr>
	<tr><th scope=row>2</th><td>chr19</td><td>103660</td><td>103660</td><td> 80.00000</td><td> 8</td><td> 2</td></tr>
	<tr><th scope=row>3</th><td>chr19</td><td>103661</td><td>103661</td><td> 91.93548</td><td>57</td><td> 5</td></tr>
	<tr><th scope=row>4</th><td>chr19</td><td>103674</td><td>103674</td><td> 90.00000</td><td> 9</td><td> 1</td></tr>
	<tr><th scope=row>5</th><td>chr19</td><td>103675</td><td>103675</td><td> 82.25806</td><td>51</td><td>11</td></tr>
	<tr><th scope=row>6</th><td>chr19</td><td>103690</td><td>103690</td><td>100.00000</td><td>10</td><td> 0</td></tr>
</tbody>
</table>



## NXF Set


```R
Hs_RRBS_nxf <- read.table('/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/RESULTS/RRBS_human_nxf_bench/SRR10133746/bismark_results/SRR10133746_val_1_bismark_bt2_pe.bismark.cov', 
                            skip = 1, 
                            col.names = c('Chrom', 'Start', 'End', 'Meth_Perc', 'count_1', 'count_2'))
```

## Join Datasets


```R
joined_Hs_calls <- dplyr::left_join(Hs_RRBS_truth, Hs_RRBS_nxf, by=c('Chrom', 'Start', 'End'))
```


```R
samp <- sample(nrow(joined_Hs_calls), 10000, replace = FALSE)

random_10000 <- joined_Hs_calls[samp,]
```


```R
plot(random_10000$Meth_Perc.x, random_10000$Meth_Perc.y, xlab = 'GEO Dataset', ylab = 'NXF Pipeline', main = 'Human Test Data')
```


    
![png](output_29_0.png)
    



```R

```
