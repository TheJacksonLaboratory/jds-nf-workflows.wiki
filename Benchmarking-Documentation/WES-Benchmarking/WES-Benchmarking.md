# WES Benchmarking Generation

For WES benchmarking, the [NEAT package.](https://github.com/ncsa/NEAT) was used. This package can generate fastq, 'gold standard' (truth) VCF, and 'gold standard' (truth) BAM files. The package inserts SNP and InDels into a provided fasta reference. In simulating insertions of SNPs and InDels, NEAT can be provided a VCF file with variants, or can generate SNP and InDel regions de novo. In both cases, NEAT outputs a 'truth' VCF files that contains a total accounting of the modified genome positions, which is used for validating variant calling tools. For this project, NEAT was allowed to add variants de novo. 

The main issue with NEAT is that it generates mutations genome wide when you use a target BED file. This required a two step simulation run. The first is used to generated an array of mutations, the second is re-running the simulation using just those mutations that are present in the target regions. 

The second issue is that NEAT under-simulates coverage based on your request. In my experience, it was ~2x lower than expectation (e.g., if you want 60x as for 120x). 

Steps:   

1. Obtain BED and reference files.
2. Modify BED and reference file as needed. Split by chr, remove non-primary chr etc. 
3. Run NEAT to get gold truth files.
4. Adjust gold truth files to restrict to target regions.
5. Re-run NEAT to generate simulated reads for subsequent benchmarking. 
6. Run pipeline
7. Validate results. 

# Validation Results

[Validation results are available here](WES-Benchmark-Validation)

# Generation of Data


The following GitHub repository was used:

```
git clone https://github.com/ncsa/NEAT.git

# Specifically code from the following commit was used: 
# https://github.com/ncsa/NEAT/commit/1d7b6146b95814ce18b99bcf2fac27d286df3300
```

## Mouse

The following BED file was used: 

```
WES_bench/Mouse/mm10Exome_v4_12-19.1.mm10.baits_merged.bed
```

The following reference file was used: 

```
conda activate cleanenv

cp /projects/omics_share/mouse/GRCm38/genome/sequence/ensembl/v102/Mus_musculus.GRCm38.dna.toplevel.fa reference_input/.

samtools faidx reference_input/Mus_musculus.GRCm38.dna.toplevel.fa

samtools faidx Mus_musculus.GRCm38.dna.toplevel.fa 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 X Y > reference_input/Mus_musculus.GRCm38.dna.primary_CHR_Only.fa

cd reference_input/

faidx --split-files reference_input/Mus_musculus.GRCm38.dna.primary_CHR_Only.fa

rm Mus_musculus.GRCm38.dna.primary_CHR_Only.fa.fai Mus_musculus.GRCm38.dna.toplevel.fa Mus_musculus.GRCm38.dna.toplevel.fa.fai Mus_musculus.GRCm38.dna.primary_CHR_Only.fa
```

### Submission Script

```
#!/bin/bash

for i in `ls reference_input/*.fa`
do
	chrname=`basename ${i%.fa}`
	sbatch --job-name mouse_$chrname --output mouse_$chrname-%j sim_reads_mouse_firstPass.sh $i 
done
```


### `sim_reads_mouse_firstPass.sh`

```
#!/bin/bash

#SBATCH --ntasks=1
#SBATCH --time=72:00:00
#SBATCH --mem=50G
#SBATCH --mail-user=mike.lloyd@jax.org
#SBATCH --mail-type=END,FAIL
#SBATCH -p compute
#SBATCH -q batch

cd $SLURM_SUBMIT_DIR

module load singularity

echo $1

filename=`basename ${1%.fa}`

python /projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/NEAT/gen_reads.py \
        -r $1 \
        -R 150 \
        -o Mus_musculus.GRCm38_simVar_60x_$filename \
        -c 120 \
        -to 0.02 \
        -E 0.001 \
        --vcf \
        --pe 350 30 \
        -tr target_beds/mm10Exome_v4_12-19.1.mm10.baits_merged.bed \
        --no-fastq
```
### Post First Run Build

```
conda activate cleanenv

gunzip *golden*
ls *.vcf | xargs -n1 bgzip

for i in `ls *vcf.gz`
do
tabix -f -p vcf $i
done

ls *.vcf.gz > vcfout.list

bcftools merge -m none --file-list vcfout.list -Oz -o Mus_musculus.GRCm38_simVar_60x_ALLchr_golden.vcf.gz

vcf-sort Mus_musculus.GRCm38_simVar_60x_ALLchr_golden.vcf.gz > Mus_musculus.GRCm38_simVar_60x_ALLchr_golden_sorted.vcf

vcftools --vcf Mus_musculus.GRCm38_simVar_60x_ALLchr_golden_sorted.vcf --out Mus_musculus.GRCm38_simVar_60x_ALLchr_golden_WES_intersect --bed target_beds/mm10Exome_v4_12-19.1.mm10.baits_merged.bed --recode --recode-INFO-all

mv *_golden* gold_truth_vcf/
mv mouse* stout
```


### Submission Script Second Run

```
#!/bin/bash

for i in `ls reference_input/*.fa`
do
	chrname=`basename ${i%.fa}`
	sbatch --job-name mouse_$chrname --output mouse_$chrname-%j sim_reads_mouse_secondPass.sh $i 
done
```


### `sim_reads_mouse_secondPass.sh`


```
#!/bin/bash

#SBATCH --ntasks=1
#SBATCH --time=72:00:00
#SBATCH --mem=50G
#SBATCH --mail-user=mike.lloyd@jax.org
#SBATCH --mail-type=END,FAIL
#SBATCH -p compute
#SBATCH -q batch

cd $SLURM_SUBMIT_DIR

module load singularity

echo $1

filename=`basename ${1%.fa}`

python /projects/omics_share/mouse/GRCm38/supporting_files/benchmarking_data/NEAT/gen_reads.py \
		-r $1 \
		-R 150 \
		-o Mus_musculus.GRCm38_simVar_60x_$filename \
		-c 120 \
		-M 0 \
		-to 0.02 \
		--vcf \
		-E 0.001 \
		-v gold_truth_vcf/Mus_musculus.GRCm38_simVar_60x_ALLchr_golden_WES_intersect.recode.vcf \
		--pe 350 30 \
		-tr target_beds/mm10Exome_v4_12-19.1.mm10.baits_merged.bed
```



### Post File Build

```
conda activate cleanenv

cat *read1.fq.gz >  Mus_musculus.GRCm38_simVar_60x_allChr_R1_001.fastq.gz

cat *read2.fq.gz >  Mus_musculus.GRCm38_simVar_60x_allChr_R2_001.fastq.gz

gunzip *golden*
ls *.vcf | xargs -n1 bgzip

for i in `ls *vcf.gz`
do
tabix -f -p vcf $i
done

ls *.vcf.gz > vcfout.list

bcftools merge -m none --file-list vcfout.list -Oz -o Mus_musculus.GRCm38_simVar_60x_FINAL_ALLchr_golden.vcf.gz

gunzip Mus_musculus.GRCm38_simVar_60x_FINAL_ALLchr_golden.vcf.gz

mv *golden* gold_truth_vcf
mv mouse* stdout 
mv *allChr*fastq.gz simulated_60x_AllChr
mv *.fq.gz simulated_60x_individual_chr
```


## Human

The following BED file was use: 

```
WES_bench/Human/hg38_liftover_agilent_SureSelect_V4_pChrM_probes.bed

grep -v '_' hg38_liftover_agilent_SureSelect_V4_pChrM_probes.bed > hg38_liftover_agilent_SureSelect_V4_pChrM_PrimaryOnly_probes.bed
# remove non primary chr
```


The following reference file was used: 

```
conda activate cleanenv 

cp /projects/omics_share/human/GRCh38/genome/sequence/gatk/Homo_sapiens_assembly38.fasta reference_input/

samtools faidx reference_input/Homo_sapiens_assembly38.fasta chr1 chr2 chr3 chr4 chr5 chr6 chr7 chr8 chr9 chr10 chr11 chr12 chr13 chr14 chr15 chr16 chr17 chr18 chr19 chr20 chr21 chr22 chrM chrX chrY > reference_input/Homo_sapiens.GRCh38.dna.CHR_Only.fa

cd reference_input

faidx --split-files Homo_sapiens.GRCh38.dna.CHR_Only.fa

rm Homo_sapiens_assembly38.fasta Homo_sapiens_assembly38.fasta.fai Homo_sapiens.GRCh38.dna.CHR_Only.fa Homo_sapiens.GRCh38.dna.CHR_Only.fa.fai
```


### Submission Script

```
#!/bin/bash

for i in `ls reference_input/chr*.fa`
do
	chrname=`basename ${i%.fa}`
	sbatch --job-name human_$chrname --output human_$chrname-%j sim_reads_human_firstPass.sh $i 
done
```

### `sim_reads_human_firstPass.sh`

```
#!/bin/bash

#SBATCH --job-name=Human_NeatGenReads_WES
#SBATCH --ntasks=1
#SBATCH --time=72:00:00
#SBATCH --mem=50G
#SBATCH --mail-user=mike.lloyd@jax.org
#SBATCH --mail-type=END,FAIL
#SBATCH -p compute
#SBATCH -q batch
#SBATCH --output=slurm-%j.out

cd $SLURM_SUBMIT_DIR

module load singularity

filename=`basename ${1%.fa}`

python /projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/NEAT/gen_reads.py \
        -r $1 \
        -R 150 \
        -o Homo_sapiens.GRCh38_simVar_60x_$filename \
        -c 120 \
        -to 0.02 \
        -E 0.001 \
        --vcf \
        --pe 350 30 \
        -tr target_beds/hg38_liftover_agilent_SureSelect_V4_pChrM_PrimaryOnly_probes.bed \
        --no-fastq
```

### Post First Run Build

```
conda activate cleanenv 

gunzip *golden*
ls *.vcf | xargs -n1 bgzip

for i in `ls *vcf.gz`
do
tabix -f -p vcf $i
done

ls *.vcf.gz > vcfout.list

conda activate cleanenv

bcftools merge -m none --file-list vcfout.list -Oz -o Homo_sapiens.GRCh38_simVar_60x_ALLchr_golden.vcf.gz

vcf-sort Homo_sapiens.GRCh38_simVar_60x_ALLchr_golden.vcf.gz > Homo_sapiens.GRCh38_simVar_60x_ALLchr_golden_sorted.vcf

vcftools --vcf Homo_sapiens.GRCh38_simVar_60x_ALLchr_golden_sorted.vcf --out Homo_sapiens.GRCh38_simVar_60x_ALLchr_golden_WES_intersect --bed target_beds/hg38_liftover_agilent_SureSelect_V4_pChrM_PrimaryOnly_probes_sorted.bed --recode --recode-INFO-all

mv *_golden* gold_truth_vcf/

mv human_chr* stout/
```



### Submission Script

```
#!/bin/bash

for i in `ls reference_input/chr*.fa`
do
	chrname=`basename ${i%.fa}`
	sbatch --job-name human_$chrname --output human_$chrname-%j sim_reads_human.sh $i 
done
```

### `sim_reads_human.sh`

```
#!/bin/bash

#SBATCH --job-name=Human_NeatGenReads_WES
#SBATCH --ntasks=1
#SBATCH --time=72:00:00
#SBATCH --mem=50G
#SBATCH --mail-user=mike.lloyd@jax.org
#SBATCH --mail-type=END,FAIL
#SBATCH -p compute
#SBATCH -q batch
#SBATCH --output=slurm-%j.out

cd $SLURM_SUBMIT_DIR

module load singularity

filename=`basename ${1%.fa}`

python /projects/omics_share/human/GRCh38/supporting_files/benchmarking_data/NEAT/gen_reads.py \
		-r $1 \
		-R 150 \
		-o Homo_sapiens.GRCh38_simVar_60x_$filename \
		-c 120 \
		-to 0.02 \
		-E 0.001 \
		-M 0 \
		--vcf \
		-v gold_truth_vcf/Homo_sapiens.GRCh38_simVar_60x_ALLchr_golden_WES_intersect.recode.vcf \
		--pe 350 30 \
		-tr target_beds/hg38_liftover_agilent_SureSelect_V4_pChrM_PrimaryOnly_probes_sorted.bed
```



### Post Run Build

```

conda activate cleanenv

cat *read1.fq.gz >  Homo_sapiens.GRCh38_simVar_60x_allChr_R1_001.fastq.gz

cat *read2.fq.gz >  Homo_sapiens.GRCh38_simVar_60x_allChr_R2_001.fastq.gz

mv *allChr_R* simulated_60x_AllChr

mv *_chr*_r* simulated_60x_individual_chr



gunzip *golden*
ls *.vcf | xargs -n1 bgzip

for i in `ls *vcf.gz`
do
tabix -f -p vcf $i
done

ls *.vcf.gz > vcfout.list

bcftools merge -m none --file-list vcfout.list -Oz -o Mus_musculus.GRCm38_simVar_60x_FINAL_ALLchr_golden.vcf.gz

gunzip Mus_musculus.GRCm38_simVar_60x_FINAL_ALLchr_golden.vcf.gz

mv *golden* gold_truth_vcf
mv human* stout 


```




