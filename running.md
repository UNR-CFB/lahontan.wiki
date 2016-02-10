## Prepare to run
### Prerequisites
The following instructions assume that you have [built the rna-seq pipeline as described](https://github.com/UNR-CFB/rna-seq/wiki/build-deploy). Most importantly, many of the commands on this page expect the environment variable `$RNASEQDIR` to be set to this git project's root/base directory.
### Input data and reference files
You will need:
* Paired-end Illumina fastq files. Preferrably zipped (extension .fq.gz or .fastq.gz). This means 2 files per sample. One for Read1, the other for Read2.
* A reference genome for the organism in study. All chromosomes in a single FASTA format file
* A GTF-format file for containing the gene and exon coordinates for your reference genome
* A reference transcriptome (or some set of known transcripts) for your organism 

## Quality Control
### Run fastqc to diagnose problems in your raw inputs
`fastqc -t N *.fq.gz`
### Inspect fastqc output: 
* record the Illumina version # and determine if phred33 or phred64 encoded [fastq format](https://en.wikipedia.org/wiki/FASTQ_format#Encoding)
* pay special attn to named over-represented sequences

### Trim adapters and low-quality / poly-N using trimmomatic
`java -jar trimmomatic[].jar `

### Run fastqc on trimmed sequences
`fastqc -t N *.fq.gz`

### Subsample with seqtk
`seqtk`

### Blast subsamples vs. some transcript file
```
    blastn \
    -query 35_2.1000.fasta \
    -task blastn-short \
    -db Araport11_genes.20151202.cds.fasta \
    -out 352vsAraport.txt \
    -outfmt '6 std sstrand' -max_target_seqs 1 -num_threads 8
```

#### Inspect results
`nano`

## Align reads to reference genome w/ splicing information
`hisat2-build`
`extractsplicesites.py`
`hisat2`
`samtools`

## Generate gene-level unique counts
`featurecounts`