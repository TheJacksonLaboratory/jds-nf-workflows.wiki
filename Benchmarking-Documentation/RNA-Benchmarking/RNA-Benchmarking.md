# RNA Benchmarking Documentation

What follows is text from an `R` based Jupyter notebook that generate simulated RNA data. The output from the pipeline is then compared against truth. 

The Jupyter notebook is found here: `/projects/omics_share/meta/scripts/benchmarking`

# Library Load


```R
#BiocManager::install("Rsubread")
# https://rdrr.io/bioc/Rsubread/man/simReads.html
```


```R
library(Rsubread)
library(dplyr)
library(ggplot2)
library(tidyr)
library(stringr)
```

    
    Attaching package: ‘dplyr’
    
    
    The following objects are masked from ‘package:stats’:
    
        filter, lag
    
    
    The following objects are masked from ‘package:base’:
    
        intersect, setdiff, setequal, union
    
    


# Mouse

Files used: 

```
wget http://ftp.ensembl.org/pub/release-102/fasta/mus_musculus/cds/Mus_musculus.GRCm38.cds.all.fa.gz

gunzip Mus_musculus.GRCm38.cds.all.fa.gz

reformat.sh in=Mus_musculus.GRCm38.cds.all.fa out=Mus_musculus.GRCm38.cds.all.LINEWRAP.fa fastawrap=80

```

BBMap is the source of reformat.sh. This script takes a single line fasta and turns it to 80 charecter line wrapped fasta.
`simReads` can't use single line FASTA. An error is thrown. 


```R
# Scan through the fasta file to get transcript names and lengths
transcripts <- scanFasta('/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RNA/mouse_cds/Mus_musculus.GRCm38.cds.all.LINEWRAP.fa')
nsequences <- nrow(transcripts) - sum(transcripts$Duplicate)

```

    Warning: 17539 duplicate sequences were found in the input. Please check the summary table.



```R
head(transcripts)

#transcripts %>% filter(Duplicated == TRUE)

```


<table class="dataframe">
<caption>A data.frame: 6 × 6</caption>
<thead>
	<tr><th></th><th scope=col>TranscriptID</th><th scope=col>Length</th><th scope=col>MD5</th><th scope=col>Unique</th><th scope=col>Occurrence</th><th scope=col>Duplicated</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;lgl&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;lgl&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>ENSMUST00000177564.1 cds chromosome:GRCm38:14:54122226:54122241:1 gene:ENSMUSG00000096176.1 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:Trdd2 description:T cell receptor delta diversity 2 [Source:MGI Symbol;Acc:MGI:4439546]      </td><td>16</td><td>587E802B733230F3DA2F88F6EB24F77E</td><td>TRUE</td><td>1</td><td>FALSE</td></tr>
	<tr><th scope=row>2</th><td>ENSMUST00000196221.1 cds chromosome:GRCm38:14:54113468:54113476:1 gene:ENSMUSG00000096749.2 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:Trdd1 description:T cell receptor delta diversity 1 [Source:MGI Symbol;Acc:MGI:4439547]      </td><td> 9</td><td>E694792CBB1DF84D2D6CCBE57D8F3C66</td><td>TRUE</td><td>1</td><td>FALSE</td></tr>
	<tr><th scope=row>3</th><td>ENSMUST00000178537.1 cds chromosome:GRCm38:6:41533201:41533212:1 gene:ENSMUSG00000095668.1 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:Trbd1 description:T cell receptor beta, D region 1 [Source:MGI Symbol;Acc:MGI:4439571]        </td><td>12</td><td>1F47B55923E2D23090F894C439974B55</td><td>TRUE</td><td>1</td><td>FALSE</td></tr>
	<tr><th scope=row>4</th><td>ENSMUST00000178862.1 cds chromosome:GRCm38:6:41542163:41542176:1 gene:ENSMUSG00000094569.1 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:Trbd2 description:T cell receptor beta, D region 2 [Source:MGI Symbol;Acc:MGI:4439727]        </td><td>14</td><td>3AC456B17D30D58ED16896AE1FB699C7</td><td>TRUE</td><td>1</td><td>FALSE</td></tr>
	<tr><th scope=row>5</th><td>ENSMUST00000179520.1 cds chromosome:GRCm38:12:113430528:113430538:-1 gene:ENSMUSG00000094028.1 gene_biotype:IG_D_gene transcript_biotype:IG_D_gene gene_symbol:Ighd4-1 description:immunoglobulin heavy diversity 4-1 [Source:MGI Symbol;Acc:MGI:4439801]</td><td>11</td><td>1B514044F866F7820E6F5A474D288132</td><td>TRUE</td><td>1</td><td>FALSE</td></tr>
	<tr><th scope=row>6</th><td>ENSMUST00000179883.1 cds chromosome:GRCm38:12:113448214:113448229:-1 gene:ENSMUSG00000094552.1 gene_biotype:IG_D_gene transcript_biotype:IG_D_gene gene_symbol:Ighd3-2 description:immunoglobulin heavy diversity 3-2 [Source:MGI Symbol;Acc:MGI:4439707]</td><td>16</td><td>5A0A74B83FAC2445F1585E0D3E36018E</td><td>TRUE</td><td>1</td><td>FALSE</td></tr>
</tbody>
</table>




```R
nsequences
nrow(transcripts)
```


58141



68381



```R
# Assign a random TPM value to each non-duplicated transcript sequence
TPMs <- rep(0, nrow(transcripts))
TPMs[!transcripts$Duplicate] <- rexp(nsequences)

# those that are duplicated are given '0' TPM values. 
```


```R
true.counts <- simReads(

    # the transcript database and the wanted abundances
    '/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RNA/mouse_cds/Mus_musculus.GRCm38.cds.all.LINEWRAP.fa',
    TPMs,
  
    # the name of the output
    "/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RNA/mouse_cds/Mus_musculus_simRNA_1mReads",
  
    # options on the output
    library.size = 1000000,
    read.length = 100,
    truth.in.read.names = FALSE,
  
    # simulating sequencing errors
    simulate.sequencing.error = TRUE,
    quality.reference = NULL,
  
    # parameters for generating paired-end reads.
    paired.end = TRUE,
    fragment.length.min = 125,
    fragment.length.max = 500,
    fragment.length.mean = 250,
    fragment.length.sd = 40,
  
    # manipulating transcript names
    simplify.transcript.names = FALSE)

write.table(x = true.counts, file = '/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RNA/mouse_cds/Mus_musculus.GRCm38.1m_isoform_true_expression.txt', sep = '\t', quote = F, row.names = F)
```


```R
true.counts <- simReads(

    # the transcript database and the wanted abundances
    '/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RNA/mouse_cds/Mus_musculus.GRCm38.cds.all.LINEWRAP.fa',
    TPMs,
  
    # the name of the output
    "/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RNA/mouse_cds/Mus_musculus_simRNA_30mReads",
  
    # options on the output
    library.size = 30000000,
    read.length = 100,
    truth.in.read.names = FALSE,
  
    # simulating sequencing errors
    simulate.sequencing.error = TRUE,
    quality.reference = NULL,
  
    # parameters for generating paired-end reads.
    paired.end = TRUE,
    fragment.length.min = 125,
    fragment.length.max = 500,
    fragment.length.mean = 250,
    fragment.length.sd = 40,
  
    # manipulating transcript names
    simplify.transcript.names = FALSE)

write.table(x = true.counts, file = '/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RNA/mouse_cds/Mus_musculus.GRCm38.30m_isoform_true_expression.txt', sep = '\t', quote = F, row.names = F)
```

# Human

Files used: 

```
wget http://ftp.ensembl.org/pub/release-104/fasta/homo_sapiens/cds/Homo_sapiens.GRCh38.cds.all.fa.gz

gunzip Homo_sapiens.GRCh38.cds.all.fa.gz

reformat.sh in=Homo_sapiens.GRCh38.cds.all.fa out=Homo_sapiens.GRCh38.cds.all.LINEWRAP.fa fastawrap=80
```

BBMap is the source of reformat.sh. This script takes a single line fasta and turns it to 80 charecter line wrapped fasta.
`simReads` can't use single line FASTA. An error is thrown. 



```R
# Scan through the fasta file to get transcript names and lengths
transcripts <- scanFasta('/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/RNA/human_cds/Homo_sapiens.GRCh38.cds.all.LINEWRAP.fa')
nsequences <- nrow(transcripts) - sum(transcripts$Duplicate)

```

    Warning: 36435 duplicate sequences were found in the input. Please check the summary table.



```R
head(transcripts)
```


<table class="dataframe">
<caption>A data.frame: 6 × 6</caption>
<thead>
	<tr><th></th><th scope=col>TranscriptID</th><th scope=col>Length</th><th scope=col>MD5</th><th scope=col>Unique</th><th scope=col>Occurrence</th><th scope=col>Duplicated</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;lgl&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;lgl&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>ENST00000631435.1 cds chromosome:GRCh38:CHR_HSCHR7_2_CTG6:142847306:142847317:1 gene:ENSG00000282253.1 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:TRBD1 description:T cell receptor beta diversity 1 [Source:HGNC Symbol;Acc:HGNC:12158]       </td><td>12</td><td>1F47B55923E2D23090F894C439974B55</td><td>FALSE</td><td>2</td><td>FALSE</td></tr>
	<tr><th scope=row>2</th><td>ENST00000415118.1 cds chromosome:GRCh38:14:22438547:22438554:1 gene:ENSG00000223997.1 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:TRDD1 description:T cell receptor delta diversity 1 [Source:HGNC Symbol;Acc:HGNC:12254]                       </td><td> 8</td><td>940CA0BE6717D9330B746F88BBF1FC93</td><td> TRUE</td><td>1</td><td>FALSE</td></tr>
	<tr><th scope=row>3</th><td>ENST00000448914.1 cds chromosome:GRCh38:14:22449113:22449125:1 gene:ENSG00000228985.1 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:TRDD3 description:T cell receptor delta diversity 3 [Source:HGNC Symbol;Acc:HGNC:12256]                       </td><td>13</td><td>8DFFD69B083D7B2ACC3879B5936B6D16</td><td> TRUE</td><td>1</td><td>FALSE</td></tr>
	<tr><th scope=row>4</th><td>ENST00000434970.2 cds chromosome:GRCh38:14:22439007:22439015:1 gene:ENSG00000237235.2 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:TRDD2 description:T cell receptor delta diversity 2 [Source:HGNC Symbol;Acc:HGNC:12255]                       </td><td> 9</td><td>00786AB95D4186F71651FE88A9AFD016</td><td> TRUE</td><td>1</td><td>FALSE</td></tr>
	<tr><th scope=row>5</th><td>ENST00000632684.1 cds chromosome:GRCh38:7:142786213:142786224:1 gene:ENSG00000282431.1 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:TRBD1 description:T cell receptor beta diversity 1 [Source:HGNC Symbol;Acc:HGNC:12158]                       </td><td>12</td><td>1F47B55923E2D23090F894C439974B55</td><td>FALSE</td><td>2</td><td> TRUE</td></tr>
	<tr><th scope=row>6</th><td>ENST00000633010.1 cds chromosome:GRCh38:CHR_HSCHR14_3_CTG1:105895279:105895294:-1 gene:ENSG00000282274.1 gene_biotype:IG_D_gene transcript_biotype:IG_D_gene gene_symbol:IGHD4-17 description:immunoglobulin heavy diversity 4-17 [Source:HGNC Symbol;Acc:HGNC:5503]</td><td>16</td><td>71E47CB9367D2425A5C45BEB905C00FB</td><td>FALSE</td><td>2</td><td>FALSE</td></tr>
</tbody>
</table>




```R
nsequences
nrow(transcripts)
```


93450



116646



```R
# Assign a random TPM value to each non-duplicated transcript sequence
TPMs <- rep(0, nrow(transcripts))
TPMs[!transcripts$Duplicate] <- rexp(nsequences)

# those that are duplicated are given '0' TPM values. 
```


```R
true.counts <- simReads(

    # the transcript database and the wanted abundances
    '/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/RNA/human_cds/Homo_sapiens.GRCh38.cds.all.LINEWRAP.fa',
    TPMs,
  
    # the name of the output
    "/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/RNA/human_cds/Homo_sapiens_simRNA_1mReads",
  
    # options on the output
    library.size = 1000000,
    read.length = 100,
    truth.in.read.names = FALSE,
  
    # simulating sequencing errors
    simulate.sequencing.error = TRUE,
    quality.reference = NULL,
  
    # parameters for generating paired-end reads.
    paired.end = TRUE,
    fragment.length.min = 125,
    fragment.length.max = 500,
    fragment.length.mean = 250,
    fragment.length.sd = 40,
  
    # manipulating transcript names
    simplify.transcript.names = FALSE)

write.table(x = true.counts, file = '/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/RNA/human_cds/Homo_sapiens.GRCh38.1m_isoform_true_expression.txt', sep = '\t', quote = F, row.names = F)
```


```R
true.counts <- simReads(

    # the transcript database and the wanted abundances
    '/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/RNA/human_cds/Homo_sapiens.GRCh38.cds.all.LINEWRAP.fa',
    TPMs,
  
    # the name of the output
    "/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/RNA/human_cds/Homo_sapiens_simRNA_30mReads",
  
    # options on the output
    library.size = 30000000,
    read.length = 100,
    truth.in.read.names = FALSE,
  
    # simulating sequencing errors
    simulate.sequencing.error = TRUE,
    quality.reference = NULL,
  
    # parameters for generating paired-end reads.
    paired.end = TRUE,
    fragment.length.min = 125,
    fragment.length.max = 500,
    fragment.length.mean = 250,
    fragment.length.sd = 40,
  
    # manipulating transcript names
    simplify.transcript.names = FALSE)

write.table(x = true.counts, file = '/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/RNA/human_cds/Homo_sapiens.GRCh38.30m_isoform_true_expression.txt', sep = '\t', quote = F, row.names = F)
```

# Compare to Truth

## Mouse


```R
mouse_simulated_truth_1m <- read.delim('/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RNA/mouse_cds/Mus_musculus.GRCm38.1m_isoform_true_expression.txt', sep="\t", header=T)
mouse_simulated_test_1m <- read.delim('/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/RNA_mouse_nxf_bench/Mus_musculus_simRNA_1mReads/Mus_musculus_simRNA_1mReads.isoforms.results', sep="\t", header=T)

mouse_simulated_truth_30m <- read.delim('/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RNA/mouse_cds/Mus_musculus.GRCm38.30m_isoform_true_expression.txt', sep="\t", header=T)
mouse_simulated_test_30m <- read.delim('/projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/RESULTS/RNA_mouse_nxf_bench/Mus_musculus_simRNA_30mReads/Mus_musculus_simRNA_30mReads.isoforms.results', sep="\t", header=T)

```


```R
head(mouse_simulated_truth_1m)
head(mouse_simulated_test_1m)
```


<table class="dataframe">
<caption>A data.frame: 6 × 3</caption>
<thead>
	<tr><th></th><th scope=col>TranscriptID</th><th scope=col>Length</th><th scope=col>NReads</th></tr>
	<tr><th></th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>ENSMUST00000177564.1 cds chromosome:GRCm38:14:54122226:54122241:1 gene:ENSMUSG00000096176.1 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:Trdd2 description:T cell receptor delta diversity 2 [Source:MGI Symbol;Acc:MGI:4439546]      </td><td>16</td><td>0</td></tr>
	<tr><th scope=row>2</th><td>ENSMUST00000196221.1 cds chromosome:GRCm38:14:54113468:54113476:1 gene:ENSMUSG00000096749.2 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:Trdd1 description:T cell receptor delta diversity 1 [Source:MGI Symbol;Acc:MGI:4439547]      </td><td> 9</td><td>0</td></tr>
	<tr><th scope=row>3</th><td>ENSMUST00000178537.1 cds chromosome:GRCm38:6:41533201:41533212:1 gene:ENSMUSG00000095668.1 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:Trbd1 description:T cell receptor beta, D region 1 [Source:MGI Symbol;Acc:MGI:4439571]        </td><td>12</td><td>0</td></tr>
	<tr><th scope=row>4</th><td>ENSMUST00000178862.1 cds chromosome:GRCm38:6:41542163:41542176:1 gene:ENSMUSG00000094569.1 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:Trbd2 description:T cell receptor beta, D region 2 [Source:MGI Symbol;Acc:MGI:4439727]        </td><td>14</td><td>0</td></tr>
	<tr><th scope=row>5</th><td>ENSMUST00000179520.1 cds chromosome:GRCm38:12:113430528:113430538:-1 gene:ENSMUSG00000094028.1 gene_biotype:IG_D_gene transcript_biotype:IG_D_gene gene_symbol:Ighd4-1 description:immunoglobulin heavy diversity 4-1 [Source:MGI Symbol;Acc:MGI:4439801]</td><td>11</td><td>0</td></tr>
	<tr><th scope=row>6</th><td>ENSMUST00000179883.1 cds chromosome:GRCm38:12:113448214:113448229:-1 gene:ENSMUSG00000094552.1 gene_biotype:IG_D_gene transcript_biotype:IG_D_gene gene_symbol:Ighd3-2 description:immunoglobulin heavy diversity 3-2 [Source:MGI Symbol;Acc:MGI:4439707]</td><td>16</td><td>0</td></tr>
</tbody>
</table>




<table class="dataframe">
<caption>A data.frame: 6 × 8</caption>
<thead>
	<tr><th></th><th scope=col>transcript_id</th><th scope=col>gene_id</th><th scope=col>length</th><th scope=col>effective_length</th><th scope=col>expected_count</th><th scope=col>TPM</th><th scope=col>FPKM</th><th scope=col>IsoPct</th></tr>
	<tr><th></th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>ENSMUST00000000001_Gnai3-201</td><td>ENSMUSG00000000001_Gnai3</td><td>3262</td><td>3013.28</td><td>0</td><td> 0.00</td><td> 0.00</td><td>  0</td></tr>
	<tr><th scope=row>2</th><td>ENSMUST00000000003_Pbsn-201 </td><td>ENSMUSG00000000003_Pbsn </td><td> 902</td><td> 653.28</td><td>1</td><td> 6.18</td><td> 4.43</td><td>100</td></tr>
	<tr><th scope=row>3</th><td>ENSMUST00000114041_Pbsn-202 </td><td>ENSMUSG00000000003_Pbsn </td><td> 697</td><td> 448.30</td><td>0</td><td> 0.00</td><td> 0.00</td><td>  0</td></tr>
	<tr><th scope=row>4</th><td>ENSMUST00000000028_Cdc45-201</td><td>ENSMUSG00000000028_Cdc45</td><td>2143</td><td>1894.28</td><td>0</td><td> 0.00</td><td> 0.00</td><td>  0</td></tr>
	<tr><th scope=row>5</th><td>ENSMUST00000096990_Cdc45-202</td><td>ENSMUSG00000000028_Cdc45</td><td>1747</td><td>1498.28</td><td>7</td><td>18.87</td><td>13.51</td><td>100</td></tr>
	<tr><th scope=row>6</th><td>ENSMUST00000115585_Cdc45-203</td><td>ENSMUSG00000000028_Cdc45</td><td> 832</td><td> 583.29</td><td>0</td><td> 0.00</td><td> 0.00</td><td>  0</td></tr>
</tbody>
</table>




```R
mouse_simulated_truth_1m_clean <- mouse_simulated_truth_1m %>% 
      separate( TranscriptID, into=c("transcript_id", "CDS", 'location', 'gene_id', 'gene_biotype', 'transcript_biotype', 'gene_symbol'), sep= " ", extra = 'drop') %>%
      mutate(location = str_remove(location, "chromosome:GRCm38:"), 
             gene_id = str_remove(gene_id, 'gene:'), 
             gene_biotype = str_remove(gene_biotype, 'gene_biotype:'), 
             transcript_biotype = str_remove(transcript_biotype, 'transcript_biotype:'), 
             gene_symbol = str_remove(gene_symbol, 'gene_symbol:'),
             transcript_id = sub('\\.[0-9]*$', '', transcript_id),
             gene_id = sub('\\.[0-9]*$', '', gene_id))
```


```R
mouse_simulated_truth_30m_clean <- mouse_simulated_truth_30m %>% 
      separate( TranscriptID, into=c("transcript_id", "CDS", 'location', 'gene_id', 'gene_biotype', 'transcript_biotype', 'gene_symbol'), sep= " ", extra = 'drop') %>%
      mutate(location = str_remove(location, "chromosome:GRCm38:"), 
             gene_id = str_remove(gene_id, 'gene:'), 
             gene_biotype = str_remove(gene_biotype, 'gene_biotype:'), 
             transcript_biotype = str_remove(transcript_biotype, 'transcript_biotype:'), 
             gene_symbol = str_remove(gene_symbol, 'gene_symbol:'),
             transcript_id = sub('\\.[0-9]*$', '', transcript_id),
             gene_id = sub('\\.[0-9]*$', '', gene_id))
#This was used for ensembl CDS file. That file included additional transcripts relative to what we run against in the pipeline. 
```


```R
library(stringi)

mouse_simulated_test_1m <- cbind(mouse_simulated_test_1m, `colnames<-`(stri_split_fixed(mouse_simulated_test_1m$transcript_id, '_', n = 2, simplify = TRUE), c("TranscriptID", "gene_symbol")))
mouse_simulated_test_30m <- cbind(mouse_simulated_test_30m, `colnames<-`(stri_split_fixed(mouse_simulated_test_30m$transcript_id, '_', n = 2, simplify = TRUE), c("TranscriptID", "gene_symbol")))

```


```R
head(mouse_simulated_test_1m)
```


<table class="dataframe">
<caption>A data.frame: 6 × 10</caption>
<thead>
	<tr><th></th><th scope=col>transcript_id</th><th scope=col>gene_id</th><th scope=col>length</th><th scope=col>effective_length</th><th scope=col>expected_count</th><th scope=col>TPM</th><th scope=col>FPKM</th><th scope=col>IsoPct</th><th scope=col>TranscriptID</th><th scope=col>gene_symbol</th></tr>
	<tr><th></th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;fct&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>ENSMUST00000000001_Gnai3-201</td><td>ENSMUSG00000000001_Gnai3</td><td>3262</td><td>3013.28</td><td>0</td><td> 0.00</td><td> 0.00</td><td>  0</td><td>ENSMUST00000000001</td><td>Gnai3-201</td></tr>
	<tr><th scope=row>2</th><td>ENSMUST00000000003_Pbsn-201 </td><td>ENSMUSG00000000003_Pbsn </td><td> 902</td><td> 653.28</td><td>1</td><td> 6.18</td><td> 4.43</td><td>100</td><td>ENSMUST00000000003</td><td>Pbsn-201 </td></tr>
	<tr><th scope=row>3</th><td>ENSMUST00000114041_Pbsn-202 </td><td>ENSMUSG00000000003_Pbsn </td><td> 697</td><td> 448.30</td><td>0</td><td> 0.00</td><td> 0.00</td><td>  0</td><td>ENSMUST00000114041</td><td>Pbsn-202 </td></tr>
	<tr><th scope=row>4</th><td>ENSMUST00000000028_Cdc45-201</td><td>ENSMUSG00000000028_Cdc45</td><td>2143</td><td>1894.28</td><td>0</td><td> 0.00</td><td> 0.00</td><td>  0</td><td>ENSMUST00000000028</td><td>Cdc45-201</td></tr>
	<tr><th scope=row>5</th><td>ENSMUST00000096990_Cdc45-202</td><td>ENSMUSG00000000028_Cdc45</td><td>1747</td><td>1498.28</td><td>7</td><td>18.87</td><td>13.51</td><td>100</td><td>ENSMUST00000096990</td><td>Cdc45-202</td></tr>
	<tr><th scope=row>6</th><td>ENSMUST00000115585_Cdc45-203</td><td>ENSMUSG00000000028_Cdc45</td><td> 832</td><td> 583.29</td><td>0</td><td> 0.00</td><td> 0.00</td><td>  0</td><td>ENSMUST00000115585</td><td>Cdc45-203</td></tr>
</tbody>
</table>




```R
mouse_1m_joined_data <- dplyr::left_join(mouse_simulated_truth_1m_clean, mouse_simulated_test_1m, by = c('transcript_id' = 'TranscriptID'))
mouse_30m_joined_data <- dplyr::left_join(mouse_simulated_truth_30m_clean, mouse_simulated_test_30m, by = c('transcript_id' = 'TranscriptID'))
```


```R
head(mouse_1m_joined_data)
```


<table class="dataframe">
<caption>A data.frame: 6 × 18</caption>
<thead>
	<tr><th></th><th scope=col>transcript_id</th><th scope=col>CDS</th><th scope=col>location</th><th scope=col>gene_id.x</th><th scope=col>gene_biotype</th><th scope=col>transcript_biotype</th><th scope=col>gene_symbol.x</th><th scope=col>Length</th><th scope=col>NReads</th><th scope=col>transcript_id.y</th><th scope=col>gene_id.y</th><th scope=col>length</th><th scope=col>effective_length</th><th scope=col>expected_count</th><th scope=col>TPM</th><th scope=col>FPKM</th><th scope=col>IsoPct</th><th scope=col>gene_symbol.y</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;fct&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>ENSMUST00000177564</td><td>cds</td><td>14:54122226:54122241:1   </td><td>ENSMUSG00000096176</td><td>TR_D_gene</td><td>TR_D_gene</td><td>Trdd2  </td><td>16</td><td>0</td><td>ENSMUST00000177564_Trdd2-201  </td><td>ENSMUSG00000096176_Trdd2  </td><td>16</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>Trdd2-201  </td></tr>
	<tr><th scope=row>2</th><td>ENSMUST00000196221</td><td>cds</td><td>14:54113468:54113476:1   </td><td>ENSMUSG00000096749</td><td>TR_D_gene</td><td>TR_D_gene</td><td>Trdd1  </td><td> 9</td><td>0</td><td>ENSMUST00000196221_Trdd1-202  </td><td>ENSMUSG00000096749_Trdd1  </td><td> 9</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>Trdd1-202  </td></tr>
	<tr><th scope=row>3</th><td>ENSMUST00000178537</td><td>cds</td><td>6:41533201:41533212:1    </td><td>ENSMUSG00000095668</td><td>TR_D_gene</td><td>TR_D_gene</td><td>Trbd1  </td><td>12</td><td>0</td><td>ENSMUST00000178537_Trbd1-201  </td><td>ENSMUSG00000095668_Trbd1  </td><td>12</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>Trbd1-201  </td></tr>
	<tr><th scope=row>4</th><td>ENSMUST00000178862</td><td>cds</td><td>6:41542163:41542176:1    </td><td>ENSMUSG00000094569</td><td>TR_D_gene</td><td>TR_D_gene</td><td>Trbd2  </td><td>14</td><td>0</td><td>ENSMUST00000178862_Trbd2-201  </td><td>ENSMUSG00000094569_Trbd2  </td><td>14</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>Trbd2-201  </td></tr>
	<tr><th scope=row>5</th><td>ENSMUST00000179520</td><td>cds</td><td>12:113430528:113430538:-1</td><td>ENSMUSG00000094028</td><td>IG_D_gene</td><td>IG_D_gene</td><td>Ighd4-1</td><td>11</td><td>0</td><td>ENSMUST00000179520_Ighd4-1-201</td><td>ENSMUSG00000094028_Ighd4-1</td><td>11</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>Ighd4-1-201</td></tr>
	<tr><th scope=row>6</th><td>ENSMUST00000179883</td><td>cds</td><td>12:113448214:113448229:-1</td><td>ENSMUSG00000094552</td><td>IG_D_gene</td><td>IG_D_gene</td><td>Ighd3-2</td><td>16</td><td>0</td><td>ENSMUST00000179883_Ighd3-2-201</td><td>ENSMUSG00000094552_Ighd3-2</td><td>16</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>Ighd3-2-201</td></tr>
</tbody>
</table>




```R
head(mouse_1m_joined_data)
```


<table class="dataframe">
<caption>A data.frame: 6 × 18</caption>
<thead>
	<tr><th></th><th scope=col>transcript_id</th><th scope=col>CDS</th><th scope=col>location</th><th scope=col>gene_id.x</th><th scope=col>gene_biotype</th><th scope=col>transcript_biotype</th><th scope=col>gene_symbol.x</th><th scope=col>Length</th><th scope=col>NReads</th><th scope=col>transcript_id.y</th><th scope=col>gene_id.y</th><th scope=col>length</th><th scope=col>effective_length</th><th scope=col>expected_count</th><th scope=col>TPM</th><th scope=col>FPKM</th><th scope=col>IsoPct</th><th scope=col>gene_symbol.y</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;fct&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>ENSMUST00000177564</td><td>cds</td><td>14:54122226:54122241:1   </td><td>ENSMUSG00000096176</td><td>TR_D_gene</td><td>TR_D_gene</td><td>Trdd2  </td><td>16</td><td>0</td><td>ENSMUST00000177564_Trdd2-201  </td><td>ENSMUSG00000096176_Trdd2  </td><td>16</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>Trdd2-201  </td></tr>
	<tr><th scope=row>2</th><td>ENSMUST00000196221</td><td>cds</td><td>14:54113468:54113476:1   </td><td>ENSMUSG00000096749</td><td>TR_D_gene</td><td>TR_D_gene</td><td>Trdd1  </td><td> 9</td><td>0</td><td>ENSMUST00000196221_Trdd1-202  </td><td>ENSMUSG00000096749_Trdd1  </td><td> 9</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>Trdd1-202  </td></tr>
	<tr><th scope=row>3</th><td>ENSMUST00000178537</td><td>cds</td><td>6:41533201:41533212:1    </td><td>ENSMUSG00000095668</td><td>TR_D_gene</td><td>TR_D_gene</td><td>Trbd1  </td><td>12</td><td>0</td><td>ENSMUST00000178537_Trbd1-201  </td><td>ENSMUSG00000095668_Trbd1  </td><td>12</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>Trbd1-201  </td></tr>
	<tr><th scope=row>4</th><td>ENSMUST00000178862</td><td>cds</td><td>6:41542163:41542176:1    </td><td>ENSMUSG00000094569</td><td>TR_D_gene</td><td>TR_D_gene</td><td>Trbd2  </td><td>14</td><td>0</td><td>ENSMUST00000178862_Trbd2-201  </td><td>ENSMUSG00000094569_Trbd2  </td><td>14</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>Trbd2-201  </td></tr>
	<tr><th scope=row>5</th><td>ENSMUST00000179520</td><td>cds</td><td>12:113430528:113430538:-1</td><td>ENSMUSG00000094028</td><td>IG_D_gene</td><td>IG_D_gene</td><td>Ighd4-1</td><td>11</td><td>0</td><td>ENSMUST00000179520_Ighd4-1-201</td><td>ENSMUSG00000094028_Ighd4-1</td><td>11</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>Ighd4-1-201</td></tr>
	<tr><th scope=row>6</th><td>ENSMUST00000179883</td><td>cds</td><td>12:113448214:113448229:-1</td><td>ENSMUSG00000094552</td><td>IG_D_gene</td><td>IG_D_gene</td><td>Ighd3-2</td><td>16</td><td>0</td><td>ENSMUST00000179883_Ighd3-2-201</td><td>ENSMUSG00000094552_Ighd3-2</td><td>16</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>Ighd3-2-201</td></tr>
</tbody>
</table>




```R
plot(mouse_1m_joined_data$NReads, mouse_1m_joined_data$expected_count, xlab = 'True Read Counts', ylab = 'RSEM Expected Count')
```


    
[[images/output_30_0.png]]
    



```R
plot(mouse_30m_joined_data$NReads, mouse_30m_joined_data$expected_count, xlab = 'True Read Counts', ylab = 'RSEM Expected Count')
```


    
[[images/output_31_0.png]]
    



```R
mouse_1m_joined_data %>% filter(is.na(effective_length))
mouse_30m_joined_data %>% filter(is.na(effective_length))

# checking the join. 
```


<table class="dataframe">
<caption>A data.frame: 0 × 18</caption>
<thead>
	<tr><th scope=col>transcript_id</th><th scope=col>CDS</th><th scope=col>location</th><th scope=col>gene_id.x</th><th scope=col>gene_biotype</th><th scope=col>transcript_biotype</th><th scope=col>gene_symbol.x</th><th scope=col>Length</th><th scope=col>NReads</th><th scope=col>transcript_id.y</th><th scope=col>gene_id.y</th><th scope=col>length</th><th scope=col>effective_length</th><th scope=col>expected_count</th><th scope=col>TPM</th><th scope=col>FPKM</th><th scope=col>IsoPct</th><th scope=col>gene_symbol.y</th></tr>
	<tr><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;fct&gt;</th></tr>
</thead>
<tbody>
</tbody>
</table>




<table class="dataframe">
<caption>A data.frame: 0 × 18</caption>
<thead>
	<tr><th scope=col>transcript_id</th><th scope=col>CDS</th><th scope=col>location</th><th scope=col>gene_id.x</th><th scope=col>gene_biotype</th><th scope=col>transcript_biotype</th><th scope=col>gene_symbol.x</th><th scope=col>Length</th><th scope=col>NReads</th><th scope=col>transcript_id.y</th><th scope=col>gene_id.y</th><th scope=col>length</th><th scope=col>effective_length</th><th scope=col>expected_count</th><th scope=col>TPM</th><th scope=col>FPKM</th><th scope=col>IsoPct</th><th scope=col>gene_symbol.y</th></tr>
	<tr><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;fct&gt;</th></tr>
</thead>
<tbody>
</tbody>
</table>





I have an Ensembl ID, what can I tell about it from the ID?

An Ensembl stable ID consists of five parts: ENS(species)(object type)(identifier).(version).

    The first part, 'ENS', tells you that it's an Ensembl ID
    The second part is a three-letter species code. For human, there is no species code so IDs are in the form ENS(object type)(identifier).(version). A list of the other species codes can be found here.
    The third part is a one- or two-letter object type. For example E for exon, FM for protein family, G for gene, GT for gene tree, P for protein, R for regulatory feature and T for transcript.
    The identifier is the number to that object. Combinations of prefixes and identifiers are unique.
    Versions indicate how many times that model has changed during its time in Ensembl. This document explains how we determine that a model has changed sufficiently to update version number. History pages for features show you when these changes took place.

Using this information we can make assertions about an Ensembl ID. For example ENSMUSG00000017167.6. From this we can see that it's an Ensembl ID (ENS), from mouse (MUS), it's a gene (G) and it's on its sixth version (.6).



## Human


```R
human_simulated_truth_1m <- read.delim('/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/RNA/human_cds/Homo_sapiens.GRCh38.1m_isoform_true_expression.txt', sep="\t", header=T)
human_simulated_test_1m <- read.delim('/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/RESULTS/RNA_human_nxf_bench/Homo_sapiens_simRNA_1mReads/Homo_sapiens_simRNA_1mReads.isoforms.results', sep="\t", header=T)

human_simulated_truth_30m <- read.delim('/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/RNA/human_cds/Homo_sapiens.GRCh38.30m_isoform_true_expression.txt', sep="\t", header=T)
human_simulated_test_30m <- read.delim('/projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/RESULTS/RNA_human_nxf_bench/Homo_sapiens_simRNA_30mReads/Homo_sapiens_simRNA_30mReads.isoforms.results', sep="\t", header=T)

```


```R
head(human_simulated_test_1m)
head(human_simulated_truth_1m)
```


<table class="dataframe">
<caption>A data.frame: 6 × 8</caption>
<thead>
	<tr><th></th><th scope=col>transcript_id</th><th scope=col>gene_id</th><th scope=col>length</th><th scope=col>effective_length</th><th scope=col>expected_count</th><th scope=col>TPM</th><th scope=col>FPKM</th><th scope=col>IsoPct</th></tr>
	<tr><th></th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>ENST00000373020_TSPAN6-201</td><td>ENSG00000000003_TSPAN6</td><td>3768</td><td>3519.41</td><td>1.23</td><td> 1.33</td><td> 1.01</td><td> 2.85</td></tr>
	<tr><th scope=row>2</th><td>ENST00000494424_TSPAN6-202</td><td>ENSG00000000003_TSPAN6</td><td> 820</td><td> 571.41</td><td>0.00</td><td> 0.00</td><td> 0.00</td><td> 0.00</td></tr>
	<tr><th scope=row>3</th><td>ENST00000496771_TSPAN6-203</td><td>ENSG00000000003_TSPAN6</td><td>1025</td><td> 776.41</td><td>0.00</td><td> 0.00</td><td> 0.00</td><td> 0.00</td></tr>
	<tr><th scope=row>4</th><td>ENST00000612152_TSPAN6-204</td><td>ENSG00000000003_TSPAN6</td><td>3796</td><td>3547.41</td><td>0.00</td><td> 0.00</td><td> 0.00</td><td> 0.00</td></tr>
	<tr><th scope=row>5</th><td>ENST00000614008_TSPAN6-205</td><td>ENSG00000000003_TSPAN6</td><td> 900</td><td> 651.41</td><td>7.77</td><td>45.42</td><td>34.38</td><td>97.15</td></tr>
	<tr><th scope=row>6</th><td>ENST00000373031_TNMD-201  </td><td>ENSG00000000005_TNMD  </td><td>1205</td><td> 956.41</td><td>0.00</td><td> 0.00</td><td> 0.00</td><td> 0.00</td></tr>
</tbody>
</table>




<table class="dataframe">
<caption>A data.frame: 6 × 3</caption>
<thead>
	<tr><th></th><th scope=col>TranscriptID</th><th scope=col>Length</th><th scope=col>NReads</th></tr>
	<tr><th></th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>ENST00000631435.1 cds chromosome:GRCh38:CHR_HSCHR7_2_CTG6:142847306:142847317:1 gene:ENSG00000282253.1 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:TRBD1 description:T cell receptor beta diversity 1 [Source:HGNC Symbol;Acc:HGNC:12158]       </td><td>12</td><td>0</td></tr>
	<tr><th scope=row>2</th><td>ENST00000415118.1 cds chromosome:GRCh38:14:22438547:22438554:1 gene:ENSG00000223997.1 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:TRDD1 description:T cell receptor delta diversity 1 [Source:HGNC Symbol;Acc:HGNC:12254]                       </td><td> 8</td><td>0</td></tr>
	<tr><th scope=row>3</th><td>ENST00000448914.1 cds chromosome:GRCh38:14:22449113:22449125:1 gene:ENSG00000228985.1 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:TRDD3 description:T cell receptor delta diversity 3 [Source:HGNC Symbol;Acc:HGNC:12256]                       </td><td>13</td><td>0</td></tr>
	<tr><th scope=row>4</th><td>ENST00000434970.2 cds chromosome:GRCh38:14:22439007:22439015:1 gene:ENSG00000237235.2 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:TRDD2 description:T cell receptor delta diversity 2 [Source:HGNC Symbol;Acc:HGNC:12255]                       </td><td> 9</td><td>0</td></tr>
	<tr><th scope=row>5</th><td>ENST00000632684.1 cds chromosome:GRCh38:7:142786213:142786224:1 gene:ENSG00000282431.1 gene_biotype:TR_D_gene transcript_biotype:TR_D_gene gene_symbol:TRBD1 description:T cell receptor beta diversity 1 [Source:HGNC Symbol;Acc:HGNC:12158]                       </td><td>12</td><td>0</td></tr>
	<tr><th scope=row>6</th><td>ENST00000633010.1 cds chromosome:GRCh38:CHR_HSCHR14_3_CTG1:105895279:105895294:-1 gene:ENSG00000282274.1 gene_biotype:IG_D_gene transcript_biotype:IG_D_gene gene_symbol:IGHD4-17 description:immunoglobulin heavy diversity 4-17 [Source:HGNC Symbol;Acc:HGNC:5503]</td><td>16</td><td>0</td></tr>
</tbody>
</table>




```R
human_simulated_truth_1m_clean <- human_simulated_truth_1m %>% 
      separate( TranscriptID, into=c("transcript_id", "CDS", 'location', 'gene_id', 'gene_biotype', 'transcript_biotype', 'gene_symbol'), sep= " ", extra = 'drop') %>%
      mutate(location = str_remove(location, "chromosome:GRCh38:"), 
             gene_id = str_remove(gene_id, 'gene:'), 
             gene_biotype = str_remove(gene_biotype, 'gene_biotype:'), 
             transcript_biotype = str_remove(transcript_biotype, 'transcript_biotype:'), 
             gene_symbol = str_remove(gene_symbol, 'gene_symbol:'),
             transcript_id = sub('\\.[0-9]*$', '', transcript_id),
             gene_id = sub('\\.[0-9]*$', '', gene_id))
#This was used for ensembl CDS file. That file included additional transcripts relative to what we run against in the pipeline. 
```

    Warning message:
    “Expected 7 pieces. Missing pieces filled with `NA` in 387 rows [776, 777, 778, 779, 780, 961, 1182, 1183, 1205, 1206, 1248, 1256, 1364, 1365, 1444, 1445, 1523, 1524, 1630, 1720, ...].”



```R
human_simulated_truth_30m_clean <- human_simulated_truth_30m %>% 
      separate( TranscriptID, into=c("transcript_id", "CDS", 'location', 'gene_id', 'gene_biotype', 'transcript_biotype', 'gene_symbol'), sep= " ", extra = 'drop') %>%
      mutate(location = str_remove(location, "chromosome:GRCh38:"), 
             gene_id = str_remove(gene_id, 'gene:'), 
             gene_biotype = str_remove(gene_biotype, 'gene_biotype:'), 
             transcript_biotype = str_remove(transcript_biotype, 'transcript_biotype:'), 
             gene_symbol = str_remove(gene_symbol, 'gene_symbol:'),
             transcript_id = sub('\\.[0-9]*$', '', transcript_id),
             gene_id = sub('\\.[0-9]*$', '', gene_id))
#This was used for ensembl CDS file. That file included additional transcripts relative to what we run against in the pipeline. 
```

    Warning message:
    “Expected 7 pieces. Missing pieces filled with `NA` in 387 rows [776, 777, 778, 779, 780, 961, 1182, 1183, 1205, 1206, 1248, 1256, 1364, 1365, 1444, 1445, 1523, 1524, 1630, 1720, ...].”



```R
head(human_simulated_truth_1m_clean)
```


<table class="dataframe">
<caption>A data.frame: 6 × 9</caption>
<thead>
	<tr><th></th><th scope=col>transcript_id</th><th scope=col>CDS</th><th scope=col>location</th><th scope=col>gene_id</th><th scope=col>gene_biotype</th><th scope=col>transcript_biotype</th><th scope=col>gene_symbol</th><th scope=col>Length</th><th scope=col>NReads</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>ENST00000631435</td><td>cds</td><td>CHR_HSCHR7_2_CTG6:142847306:142847317:1  </td><td>ENSG00000282253</td><td>TR_D_gene</td><td>TR_D_gene</td><td>TRBD1   </td><td>12</td><td>0</td></tr>
	<tr><th scope=row>2</th><td>ENST00000415118</td><td>cds</td><td>14:22438547:22438554:1                   </td><td>ENSG00000223997</td><td>TR_D_gene</td><td>TR_D_gene</td><td>TRDD1   </td><td> 8</td><td>0</td></tr>
	<tr><th scope=row>3</th><td>ENST00000448914</td><td>cds</td><td>14:22449113:22449125:1                   </td><td>ENSG00000228985</td><td>TR_D_gene</td><td>TR_D_gene</td><td>TRDD3   </td><td>13</td><td>0</td></tr>
	<tr><th scope=row>4</th><td>ENST00000434970</td><td>cds</td><td>14:22439007:22439015:1                   </td><td>ENSG00000237235</td><td>TR_D_gene</td><td>TR_D_gene</td><td>TRDD2   </td><td> 9</td><td>0</td></tr>
	<tr><th scope=row>5</th><td>ENST00000632684</td><td>cds</td><td>7:142786213:142786224:1                  </td><td>ENSG00000282431</td><td>TR_D_gene</td><td>TR_D_gene</td><td>TRBD1   </td><td>12</td><td>0</td></tr>
	<tr><th scope=row>6</th><td>ENST00000633010</td><td>cds</td><td>CHR_HSCHR14_3_CTG1:105895279:105895294:-1</td><td>ENSG00000282274</td><td>IG_D_gene</td><td>IG_D_gene</td><td>IGHD4-17</td><td>16</td><td>0</td></tr>
</tbody>
</table>




```R
library(stringi)

human_simulated_test_1m <- cbind(human_simulated_test_1m, `colnames<-`(stri_split_fixed(human_simulated_test_1m$transcript_id, '_', n = 2, simplify = TRUE), c("TranscriptID", "gene_symbol")))
human_simulated_test_30m <- cbind(human_simulated_test_30m, `colnames<-`(stri_split_fixed(human_simulated_test_30m$transcript_id, '_', n = 2, simplify = TRUE), c("TranscriptID", "gene_symbol")))

```


```R
human_1m_joined_data <- dplyr::left_join(human_simulated_truth_1m_clean, human_simulated_test_1m, by = c('transcript_id' = 'TranscriptID'))
human_30m_joined_data <- dplyr::left_join(human_simulated_truth_30m_clean, human_simulated_test_30m, by = c('transcript_id' = 'TranscriptID'))
```


```R
head(human_1m_joined_data)
```


<table class="dataframe">
<caption>A data.frame: 6 × 18</caption>
<thead>
	<tr><th></th><th scope=col>transcript_id</th><th scope=col>CDS</th><th scope=col>location</th><th scope=col>gene_id.x</th><th scope=col>gene_biotype</th><th scope=col>transcript_biotype</th><th scope=col>gene_symbol.x</th><th scope=col>Length</th><th scope=col>NReads</th><th scope=col>transcript_id.y</th><th scope=col>gene_id.y</th><th scope=col>length</th><th scope=col>effective_length</th><th scope=col>expected_count</th><th scope=col>TPM</th><th scope=col>FPKM</th><th scope=col>IsoPct</th><th scope=col>gene_symbol.y</th></tr>
	<tr><th></th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;fct&gt;</th></tr>
</thead>
<tbody>
	<tr><th scope=row>1</th><td>ENST00000631435</td><td>cds</td><td>CHR_HSCHR7_2_CTG6:142847306:142847317:1  </td><td>ENSG00000282253</td><td>TR_D_gene</td><td>TR_D_gene</td><td>TRBD1   </td><td>12</td><td>0</td><td>ENST00000631435_TRBD1-201   </td><td>ENSG00000282253_TRBD1   </td><td>12</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>TRBD1-201   </td></tr>
	<tr><th scope=row>2</th><td>ENST00000415118</td><td>cds</td><td>14:22438547:22438554:1                   </td><td>ENSG00000223997</td><td>TR_D_gene</td><td>TR_D_gene</td><td>TRDD1   </td><td> 8</td><td>0</td><td>ENST00000415118_TRDD1-201   </td><td>ENSG00000223997_TRDD1   </td><td> 8</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>TRDD1-201   </td></tr>
	<tr><th scope=row>3</th><td>ENST00000448914</td><td>cds</td><td>14:22449113:22449125:1                   </td><td>ENSG00000228985</td><td>TR_D_gene</td><td>TR_D_gene</td><td>TRDD3   </td><td>13</td><td>0</td><td>ENST00000448914_TRDD3-201   </td><td>ENSG00000228985_TRDD3   </td><td>13</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>TRDD3-201   </td></tr>
	<tr><th scope=row>4</th><td>ENST00000434970</td><td>cds</td><td>14:22439007:22439015:1                   </td><td>ENSG00000237235</td><td>TR_D_gene</td><td>TR_D_gene</td><td>TRDD2   </td><td> 9</td><td>0</td><td>ENST00000434970_TRDD2-201   </td><td>ENSG00000237235_TRDD2   </td><td> 9</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>TRDD2-201   </td></tr>
	<tr><th scope=row>5</th><td>ENST00000632684</td><td>cds</td><td>7:142786213:142786224:1                  </td><td>ENSG00000282431</td><td>TR_D_gene</td><td>TR_D_gene</td><td>TRBD1   </td><td>12</td><td>0</td><td>ENST00000632684_TRBD1-202   </td><td>ENSG00000282431_TRBD1   </td><td>12</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>TRBD1-202   </td></tr>
	<tr><th scope=row>6</th><td>ENST00000633010</td><td>cds</td><td>CHR_HSCHR14_3_CTG1:105895279:105895294:-1</td><td>ENSG00000282274</td><td>IG_D_gene</td><td>IG_D_gene</td><td>IGHD4-17</td><td>16</td><td>0</td><td>ENST00000633010_IGHD4-17-202</td><td>ENSG00000282274_IGHD4-17</td><td>16</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>IGHD4-17-202</td></tr>
</tbody>
</table>




```R
plot(human_1m_joined_data$NReads, human_1m_joined_data$expected_count, xlab = 'True Read Counts', ylab = 'RSEM Expected Count')
```


    
[[images/output_43_0.png]]
    



```R
plot(human_30m_joined_data$NReads, human_30m_joined_data$expected_count, xlab = 'True Read Counts', ylab = 'RSEM Expected Count')
```


    
[[images/output_44_0.png]]
    



```R
human_1m_joined_data %>% filter(is.na(effective_length))
human_30m_joined_data %>% filter(is.na(effective_length))
# checking the join. 
```


<table class="dataframe">
<caption>A data.frame: 0 × 18</caption>
<thead>
	<tr><th scope=col>transcript_id</th><th scope=col>CDS</th><th scope=col>location</th><th scope=col>gene_id.x</th><th scope=col>gene_biotype</th><th scope=col>transcript_biotype</th><th scope=col>gene_symbol.x</th><th scope=col>Length</th><th scope=col>NReads</th><th scope=col>transcript_id.y</th><th scope=col>gene_id.y</th><th scope=col>length</th><th scope=col>effective_length</th><th scope=col>expected_count</th><th scope=col>TPM</th><th scope=col>FPKM</th><th scope=col>IsoPct</th><th scope=col>gene_symbol.y</th></tr>
	<tr><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;fct&gt;</th></tr>
</thead>
<tbody>
</tbody>
</table>




<table class="dataframe">
<caption>A data.frame: 0 × 18</caption>
<thead>
	<tr><th scope=col>transcript_id</th><th scope=col>CDS</th><th scope=col>location</th><th scope=col>gene_id.x</th><th scope=col>gene_biotype</th><th scope=col>transcript_biotype</th><th scope=col>gene_symbol.x</th><th scope=col>Length</th><th scope=col>NReads</th><th scope=col>transcript_id.y</th><th scope=col>gene_id.y</th><th scope=col>length</th><th scope=col>effective_length</th><th scope=col>expected_count</th><th scope=col>TPM</th><th scope=col>FPKM</th><th scope=col>IsoPct</th><th scope=col>gene_symbol.y</th></tr>
	<tr><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;chr&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;fct&gt;</th><th scope=col>&lt;int&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;dbl&gt;</th><th scope=col>&lt;fct&gt;</th></tr>
</thead>
<tbody>
</tbody>
</table>




```R

```
