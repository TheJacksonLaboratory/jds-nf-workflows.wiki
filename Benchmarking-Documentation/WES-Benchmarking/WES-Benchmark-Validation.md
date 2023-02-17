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
    
    


# Mouse WES Comparison

## Import Data

### Truth Set


```R
Mm_WES_truth <- as.data.frame(fread('/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/WES/gold_truth_vcf/Mus_musculus.GRCm38_simVar_60x_FINAL_ALLchr_golden.vcf'))
colnames(Mm_WES_truth)[1] <- 'CHROM'
```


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
	<tr><th scope=row>1</th><td>10</td><td>3267307</td><td>.</td><td>G</td><td>T</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>2</th><td>10</td><td>3267328</td><td>.</td><td>G</td><td>T</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>3</th><td>10</td><td>3463324</td><td>.</td><td>C</td><td>T</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>4</th><td>10</td><td>3903531</td><td>.</td><td>A</td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>5</th><td>10</td><td>3940612</td><td>.</td><td>C</td><td>T</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>6</th><td>10</td><td>3945884</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
</tbody>
</table>




```R
nrow(Mm_WES_truth)
```


48366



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
	<tr><th scope=row>1</th><td>10</td><td>3267307</td><td>.</td><td>G</td><td>T</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>2</th><td>10</td><td>3267328</td><td>.</td><td>G</td><td>T</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>3</th><td>10</td><td>3463324</td><td>.</td><td>C</td><td>T</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>4</th><td>10</td><td>3903531</td><td>.</td><td>A</td><td>G</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>5</th><td>10</td><td>3940612</td><td>.</td><td>C</td><td>T</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>6</th><td>10</td><td>3945884</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
</tbody>
</table>




```R
ind <- duplicated(Mm_WES_truth[,1:8])
```


```R
table(ind)
```


    ind
    FALSE 
    48366 



```R
Mm_WES_truth[ind,]
```


<table class="dataframe">
<caption>A data.frame: 0 × 8</caption>
<thead>
	<tr><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID</th><th scope=col>REF</th><th scope=col>ALT</th><th scope=col>QUAL</th><th scope=col>FILTER</th><th scope=col>INFO</th></tr>
	<tr><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
</tbody>
</table>



### Test Set


```R
Mm_WES_test <- read.delim('/projects/omics_share/meta/benchmarking/WES_mouse_nxf_bench/Mus_musculus.GRCm38_simVar_60x_allChr/Mus_musculus.GRCm38_simVar_60x_allChr_snpsift_finalTable.txt', stringsAsFactors = F)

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
	<tr><th scope=row>1</th><td>1</td><td>3670606</td><td>C</td><td>A</td><td></td><td>PASS</td><td> 849.64</td><td>PASS</td><td>0.5</td><td>MISSENSE</td><td>Xkr4</td><td>C248F </td><td>NON_SYNONYMOUS_CODING</td><td>ENSMUST00000070533</td></tr>
	<tr><th scope=row>2</th><td>1</td><td>4292973</td><td>C</td><td>T</td><td></td><td>PASS</td><td> 848.64</td><td>PASS</td><td>0.5</td><td>MISSENSE</td><td>Rp1 </td><td>V344I </td><td>NON_SYNONYMOUS_CODING</td><td>ENSMUST00000208660</td></tr>
	<tr><th scope=row>3</th><td>1</td><td>4346268</td><td>T</td><td>C</td><td></td><td>PASS</td><td>1647.64</td><td>PASS</td><td>0.5</td><td>SILENT  </td><td>Rp1 </td><td>E1540 </td><td>SYNONYMOUS_CODING    </td><td>ENSMUST00000027032</td></tr>
	<tr><th scope=row>4</th><td>1</td><td>4346499</td><td>T</td><td>A</td><td></td><td>PASS</td><td>1595.64</td><td>PASS</td><td>0.5</td><td>MISSENSE</td><td>Rp1 </td><td>E1463D</td><td>NON_SYNONYMOUS_CODING</td><td>ENSMUST00000027032</td></tr>
	<tr><th scope=row>5</th><td>1</td><td>4346590</td><td>A</td><td>G</td><td></td><td>PASS</td><td>1677.64</td><td>PASS</td><td>0.5</td><td>MISSENSE</td><td>Rp1 </td><td>I1433T</td><td>NON_SYNONYMOUS_CODING</td><td>ENSMUST00000027032</td></tr>
	<tr><th scope=row>6</th><td>1</td><td>4348204</td><td>C</td><td>T</td><td></td><td>PASS</td><td>2083.64</td><td>PASS</td><td>0.5</td><td>MISSENSE</td><td>Rp1 </td><td>G895D </td><td>NON_SYNONYMOUS_CODING</td><td>ENSMUST00000027032</td></tr>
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


    
    LowCoverage       LowQD        PASS  SnpCluster  StrandBias 
             53           1       47172          12           2 



```R
table(FP_hits$FILTER.x)
```


    
    PASS 
     583 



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


0.9878



```R
round(recall, digits = 4)
```


0.9767


# Human WES Comparison

## Import Data

### Truth Set


```R
Hs_WES_truth <- as.data.frame(fread('/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/WES/gold_truth_vcf/Homo_sapiens.GRCh38_simVar_60x_ALLchr_golden_sorted.vcf'))
colnames(Hs_WES_truth)[1] <- 'CHROM'
```


```R
nrow(Hs_WES_truth)
```


51468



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
	<tr><th scope=row>1</th><td>chr10</td><td>221321</td><td>.</td><td>G</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>2</th><td>chr10</td><td>236865</td><td>.</td><td>C</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>3</th><td>chr10</td><td>252317</td><td>.</td><td>T</td><td>C</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>4</th><td>chr10</td><td>286349</td><td>.</td><td>T</td><td>C</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>5</th><td>chr10</td><td>324915</td><td>.</td><td>T</td><td>C</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
	<tr><th scope=row>6</th><td>chr10</td><td>348785</td><td>.</td><td>T</td><td>A</td><td>.</td><td>PASS</td><td>WP=1</td></tr>
</tbody>
</table>




```R
ind <- duplicated(Hs_WES_truth[,1:8])
```


```R
table(ind)
```


    ind
    FALSE 
    51468 



```R
Hs_WES_truth[ind,]
```


<table class="dataframe">
<caption>A data.frame: 0 × 8</caption>
<thead>
	<tr><th scope=col>CHROM</th><th scope=col>POS</th><th scope=col>ID</th><th scope=col>REF</th><th scope=col>ALT</th><th scope=col>QUAL</th><th scope=col>FILTER</th><th scope=col>INFO</th></tr>
	<tr><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th></tr>
</thead>
<tbody>
</tbody>
</table>



### Test Set


```R
Hs_WES_test <- read.delim('/projects/omics_share/meta/benchmarking/WES_human_nxf_bench/Homo_sapiens.GRCh38_simVar_60x_allChr/Homo_sapiens.GRCh38_simVar_60x_allChr_snpsift_finalTable.txt', stringsAsFactors = F)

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
	<tr><th scope=row>1</th><td>chr1</td><td>942193</td><td>                        </td><td>G</td><td>A</td><td> 998.64</td><td>PASS</td><td>A</td><td>synonymous_variant     </td><td>LOW     </td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>2</th><td>chr1</td><td>942193</td><td>                        </td><td>G</td><td>A</td><td> 998.64</td><td>PASS</td><td>A</td><td>downstream_gene_variant</td><td>MODIFIER</td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>3</th><td>chr1</td><td>943029</td><td>rs181205550;COSV58985687</td><td>C</td><td>T</td><td>1205.64</td><td>PASS</td><td>T</td><td>missense_variant       </td><td>MODERATE</td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>4</th><td>chr1</td><td>943029</td><td>rs181205550;COSV58985687</td><td>C</td><td>T</td><td>1205.64</td><td>PASS</td><td>T</td><td>downstream_gene_variant</td><td>MODIFIER</td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>5</th><td>chr1</td><td>943344</td><td>rs1198509075            </td><td>G</td><td>A</td><td> 632.64</td><td>PASS</td><td>A</td><td>synonymous_variant     </td><td>LOW     </td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
	<tr><th scope=row>6</th><td>chr1</td><td>943344</td><td>rs1198509075            </td><td>G</td><td>A</td><td> 632.64</td><td>PASS</td><td>A</td><td>downstream_gene_variant</td><td>MODIFIER</td><td>⋯</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr>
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
	<tr><th scope=row>1</th><td>chr1</td><td>942193</td><td>                        </td><td>G</td><td>A</td><td> 998.64</td><td>PASS</td></tr>
	<tr><th scope=row>2</th><td>chr1</td><td>943029</td><td>rs181205550;COSV58985687</td><td>C</td><td>T</td><td>1205.64</td><td>PASS</td></tr>
	<tr><th scope=row>3</th><td>chr1</td><td>943344</td><td>rs1198509075            </td><td>G</td><td>A</td><td> 632.64</td><td>PASS</td></tr>
	<tr><th scope=row>4</th><td>chr1</td><td>943950</td><td>rs768785250             </td><td>C</td><td>G</td><td>1091.64</td><td>PASS</td></tr>
	<tr><th scope=row>5</th><td>chr1</td><td>945215</td><td>                        </td><td>G</td><td>T</td><td> 916.64</td><td>PASS</td></tr>
	<tr><th scope=row>6</th><td>chr1</td><td>945255</td><td>                        </td><td>G</td><td>A</td><td> 691.64</td><td>PASS</td></tr>
</tbody>
</table>




```R
nrow(Hs_WES_test_short)
```


51390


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
	<tr><th scope=row>1</th><td>chr10</td><td>221321</td><td>G</td><td>A</td><td>G</td><td>A</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>2</th><td>chr10</td><td>236865</td><td>C</td><td>A</td><td>C</td><td>A</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>3</th><td>chr10</td><td>252317</td><td>T</td><td>C</td><td>T</td><td>C</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>4</th><td>chr10</td><td>286349</td><td>T</td><td>C</td><td>T</td><td>C</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>5</th><td>chr10</td><td>324915</td><td>T</td><td>C</td><td>T</td><td>C</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>6</th><td>chr10</td><td>348785</td><td>T</td><td>A</td><td>T</td><td>A</td><td>PASS</td><td>PASS</td></tr>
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
	<tr><th scope=row>1</th><td>chr10</td><td>221321</td><td>G</td><td>A</td><td>G</td><td>A</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>2</th><td>chr10</td><td>236865</td><td>C</td><td>A</td><td>C</td><td>A</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>3</th><td>chr10</td><td>252317</td><td>T</td><td>C</td><td>T</td><td>C</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>4</th><td>chr10</td><td>286349</td><td>T</td><td>C</td><td>T</td><td>C</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>5</th><td>chr10</td><td>324915</td><td>T</td><td>C</td><td>T</td><td>C</td><td>PASS</td><td>PASS</td></tr>
	<tr><th scope=row>6</th><td>chr10</td><td>348785</td><td>T</td><td>A</td><td>T</td><td>A</td><td>PASS</td><td>PASS</td></tr>
</tbody>
</table>




```R
TP <- nrow(TP_hits)
```


```R
TP
```


50722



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
	<tr><th scope=row>1</th><td>chr1</td><td> 966556</td><td>C</td><td>CATGCTAGA</td><td>NA</td><td>NA</td><td>PASS</td><td>NA</td></tr>
	<tr><th scope=row>2</th><td>chr1</td><td> 966556</td><td>C</td><td>CATGCTAGA</td><td>NA</td><td>NA</td><td>PASS</td><td>NA</td></tr>
	<tr><th scope=row>3</th><td>chr1</td><td> 966556</td><td>C</td><td>CATGCTAGA</td><td>NA</td><td>NA</td><td>PASS</td><td>NA</td></tr>
	<tr><th scope=row>4</th><td>chr1</td><td> 966556</td><td>C</td><td>CATGCTAGA</td><td>NA</td><td>NA</td><td>PASS</td><td>NA</td></tr>
	<tr><th scope=row>5</th><td>chr1</td><td>1307751</td><td>C</td><td>CG       </td><td>NA</td><td>NA</td><td>PASS</td><td>NA</td></tr>
	<tr><th scope=row>6</th><td>chr1</td><td>1307751</td><td>C</td><td>CG       </td><td>NA</td><td>NA</td><td>PASS</td><td>NA</td></tr>
</tbody>
</table>




```R
FP <- nrow(FP_hits) + nrow(joined_data %>% filter(complete.cases(.)) %>% filter(ALT.x != ALT.y))
```


```R
table(TP_hits$FILTER.y)
```


    
    LowCoverage        PASS  SnpCluster  StrandBias 
             35       50680           3           4 



```R
table(FP_hits$FILTER.x)
```


    
    LowCoverage        PASS 
              5        2915 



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


0.9455



```R
round(recall, digits = 4)
```


0.9855



```R

```
