# Mouse WES Comparison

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
Mm_WES_truth <- as.data.frame(fread('/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/WES/gold_truth_vcf/Mus_musculus.GRCm38_simVar_60x_ALLchr_golden_WES_intersect.recode.vcf'))
colnames(Mm_WES_truth)[1] <- 'CHROM'
```


```R
Mm_WES_truth <- Mm_WES_truth %>% mutate(CHROM = gsub(pattern = 'chr', replacement = '', CHROM))
```


```R
Mm_WES_truth <- Mm_WES_truth %>% dplyr::filter(INFO == 'WP=1')
```


```R
nrow(Mm_WES_truth)
```


24987



```R
head(Mm_WES_truth)
```


<table class="dataframe">
<caption>A data.frame: 6 × 8</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID</th><th scope=col>REF</th><th scope=col>ALT</th><th scope=col>QUAL</th><th scope=col>FILTER</th><th scope=col>INFO</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>1</td><td>4345689</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>2</th><td>1</td><td>4777581</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>3</th><td>1</td><td>4830308</td><td>.</td><td>C</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>4</th><td>1</td><td>4916806</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>5</th><td>1</td><td>5070139</td><td>.</td><td>T</td><td>C</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>6</th><td>1</td><td>5098140</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
</tbody>
</table>




```R
ind <- duplicated(Mm_WES_truth[,1:8])
```


```R
table(ind)
```


    ind
    FALSE  TRUE 
    24979     8 



```R
Hs_WES_truth[ind,]
```


<table class="dataframe">
<caption>A data.frame: 8 × 8</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID</th><th scope=col>REF</th><th scope=col>ALT</th><th scope=col>QUAL</th><th scope=col>FILTER</th><th scope=col>INFO</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>4238</th><td>chr11</td><td> 59124824</td><td>.</td><td>A</td><td>C</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>5987</th><td>chr12</td><td> 58876418</td><td>.</td><td>C</td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>7347</th><td>chr14</td><td> 32732430</td><td>.</td><td>T</td><td>C</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>11138</th><td>chr17</td><td> 75876677</td><td>.</td><td>T</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>15706</th><td>chr20</td><td> 41352682</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>17773</th><td>chr3 </td><td>121121668</td><td>.</td><td>T</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>18037</th><td>chr3 </td><td>146220867</td><td>.</td><td>T</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>24071</th><td>chr8 </td><td>143991259</td><td>.</td><td>C</td><td>T</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
</tbody>
</table>



### Test Set


```R
Mm_WES_test <- read.delim('/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/WES_mouse_nxf_bench/Mus_musculus.GRCm38_simVar_60x_allChr/Mus_musculus.GRCm38_simVar_60x_allChr_snpsift_finalTable.txt', stringsAsFactors = F)

```


```R
head(Mm_WES_test)
```


<table class="dataframe">
<caption>A data.frame: 6 × 14</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>REF</th><th scope=col>ALT</th><th scope=col>ID</th><th scope=col>FILTER</th><th scope=col>QUAL</th><th scope=col>FILTER.1</th><th scope=col>AF</th><th scope=col>SNPEFF_FUNCTIONAL_CLASS</th><th scope=col>SNPEFF_GENE_NAME</th><th scope=col>SNPEFF_AMINO_ACID_CHANGE</th><th scope=col>SNPEFF_EFFECT</th><th scope=col>SNPEFF_TRANSCRIPT_ID</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>1</td><td>4345689</td><td>G</td><td>A</td><td></td><td>PASS</td><td>1987.64</td><td>PASS</td><td>0.5</td><td>SILENT  </td><td>Rp1    </td><td>T1733</td><td>SYNONYMOUS_CODING    </td><td>ENSMUST00000027032</td></tr>
	<tr><th scope=row>2</th><td>1</td><td>4777581</td><td>G</td><td>A</td><td></td><td>PASS</td><td> 650.64</td><td>PASS</td><td>0.5</td><td>MISSENSE</td><td>Mrpl15 </td><td>A165V</td><td>NON_SYNONYMOUS_CODING</td><td>ENSMUST00000156816</td></tr>
	<tr><th scope=row>3</th><td>1</td><td>4830308</td><td>C</td><td>A</td><td></td><td>PASS</td><td>1308.64</td><td>PASS</td><td>0.5</td><td>MISSENSE</td><td>Lypla1 </td><td>P70T </td><td>NON_SYNONYMOUS_CODING</td><td>ENSMUST00000027036</td></tr>
	<tr><th scope=row>4</th><td>1</td><td>4916806</td><td>G</td><td>A</td><td></td><td>PASS</td><td> 715.64</td><td>PASS</td><td>0.5</td><td>NONE    </td><td>Rgs20  </td><td>     </td><td>INTRON               </td><td>ENSMUST00000002533</td></tr>
	<tr><th scope=row>5</th><td>1</td><td>5070139</td><td>T</td><td>C</td><td></td><td>PASS</td><td>1055.64</td><td>PASS</td><td>0.5</td><td>SILENT  </td><td>Rgs20  </td><td>E13  </td><td>SYNONYMOUS_CODING    </td><td>ENSMUST00000118000</td></tr>
	<tr><th scope=row>6</th><td>1</td><td>5098140</td><td>G</td><td>A</td><td></td><td>PASS</td><td> 907.64</td><td>PASS</td><td>0.5</td><td>NONE    </td><td>Atp6v1h</td><td>     </td><td>INTRON               </td><td>ENSMUST00000044369</td></tr>
</tbody>
</table>



### Compare Truth to Test


```R
joined_data <- dplyr::left_join(Mm_WES_truth, Mm_WES_test, by = c('CHROM' = 'CHROM', 'POS' = 'POS'))
```


```R
TP_hits <- joined_data %>% filter(complete.cases(.)) %>% filter(ALT.x == ALT.y) 

# filter cases where the position is called, but the 'ALT' call is wrong. These calls are false positive, as a call was made, but it was incorrect. 
```


```R
TP <- nrow(TP_hits)
```


```R
FN_hits <- joined_data %>% filter(!complete.cases(.))
```


```R
FN <- nrow(FN_hits)
```


```R
FP_hits <- dplyr::left_join(Mm_WES_test,Mm_WES_truth, by = c('CHROM' = 'CHROM', 'POS' = 'POS')) %>% filter(!complete.cases(.))
```


```R
FP <- nrow(FP_hits) + nrow(joined_data %>% filter(complete.cases(.)) %>% filter(ALT.x != ALT.y))
```


```R
table(TP_hits$FILTER.y)
```


    
    LowCoverage        PASS  SnpCluster  StrandBias 
             13       24347           4           1 



```R
table(FP_hits$FILTER.x)
```


    
    PASS 
     303 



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


0.9877



```R
round(recall, digits = 4)
```


0.9751


# Human WES Comparison

## Import Data

### Truth Set


```R
Hs_WES_truth <- as.data.frame(fread('/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/WES/gold_truth_vcf/Homo_sapiens.GRCh38_simVar_60x_ALLchr_golden_WES_intersect.recode.vcf'))
colnames(Hs_WES_truth)[1] <- 'CHROM'
```


```R
nrow(Hs_WES_truth)
```


51666



```R
Hs_WES_truth <- Hs_WES_truth %>% dplyr::filter(INFO == 'WP=1')
# the simulator didn't use WP=0 calls. https://github.com/ncsa/NEAT/issues/48

```


```R
head(Hs_WES_truth)
```


<table class="dataframe">
<caption>A data.frame: 6 × 8</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID</th><th scope=col>REF</th><th scope=col>ALT</th><th scope=col>QUAL</th><th scope=col>FILTER</th><th scope=col>INFO</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>chr1</td><td>939036</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>2</th><td>chr1</td><td>942413</td><td>.</td><td>A</td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>3</th><td>chr1</td><td>942714</td><td>.</td><td>T</td><td>C</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>4</th><td>chr1</td><td>942861</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>5</th><td>chr1</td><td>958566</td><td>.</td><td>G</td><td>C</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>6</th><td>chr1</td><td>961864</td><td>.</td><td>C</td><td>T</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
</tbody>
</table>




```R
ind <- duplicated(Hs_WES_truth[,1:8])
```


```R
table(ind)
```


    ind
    FALSE  TRUE 
    26125     5 



```R
Hs_WES_truth[ind,]
```


<table class="dataframe">
<caption>A data.frame: 5 × 8</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID</th><th scope=col>REF</th><th scope=col>ALT</th><th scope=col>QUAL</th><th scope=col>FILTER</th><th scope=col>INFO</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1297</th><td>chr1 </td><td>111762710</td><td>.</td><td>C</td><td>T</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>1960</th><td>chr1 </td><td>182450175</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>10628</th><td>chr17</td><td> 42191117</td><td>.</td><td>T</td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>15085</th><td>chr2 </td><td>221443622</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>15921</th><td>chr20</td><td> 62546163</td><td>.</td><td>G</td><td>C</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
</tbody>
</table>



### Test Set


```R
Hs_WES_test <- read.delim('/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/RESULTS/WES_human_nxf_bench/Homo_sapiens.GRCh38_simVar_60x_allChr/Homo_sapiens.GRCh38_simVar_60x_allChr_snpsift_finalTable.txt', stringsAsFactors = F)

```


```R
head(Hs_WES_test)
```


<table class="dataframe">
<caption>A data.frame: 6 × 45</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID</th><th scope=col>REF</th><th scope=col>ALT</th><th scope=col>QUAL</th><th scope=col>FILTER</th><th scope=col>ANN....ALLELE</th><th scope=col>ANN....EFFECT</th><th scope=col>ANN....IMPACT</th><th scope=col>⋯</th><th scope=col>dbNSFP_Polyphen2_HDIV_score</th><th scope=col>dbNSFP_MutationAssessor_score</th><th scope=col>dbNSFP_phyloP100way_vertebrate</th><th scope=col>dbNSFP_1000Gp3_AF</th><th scope=col>dbNSFP_1000Gp3_AFR_AF</th><th scope=col>dbNSFP_1000Gp3_EUR_AF</th><th scope=col>dbNSFP_1000Gp3_AMR_AF</th><th scope=col>dbNSFP_1000Gp3_EAS_AF</th><th scope=col>dbNSFP_ESP6500_AA_AF</th><th scope=col>dbNSFP_ESP6500_EA_AF</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>⋯</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>chr1</td><td>939036</td><td>rs759350082</td><td>G</td><td>A</td><td>1665.64</td><td>PASS</td><td>A</td><td>splice_region_variant&amp;intron_variant</td><td><span style=white-space:pre-wrap>LOW     </span></td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>2</th><td>chr1</td><td>942413</td><td>           </td><td>A</td><td>G</td><td>1043.64</td><td>PASS</td><td>G</td><td>missense_variant                    </td><td>MODERATE</td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>3</th><td>chr1</td><td>942413</td><td>           </td><td>A</td><td>G</td><td>1043.64</td><td>PASS</td><td>G</td><td>downstream_gene_variant             </td><td>MODIFIER</td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>4</th><td>chr1</td><td>942714</td><td>           </td><td>T</td><td>C</td><td>1450.64</td><td>PASS</td><td>C</td><td>missense_variant                    </td><td>MODERATE</td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>5</th><td>chr1</td><td>942714</td><td>           </td><td>T</td><td>C</td><td>1450.64</td><td>PASS</td><td>C</td><td>downstream_gene_variant             </td><td>MODIFIER</td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>6</th><td>chr1</td><td>942861</td><td>           </td><td>G</td><td>A</td><td>1673.64</td><td>PASS</td><td>A</td><td>stop_gained                         </td><td>HIGH    </td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
</tbody>
</table>




```R
Hs_WES_test_short <- Hs_WES_test %>% dplyr::select(CHROM, POS, ID, REF, ALT, QUAL, FILTER) %>% distinct(CHROM, POS, ID, REF, ALT, QUAL, FILTER, .keep_all = TRUE)
```


```R
head(Hs_WES_test_short)
```


<table class="dataframe">
<caption>A data.frame: 6 × 7</caption>
<thead>
	<tr><th></th><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID</th><th scope=col>REF</th><th scope=col>ALT</th><th scope=col>QUAL</th><th scope=col>FILTER</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>chr1</td><td>939036</td><td>rs759350082 </td><td>G</td><td>A</td><td>1665.64</td><td>PASS</td></tr>
	<tr><th scope=row>2</th><td>chr1</td><td>942413</td><td>            </td><td>A</td><td>G</td><td>1043.64</td><td>PASS</td></tr>
	<tr><th scope=row>3</th><td>chr1</td><td>942714</td><td>            </td><td>T</td><td>C</td><td>1450.64</td><td>PASS</td></tr>
	<tr><th scope=row>4</th><td>chr1</td><td>942861</td><td>            </td><td>G</td><td>A</td><td>1673.64</td><td>PASS</td></tr>
	<tr><th scope=row>5</th><td>chr1</td><td>958566</td><td>            </td><td>G</td><td>C</td><td>1279.64</td><td>PASS</td></tr>
	<tr><th scope=row>6</th><td>chr1</td><td>961864</td><td>rs1335098939</td><td>C</td><td>T</td><td>2604.64</td><td>PASS</td></tr>
</tbody>
</table>




```R
nrow(Hs_WES_test_short)
```


26091


### Compare Truth to Test


```R
joined_data <- dplyr::left_join(Hs_WES_truth, Hs_WES_test_short, by = c('CHROM' = 'CHROM', 'POS' = 'POS')) %>% dplyr::select(CHROM, POS, REF.x, ALT.x, REF.y, ALT.y, FILTER.x, FILTER.y)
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
	<tr><th scope=row>1</th><td>chr1</td><td>939036</td><td>G</td><td>A</td><td>G</td><td>A</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>2</th><td>chr1</td><td>942413</td><td>A</td><td>G</td><td>A</td><td>G</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>3</th><td>chr1</td><td>942714</td><td>T</td><td>C</td><td>T</td><td>C</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>4</th><td>chr1</td><td>942861</td><td>G</td><td>A</td><td>G</td><td>A</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>5</th><td>chr1</td><td>958566</td><td>G</td><td>C</td><td>G</td><td>C</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>6</th><td>chr1</td><td>961864</td><td>C</td><td>T</td><td>C</td><td>T</td><td>PASS</td><td>PASS</td></tr>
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
	<tr><th scope=row>1</th><td>chr1</td><td>939036</td><td>G</td><td>A</td><td>G</td><td>A</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>2</th><td>chr1</td><td>942413</td><td>A</td><td>G</td><td>A</td><td>G</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>3</th><td>chr1</td><td>942714</td><td>T</td><td>C</td><td>T</td><td>C</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>4</th><td>chr1</td><td>942861</td><td>G</td><td>A</td><td>G</td><td>A</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>5</th><td>chr1</td><td>958566</td><td>G</td><td>C</td><td>G</td><td>C</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>6</th><td>chr1</td><td>961864</td><td>C</td><td>T</td><td>C</td><td>T</td><td>PASS</td><td>PASS</td></tr>
</tbody>
</table>




```R
TP <- nrow(TP_hits)
```


```R
TP
```


25753



```R
FN_hits <- joined_data %>% filter(!complete.cases(.))
```


```R
FN <- nrow(FN_hits)
```


```R
FP_hits <- dplyr::left_join(Hs_WES_test, Hs_WES_truth, by = c('CHROM' = 'CHROM', 'POS' = 'POS')) %>% dplyr::select(CHROM, POS, REF.x, ALT.x, REF.y, ALT.y, FILTER.x, FILTER.y) %>% filter(!complete.cases(.))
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
	<tr><th scope=row>1</th><td>chr1</td><td>10267489</td><td>A</td><td>AT     </td><td>NA</td><td>NA</td><td>PASS</td><td>NA</td></tr>
	<tr><th scope=row>2</th><td>chr1</td><td>10267489</td><td>A</td><td>AT     </td><td>NA</td><td>NA</td><td>PASS</td><td>NA</td></tr>
	<tr><th scope=row>3</th><td>chr1</td><td>10267489</td><td>A</td><td>AT     </td><td>NA</td><td>NA</td><td>PASS</td><td>NA</td></tr>
	<tr><th scope=row>4</th><td>chr1</td><td>10267489</td><td>A</td><td>AT     </td><td>NA</td><td>NA</td><td>PASS</td><td>NA</td></tr>
	<tr><th scope=row>5</th><td>chr1</td><td>10267489</td><td>A</td><td>AT     </td><td>NA</td><td>NA</td><td>PASS</td><td>NA</td></tr>
	<tr><th scope=row>6</th><td>chr1</td><td>20779937</td><td>A</td><td>AACAATG</td><td>NA</td><td>NA</td><td>PASS</td><td>NA</td></tr>
</tbody>
</table>




```R
FP <- nrow(FP_hits) + nrow(joined_data %>% filter(complete.cases(.)) %>% filter(ALT.x != ALT.y))
```


```R
table(TP_hits$FILTER.y)
```


    
    LowCoverage        PASS  StrandBias 
             24       25728           1 



```R
table(FP_hits$FILTER.x)
```


    
    PASS 
    1287 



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


0.9524



```R
round(recall, digits = 4)
```


0.9856

