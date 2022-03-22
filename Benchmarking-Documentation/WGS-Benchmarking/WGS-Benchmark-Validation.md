# Mouse WGS Comparision

## Library Load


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
    
    


## Import Data

### Truth Set


```R
Mm_WGS_truth <- as.data.frame(fread('/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/WGS/gold_truth_vcf/Mus_musculus.GRCm38_simVar_10x_ALLchr_golden_sorted.vcf'))
colnames(Mm_WGS_truth)[1] <- 'CHROM'

```


```R
nrow(Mm_WGS_truth)
```


2684167



```R
Mm_WGS_truth <- Mm_WGS_truth %>% mutate(CHROM = gsub(pattern = 'chr', replacement = '', CHROM))
```


```R
head(Mm_WGS_truth)
```


<table class="dataframe">
<caption>A data.frame: 6 × 8</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID</th><th scope=col>REF</th><th scope=col>ALT</th><th scope=col>QUAL</th><th scope=col>FILTER</th><th scope=col>INFO</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>1</td><td>3000631</td><td>.</td><td>T</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>2</th><td>1</td><td>3002045</td><td>.</td><td>T</td><td>C</td><td>.</td><td>PASS</td><td>WP=0</td></tr>
	<tr><th scope=row>3</th><td>1</td><td>3003499</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=0</td></tr>
	<tr><th scope=row>4</th><td>1</td><td>3006043</td><td>.</td><td>C</td><td>T</td><td>.</td><td>PASS</td><td>WP=0</td></tr>
	<tr><th scope=row>5</th><td>1</td><td>3006569</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>6</th><td>1</td><td>3006907</td><td>.</td><td>A</td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
</tbody>
</table>



### Test Set


```R
Mm_WGS_test <- read.delim('/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/WGS_mouse_nxf_bench/Mus_musculus.GRCm38_simVar_10x_allChr/Mus_musculus.GRCm38_simVar_10x_allChr_snpsift_finalTable.txt', stringsAsFactors = F)

```


```R
nrow(Mm_WGS_test)
```


2237090



```R
head(Mm_WGS_test)
```


<table class="dataframe">
<caption>A data.frame: 6 × 14</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>REF</th><th scope=col>ALT</th><th scope=col>ID</th><th scope=col>FILTER</th><th scope=col>QUAL</th><th scope=col>FILTER.1</th><th scope=col>AF</th><th scope=col>SNPEFF_FUNCTIONAL_CLASS</th><th scope=col>SNPEFF_GENE_NAME</th><th scope=col>SNPEFF_AMINO_ACID_CHANGE</th><th scope=col>SNPEFF_EFFECT</th><th scope=col>SNPEFF_TRANSCRIPT_ID</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>1</td><td>3000631</td><td>T</td><td>A</td><td></td><td>LowCoverage</td><td>191.64</td><td>LowCoverage</td><td>0.5</td><td>NONE</td><td></td><td></td><td>INTERGENIC</td><td></td></tr>
	<tr><th scope=row>2</th><td>1</td><td>3003499</td><td>G</td><td>A</td><td></td><td>LowCoverage</td><td>350.64</td><td>LowCoverage</td><td>0.5</td><td>NONE</td><td></td><td></td><td>INTERGENIC</td><td></td></tr>
	<tr><th scope=row>3</th><td>1</td><td>3006043</td><td>C</td><td>T</td><td></td><td>LowCoverage</td><td>145.64</td><td>LowCoverage</td><td>0.5</td><td>NONE</td><td></td><td></td><td>INTERGENIC</td><td></td></tr>
	<tr><th scope=row>4</th><td>1</td><td>3006907</td><td>A</td><td>G</td><td></td><td>LowCoverage</td><td>138.64</td><td>LowCoverage</td><td>0.5</td><td>NONE</td><td></td><td></td><td>INTERGENIC</td><td></td></tr>
	<tr><th scope=row>5</th><td>1</td><td>3006972</td><td>A</td><td>G</td><td></td><td>LowCoverage</td><td>215.64</td><td>LowCoverage</td><td>0.5</td><td>NONE</td><td></td><td></td><td>INTERGENIC</td><td></td></tr>
	<tr><th scope=row>6</th><td>1</td><td>3008253</td><td>C</td><td>G</td><td></td><td>LowCoverage</td><td>135.64</td><td>LowCoverage</td><td>0.5</td><td>NONE</td><td></td><td></td><td>INTERGENIC</td><td></td></tr>
</tbody>
</table>




```R
Mm_WGS_test_short <- Mm_WGS_test %>% dplyr::select(CHROM, POS, ID, REF, ALT, QUAL, FILTER) %>% distinct(CHROM, POS, ID, REF, ALT, QUAL, FILTER, .keep_all = TRUE)
```

### Compare Truth to Test


```R
joined_data <- dplyr::left_join(Mm_WGS_truth, Mm_WGS_test_short, by = c('CHROM' = 'CHROM', 'POS' = 'POS'))
```


```R
head(joined_data, n = 15)
```


<table class="dataframe">
<caption>A data.frame: 15 × 13</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID.x</th><th scope=col>REF.x</th><th scope=col>ALT.x</th><th scope=col>QUAL.x</th><th scope=col>FILTER.x</th><th scope=col>INFO</th><th scope=col>ID.y</th><th scope=col>REF.y</th><th scope=col>ALT.y</th><th scope=col>QUAL.y</th><th scope=col>FILTER.y</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>1</td><td>3000631</td><td>.</td><td>T  </td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td><td>  </td><td>T </td><td>A </td><td>191.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>2</th><td>1</td><td>3002045</td><td>.</td><td>T  </td><td>C</td><td>.</td><td>PASS</td><td>WP=0</td><td>NA</td><td>NA</td><td>NA</td><td>    NA</td><td>NA         </td></tr>
	<tr><th scope=row>3</th><td>1</td><td>3003499</td><td>.</td><td>G  </td><td>A</td><td>.</td><td>PASS</td><td>WP=0</td><td>  </td><td>G </td><td>A </td><td>350.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>4</th><td>1</td><td>3006043</td><td>.</td><td>C  </td><td>T</td><td>.</td><td>PASS</td><td>WP=0</td><td>  </td><td>C </td><td>T </td><td>145.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>5</th><td>1</td><td>3006569</td><td>.</td><td>G  </td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td><td>NA</td><td>NA</td><td>NA</td><td>    NA</td><td>NA         </td></tr>
	<tr><th scope=row>6</th><td>1</td><td>3006907</td><td>.</td><td>A  </td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td><td>  </td><td>A </td><td>G </td><td>138.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>7</th><td>1</td><td>3006972</td><td>.</td><td>A  </td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td><td>  </td><td>A </td><td>G </td><td>215.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>8</th><td>1</td><td>3008253</td><td>.</td><td>C  </td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td><td>  </td><td>C </td><td>G </td><td>135.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>9</th><td>1</td><td>3008649</td><td>.</td><td>A  </td><td>C</td><td>.</td><td>PASS</td><td>WP=0</td><td>NA</td><td>NA</td><td>NA</td><td>    NA</td><td>NA         </td></tr>
	<tr><th scope=row>10</th><td>1</td><td>3008781</td><td>.</td><td>A  </td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td><td>  </td><td>A </td><td>G </td><td>136.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>11</th><td>1</td><td>3008970</td><td>.</td><td>AAC</td><td>A</td><td>.</td><td>PASS</td><td>WP=0</td><td>NA</td><td>NA</td><td>NA</td><td>    NA</td><td>NA         </td></tr>
	<tr><th scope=row>12</th><td>1</td><td>3009871</td><td>.</td><td>T  </td><td>G</td><td>.</td><td>PASS</td><td>WP=0</td><td>NA</td><td>NA</td><td>NA</td><td>    NA</td><td>NA         </td></tr>
	<tr><th scope=row>13</th><td>1</td><td>3010151</td><td>.</td><td>A  </td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td><td>  </td><td>A </td><td>G </td><td> 99.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>14</th><td>1</td><td>3010794</td><td>.</td><td>C  </td><td>T</td><td>.</td><td>PASS</td><td>WP=1</td><td>  </td><td>C </td><td>T </td><td>265.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>15</th><td>1</td><td>3011900</td><td>.</td><td>T  </td><td>C</td><td>.</td><td>PASS</td><td>WP=1</td><td>  </td><td>T </td><td>C </td><td>255.64</td><td>LowCoverage</td></tr>
</tbody>
</table>




```R
TP_hits <- joined_data %>% filter(complete.cases(.)) %>% filter(ALT.x == ALT.y) 

# filter cases where the position is called, but the 'ALT' call is wrong. These calls are false positive, as a call was made, but it was incorrect. 
```


```R
head(TP_hits, n = 15)
```


<table class="dataframe">
<caption>A data.frame: 15 × 13</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID.x</th><th scope=col>REF.x</th><th scope=col>ALT.x</th><th scope=col>QUAL.x</th><th scope=col>FILTER.x</th><th scope=col>INFO</th><th scope=col>ID.y</th><th scope=col>REF.y</th><th scope=col>ALT.y</th><th scope=col>QUAL.y</th><th scope=col>FILTER.y</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>1</td><td>3000631</td><td>.</td><td>T</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td><td></td><td>T</td><td>A</td><td>191.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>2</th><td>1</td><td>3003499</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=0</td><td></td><td>G</td><td>A</td><td>350.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>3</th><td>1</td><td>3006043</td><td>.</td><td>C</td><td>T</td><td>.</td><td>PASS</td><td>WP=0</td><td></td><td>C</td><td>T</td><td>145.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>4</th><td>1</td><td>3006907</td><td>.</td><td>A</td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td><td></td><td>A</td><td>G</td><td>138.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>5</th><td>1</td><td>3006972</td><td>.</td><td>A</td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td><td></td><td>A</td><td>G</td><td>215.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>6</th><td>1</td><td>3008253</td><td>.</td><td>C</td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td><td></td><td>C</td><td>G</td><td>135.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>7</th><td>1</td><td>3008781</td><td>.</td><td>A</td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td><td></td><td>A</td><td>G</td><td>136.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>8</th><td>1</td><td>3010151</td><td>.</td><td>A</td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td><td></td><td>A</td><td>G</td><td> 99.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>9</th><td>1</td><td>3010794</td><td>.</td><td>C</td><td>T</td><td>.</td><td>PASS</td><td>WP=1</td><td></td><td>C</td><td>T</td><td>265.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>10</th><td>1</td><td>3011900</td><td>.</td><td>T</td><td>C</td><td>.</td><td>PASS</td><td>WP=1</td><td></td><td>T</td><td>C</td><td>255.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>11</th><td>1</td><td>3012344</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td><td></td><td>G</td><td>A</td><td>286.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>12</th><td>1</td><td>3012377</td><td>.</td><td>C</td><td>T</td><td>.</td><td>PASS</td><td>WP=0</td><td></td><td>C</td><td>T</td><td>118.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>13</th><td>1</td><td>3012598</td><td>.</td><td>T</td><td>C</td><td>.</td><td>PASS</td><td>WP=0</td><td></td><td>T</td><td>C</td><td>179.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>14</th><td>1</td><td>3012643</td><td>.</td><td>T</td><td>G</td><td>.</td><td>PASS</td><td>WP=0</td><td></td><td>T</td><td>G</td><td>353.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>15</th><td>1</td><td>3015081</td><td>.</td><td>C</td><td>T</td><td>.</td><td>PASS</td><td>WP=0</td><td></td><td>C</td><td>T</td><td>133.64</td><td>LowCoverage</td></tr>
</tbody>
</table>




```R
TP <- nrow(TP_hits)
```


```R
FN_hits <- joined_data %>% filter(!complete.cases(.))

```


```R
head(FN_hits)
```


<table class="dataframe">
<caption>A data.frame: 6 × 13</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID.x</th><th scope=col>REF.x</th><th scope=col>ALT.x</th><th scope=col>QUAL.x</th><th scope=col>FILTER.x</th><th scope=col>INFO</th><th scope=col>ID.y</th><th scope=col>REF.y</th><th scope=col>ALT.y</th><th scope=col>QUAL.y</th><th scope=col>FILTER.y</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>1</td><td>3002045</td><td>.</td><td>T  </td><td>C</td><td>.</td><td>PASS</td><td>WP=0</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>2</th><td>1</td><td>3006569</td><td>.</td><td>G  </td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>3</th><td>1</td><td>3008649</td><td>.</td><td>A  </td><td>C</td><td>.</td><td>PASS</td><td>WP=0</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>4</th><td>1</td><td>3008970</td><td>.</td><td>AAC</td><td>A</td><td>.</td><td>PASS</td><td>WP=0</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>5</th><td>1</td><td>3009871</td><td>.</td><td>T  </td><td>G</td><td>.</td><td>PASS</td><td>WP=0</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>6</th><td>1</td><td>3024632</td><td>.</td><td>A  </td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
</tbody>
</table>




```R
FN <- nrow(FN_hits)
```


```R
FP_hits <- dplyr::left_join(Mm_WGS_test,Mm_WGS_truth, by = c('CHROM' = 'CHROM', 'POS' = 'POS')) %>% dplyr::select(CHROM, POS, REF.x, ALT.x, REF.y, ALT.y, FILTER.x, FILTER.y) %>% filter(!complete.cases(.))

```


```R
FP <- nrow(FP_hits) + nrow(joined_data %>% filter(complete.cases(.)) %>% filter(ALT.x != ALT.y))
```


```R
table(TP_hits$FILTER.y)
```


    
               LowCoverage LowCoverage;SnpCluster                   PASS 
                   2217259                    216                    212 



```R
table(FP_hits$FILTER.x)
```


    
    LowCoverage        PASS 
          29441           3 



```R
#Precision = TruePositives / (TruePositives + FalsePositives)

precision = TP / (TP + FP)
```


```R
#Recall = TruePositives / (TruePositives + FalseNegatives)

recall = TP / (TP + FN)
```


```R
round(precision, digits = 4)
```


0.9866



```R
round(recall, digits = 4)
```


0.8264


### NOTE: That while precision is high. The majority of calls are 'LowCoverage'

# Human WGS Comparison

## Import Data

### Truth Set


```R
Hs_WGS_truth <- as.data.frame(fread('/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/WGS/gold_truth_vcf/Homo_sapiens.GRCh38_simVar_10x_ALLchr_golden_sorted.vcf'))

colnames(Hs_WGS_truth)[1] <- 'CHROM'
```


```R
nrow(Hs_WGS_truth)
```


2965993



```R
head(Hs_WGS_truth)
```


<table class="dataframe">
<caption>A data.frame: 6 × 8</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID</th><th scope=col>REF</th><th scope=col>ALT</th><th scope=col>QUAL</th><th scope=col>FILTER</th><th scope=col>INFO</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>chr1</td><td>12665</td><td>.</td><td>C</td><td>CAGTATC</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>2</th><td>chr1</td><td>14767</td><td>.</td><td>C</td><td>G      </td><td>.</td><td>PASS</td><td>WP=0</td></tr>
	<tr><th scope=row>3</th><td>chr1</td><td>15214</td><td>.</td><td>T</td><td>A      </td><td>.</td><td>PASS</td><td>WP=0</td></tr>
	<tr><th scope=row>4</th><td>chr1</td><td>15364</td><td>.</td><td>G</td><td>A      </td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>5</th><td>chr1</td><td>15900</td><td>.</td><td>G</td><td>A      </td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>6</th><td>chr1</td><td>17123</td><td>.</td><td>G</td><td>A      </td><td>.</td><td>PASS</td><td>WP=1</td></tr>
</tbody>
</table>




```R
ind <- duplicated(Hs_WGS_truth[,1:8])
```


```R
table(ind)
```


    ind
      FALSE    TRUE 
    2965700     293 



```R
head(Hs_WGS_truth[ind,])
```


<table class="dataframe">
<caption>A data.frame: 6 × 8</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID</th><th scope=col>REF</th><th scope=col>ALT</th><th scope=col>QUAL</th><th scope=col>FILTER</th><th scope=col>INFO</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1526</th><td>chr1</td><td> 1669007</td><td>.</td><td>A</td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>1758</th><td>chr1</td><td> 1878417</td><td>.</td><td>C</td><td>T</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>3158</th><td>chr1</td><td> 3336712</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>11400</th><td>chr1</td><td>11463573</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>23240</th><td>chr1</td><td>23311086</td><td>.</td><td>A</td><td>T</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>26258</th><td>chr1</td><td>26333715</td><td>.</td><td>T</td><td>C</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
</tbody>
</table>



### Test Set


```R
Hs_WGS_test <- read.delim('/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/RESULTS/WGS_human_nxf_bench/Homo_sapiens.GRCh38_simVar_10x_allChr/Homo_sapiens.GRCh38_simVar_10x_allChr_snpsift_finalTable.txt', stringsAsFactors = F)

```


```R
head(Hs_WGS_test)
```


<table class="dataframe">
<caption>A data.frame: 6 × 45</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID</th><th scope=col>REF</th><th scope=col>ALT</th><th scope=col>QUAL</th><th scope=col>FILTER</th><th scope=col>ANN....ALLELE</th><th scope=col>ANN....EFFECT</th><th scope=col>ANN....IMPACT</th><th scope=col>⋯</th><th scope=col>dbNSFP_Polyphen2_HDIV_score</th><th scope=col>dbNSFP_MutationAssessor_score</th><th scope=col>dbNSFP_phyloP100way_vertebrate</th><th scope=col>dbNSFP_1000Gp3_AF</th><th scope=col>dbNSFP_1000Gp3_AFR_AF</th><th scope=col>dbNSFP_1000Gp3_EUR_AF</th><th scope=col>dbNSFP_1000Gp3_AMR_AF</th><th scope=col>dbNSFP_1000Gp3_EAS_AF</th><th scope=col>dbNSFP_ESP6500_AA_AF</th><th scope=col>dbNSFP_ESP6500_EA_AF</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>⋯</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>chr1</td><td>15214</td><td></td><td>T</td><td>A</td><td>92.64</td><td>LowCoverage</td><td>A</td><td>downstream_gene_variant</td><td>MODIFIER</td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>2</th><td>chr1</td><td>15214</td><td></td><td>T</td><td>A</td><td>92.64</td><td>LowCoverage</td><td>A</td><td>downstream_gene_variant</td><td>MODIFIER</td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>3</th><td>chr1</td><td>15214</td><td></td><td>T</td><td>A</td><td>92.64</td><td>LowCoverage</td><td>A</td><td>downstream_gene_variant</td><td>MODIFIER</td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>4</th><td>chr1</td><td>15214</td><td></td><td>T</td><td>A</td><td>92.64</td><td>LowCoverage</td><td>A</td><td>downstream_gene_variant</td><td>MODIFIER</td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>5</th><td>chr1</td><td>15214</td><td></td><td>T</td><td>A</td><td>92.64</td><td>LowCoverage</td><td>A</td><td>downstream_gene_variant</td><td>MODIFIER</td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>6</th><td>chr1</td><td>15214</td><td></td><td>T</td><td>A</td><td>92.64</td><td>LowCoverage</td><td>A</td><td>intron_variant         </td><td>MODIFIER</td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
</tbody>
</table>




```R
Hs_WGS_test_short <- Hs_WGS_test %>% dplyr::select(CHROM, POS, ID, REF, ALT, QUAL, FILTER) %>% distinct(CHROM, POS, ID, REF, ALT, QUAL, FILTER, .keep_all = TRUE)
```


```R
head(Hs_WGS_test_short)
```


<table class="dataframe">
<caption>A data.frame: 6 × 7</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID</th><th scope=col>REF</th><th scope=col>ALT</th><th scope=col>QUAL</th><th scope=col>FILTER</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>chr1</td><td>15214</td><td>            </td><td>T</td><td>A</td><td> 92.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>2</th><td>chr1</td><td>15364</td><td>rs1477841392</td><td>G</td><td>A</td><td>117.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>3</th><td>chr1</td><td>15900</td><td>            </td><td>G</td><td>A</td><td>111.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>4</th><td>chr1</td><td>30882</td><td>            </td><td>C</td><td>A</td><td>211.64</td><td>LowCoverage</td></tr>
	<tr><th scope=row>5</th><td>chr1</td><td>40807</td><td>            </td><td>T</td><td>C</td><td> 97.14</td><td>LowCoverage</td></tr>
	<tr><th scope=row>6</th><td>chr1</td><td>46391</td><td>            </td><td>A</td><td>G</td><td> 69.65</td><td>LowCoverage</td></tr>
</tbody>
</table>




```R
nrow(Hs_WGS_test_short)
```


2465227


### Compare Truth to Test


```R
joined_data <- dplyr::left_join(Hs_WGS_truth, Hs_WGS_test_short, by = c('CHROM' = 'CHROM', 'POS' = 'POS')) %>% dplyr::select(CHROM, POS, REF.x, ALT.x, REF.y, ALT.y, FILTER.x, FILTER.y)
```


```R
head(joined_data)
```


<table class="dataframe">
<caption>A data.frame: 6 × 8</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>REF.x</th><th scope=col>ALT.x</th><th scope=col>REF.y</th><th scope=col>ALT.y</th><th scope=col>FILTER.x</th><th scope=col>FILTER.y</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>chr1</td><td>12665</td><td>C</td><td>CAGTATC</td><td>NA</td><td>NA</td><td>PASS</td><td>NA         </td></tr>
	<tr><th scope=row>2</th><td>chr1</td><td>14767</td><td>C</td><td>G      </td><td>NA</td><td>NA</td><td>PASS</td><td>NA         </td></tr>
	<tr><th scope=row>3</th><td>chr1</td><td>15214</td><td>T</td><td>A      </td><td>T </td><td>A </td><td>PASS</td><td>LowCoverage</td></tr>
	<tr><th scope=row>4</th><td>chr1</td><td>15364</td><td>G</td><td>A      </td><td>G </td><td>A </td><td>PASS</td><td>LowCoverage</td></tr>
	<tr><th scope=row>5</th><td>chr1</td><td>15900</td><td>G</td><td>A      </td><td>G </td><td>A </td><td>PASS</td><td>LowCoverage</td></tr>
	<tr><th scope=row>6</th><td>chr1</td><td>17123</td><td>G</td><td>A      </td><td>NA</td><td>NA</td><td>PASS</td><td>NA         </td></tr>
</tbody>
</table>




```R
TP_hits <- joined_data %>% filter(ALT.x == ALT.y) 

# filter cases where the position is called, but the 'ALT' call is wrong. These calls are false positive, as a call was made, but it was incorrect. 
```


```R
head(TP_hits)
```


<table class="dataframe">
<caption>A data.frame: 6 × 8</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>REF.x</th><th scope=col>ALT.x</th><th scope=col>REF.y</th><th scope=col>ALT.y</th><th scope=col>FILTER.x</th><th scope=col>FILTER.y</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>chr1</td><td>15214</td><td>T</td><td>A</td><td>T</td><td>A</td><td>PASS</td><td>LowCoverage</td></tr>
	<tr><th scope=row>2</th><td>chr1</td><td>15364</td><td>G</td><td>A</td><td>G</td><td>A</td><td>PASS</td><td>LowCoverage</td></tr>
	<tr><th scope=row>3</th><td>chr1</td><td>15900</td><td>G</td><td>A</td><td>G</td><td>A</td><td>PASS</td><td>LowCoverage</td></tr>
	<tr><th scope=row>4</th><td>chr1</td><td>30882</td><td>C</td><td>A</td><td>C</td><td>A</td><td>PASS</td><td>LowCoverage</td></tr>
	<tr><th scope=row>5</th><td>chr1</td><td>40807</td><td>T</td><td>C</td><td>T</td><td>C</td><td>PASS</td><td>LowCoverage</td></tr>
	<tr><th scope=row>6</th><td>chr1</td><td>46391</td><td>A</td><td>G</td><td>A</td><td>G</td><td>PASS</td><td>LowCoverage</td></tr>
</tbody>
</table>




```R
TP <- nrow(TP_hits)
```


```R
TP
```


2441101



```R
FN_hits <- joined_data %>% filter(!complete.cases(.))
```


```R
FN <- nrow(FN_hits)
```


```R
FP_hits <- dplyr::left_join(Hs_WGS_test, Hs_WGS_truth, by = c('CHROM' = 'CHROM', 'POS' = 'POS')) %>% dplyr::select(CHROM, POS, REF.x, ALT.x, REF.y, ALT.y, FILTER.x, FILTER.y) %>% filter(!complete.cases(.))

```


```R
head(FP_hits)
```


<table class="dataframe">
<caption>A data.frame: 6 × 8</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>REF.x</th><th scope=col>ALT.x</th><th scope=col>REF.y</th><th scope=col>ALT.y</th><th scope=col>FILTER.x</th><th scope=col>FILTER.y</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>chr1</td><td> 54429</td><td>T   </td><td>TATCGGA </td><td>NA</td><td>NA</td><td>LowCoverage</td><td>NA</td></tr>
	<tr><th scope=row>2</th><td>chr1</td><td>108912</td><td>C   </td><td>CA      </td><td>NA</td><td>NA</td><td>LowCoverage</td><td>NA</td></tr>
	<tr><th scope=row>3</th><td>chr1</td><td>530700</td><td>TTTG</td><td>T       </td><td>NA</td><td>NA</td><td>LowCoverage</td><td>NA</td></tr>
	<tr><th scope=row>4</th><td>chr1</td><td>683193</td><td>G   </td><td>GACTTAGT</td><td>NA</td><td>NA</td><td>LowCoverage</td><td>NA</td></tr>
	<tr><th scope=row>5</th><td>chr1</td><td>683193</td><td>G   </td><td>GACTTAGT</td><td>NA</td><td>NA</td><td>LowCoverage</td><td>NA</td></tr>
	<tr><th scope=row>6</th><td>chr1</td><td>683193</td><td>G   </td><td>GACTTAGT</td><td>NA</td><td>NA</td><td>LowCoverage</td><td>NA</td></tr>
</tbody>
</table>




```R
FP <- nrow(FP_hits) + nrow(joined_data %>% filter(complete.cases(.)) %>% filter(ALT.x != ALT.y))
```


```R
table(TP_hits$FILTER.y)
```


    
               LowCoverage LowCoverage;SnpCluster                   PASS 
                   2440666                    259                    176 



```R
table(FP_hits$FILTER.x)
```


    
    LowCoverage        PASS 
          87504          10 



```R
#Precision = TruePositives / (TruePositives + FalsePositives)

precision = TP / (TP + FP)
```


```R
#Recall = TruePositives / (TruePositives + FalseNegatives)

recall = TP / (TP + FN)
```


```R
round(precision, digits = 4)
```


0.9652



```R
round(recall, digits = 4)
```


0.8232


### NOTE: That while precision is high. The majority of calls are 'LowCoverage'


```R

```
