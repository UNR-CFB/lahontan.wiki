# Prepare to run

## Requirements
You will need:
* Paired-end Illumina fastq files. This means 2 files per sample. One for Read1, the other for Read2. The examples will use files named read1.fq.gz and read2.fq.gz
* A reference genome for the organism in study. All chromosomes in a single FASTA format file
* A GTF-format file for containing the gene and exon coordinates for your reference genome
* A reference transcriptome (or some set of known transcripts) for your organism

## Prerequisites
The following instructions assume that you have [built the rna-seq pipeline as described](https://github.com/UNR-CFB/rna-seq/wiki/build-deploy). Most importantly, many of the commands on this page expect the environment variable `$RNASEQDIR` to be set to this git project's root/base directory.

### Put your reads somewhere
Let's put them somewhere just outside of the git repo (we should change this to inside the repo w/ gitignore files later)
```
cd $RNASEQDIR
cd ..
mkdir mouse_data
cd mouse_data
```

now copy or move your reads (read1.fq.gz and read2.fq.gz) into the `mouse_data` directory

### Put your reference genome+gtf+transcripts somewhere else
Let's use Ensembl's mouse reference, release 83. Let's also put them somewhere just outside of the git repo (we should change this to inside the repo w/ gitignore files later)
```
cd $RNASEQDIR
cd ..
mkdir mouse_refs
cd mouse_refs
ncftpget ftp://ftp.ensembl.org//pub/release-83/fasta/mus_musculus/dna/Mus_musculus.GRCm38.dna.primary_assembly.fa.gz
ncftpget ftp://ftp.ensembl.org/pub/release-83/fasta/mus_musculus/cdna/Mus_musculus.GRCm38.cdna.all.fa.gz
ncftpget ftp://ftp.ensembl.org/pub/release-83/gtf/mus_musculus/Mus_musculus.GRCm38.83.chr.gtf.gz
gunzip *.gz
```

### Determine the number of CPUs your machine can use
```
nproc
```

### Prepare the data warehouse
These steps will prepare the organism reference genome for use with the RNA-Seq pipeline. The following steps should be run only once per reference genome.

#### Make a blastdb from cdna sequences
```
cd $RNASEQDIR/../mouse_refs/
makeblastdb -in Mus_musculus.GRCm38.cdna.all.fa \
-dbtype nucl -out Mus_musculus.GRCm38.cdna.all
```

#### Generate splice-sites.txt from GTF file using hisat2 script `extract_splice_sites.py`
```
extract_splice_sites.py Mus_musculus.GRCm38.83.chr.gtf > splice_sites.txt
extract_exons.py Mus_musculus.GRCm38.83.chr.gtf > known_exons.txt
```

#### Build hisat2 index for reference genome  
TODO: Add splice sites and exons to this command for higher accuracy.
```
hisat2-build Mus_musculus.GRCm38.dna.toplevel.fa Mus_musculus.GRCm38
```

#### Samtools index the reference genome
```
samtools faidx Mus_musculus.GRCm38.dna.toplevel.fa
```

## Quality Control

### Run fastqc to diagnose problems in your raw inputs
```
cd $RNASEQDIR/../mouse_data/  
mkdir fastqc1
fastqc -t 8 -o fastqc1 *.fq.gz
```

### Inspect fastqc output: 
* Open the fastqc html output in a web browser. Observe the Illumina version # and determine if phred33 or phred64 encoded [fastq format](https://en.wikipedia.org/wiki/FASTQ_format#Encoding). 
* pay special attn to named over-represented sequences

### Trim adapters and low-quality / poly-N using trimmomatic
```
java -jar $RNASEQDIR/Trimmomatic/trimmomatic-0.35.jar \
PE -threads 8 -phred33 \
read1.fq.gz \
read2.fq.gz \
read1.P.trim.fq.gz \
read1.U.trim.fq.gz \
read2.P.trim.fq.gz \
read2.U.trim.fq.gz \
ILLUMINACLIP:$RNASEQDIR/Trimmomatic/adapters/TruSeq3-PE-2.fa:2:30:10 \
LEADING:5 TRAILING:5 SLIDINGWINDOW:4:5 MINLEN:25
```

### Run fastqc on trimmed paired sequences
```
mkdir fastqc2 
fastqc -t 8 -o fastqc2 *.P.trim.fq.gz
```

## Run the pipeline

### Randomly Subsample & convert to fasta
Subsample 10000 read pairs from two large paired FASTQ files (remember to use the same random seed to keep pairing) and Convert FASTQ to FASTA:

```
seqtk sample -s100 read1.P.trim.fq.gz 10000 | seqtk seq -A - > sampled.read1.fa
seqtk sample -s100 read2.P.trim.fq.gz 10000 | seqtk seq -A - > sampled.read2.fa
```

### Blast subsamples vs. some transcript file

For Read1
```
blastn \
-query sampled.read1.fa \
-db Mus_musculus.GRCm38.cdna.all \
-out sampled.read1_vscdna.out \
-task blastn-short -outfmt '6 std sstrand' \
-max_target_seqs 1 -num_threads 8
```

Now Read2
```
blastn \
-query sampled.read2.fa \
-db Mus_musculus.GRCm38.cdna.all \
-out sampled.read2_vscdna.out \
-task blastn-short -outfmt '6 std sstrand' \
-max_target_seqs 1 -num_threads 8
```

### Inspect results
We're looking to see how many R1, R2 reads are from which strand. If stranded TruSeq was used, expect >85% R1 to (-)strand and R2 to (+)strand

Use the stranded classifier to determine if the reads are stranded.  Reads are stranded if the classifier result is "True".
```
stranded_classifier.py -1 sampled.read1_vscdna.out -2 sampled.read2_vscdna.out
```

## Read Alignment
TODO: Conditionally execute stranded vs non-stranded based on inspection results

Align with hisat2 and capture STDOUT to a log file  

Add equivalent options: --exon known_exons.txt
```
hisat2 -k 5 -p 8 --dta --phred33 \
--known-splicesite-infile splice_sites.txt \
-x Mus_musculus.GRCm38 \
-1 read1.P.trim.fq.gz -2 read2.P.trim.fq.gz \
-S aligned.sam > hisat2.aligned.log 2>&1
```

Compress SAMs to BAMs
```
samtools view -bT Mus_musculus.GRCm38.dna.toplevel.fa \
-@8 aligned.sam -o aligned.bam
rm aligned.sam
```

## Generate gene-level unique counts
```
featureCounts -T 8 -p -C --primary --ignoreDup -t exon -g gene_id \
-a Mus_musculus.GRCm38.83.chr.gtf -o aligned.counts aligned.bam
```