# Requirements
* Paired-end Illumina fastq files. This means 2 files per sample. One for Read1, the other for Read2. The examples will use files named read1.fq.gz and read2.fq.gz
* A reference genome for the organism in study. All chromosomes in a single FASTA format file
* A GTF-format file for containing the gene and exon coordinates for your reference genome
* A reference transcriptome (or some set of known transcripts) for your organism

# Prepare to run
The following instructions assume that you have [built the rna-seq pipeline as described](https://github.com/UNR-CFB/rna-seq/wiki/build-deploy). Most importantly, many of the commands on this page expect the environment variable `$RNASEQDIR` to be set to this git project's bin directory.

## Put your reads somewhere
Let's put them somewhere just outside of the git repo (we should change this to inside the repo w/ gitignore files later)
```
cd $RNASEQDIR
cd ..
mkdir -p test/mouse_data
cd test/mouse_data
```

now copy or move your reads (read1.fq.gz and read2.fq.gz) into the `mouse_data` directory

## Put your reference genome+gtf+transcripts somewhere else
Let's use Ensembl's mouse reference, release 83. Let's also put them somewhere just outside of the git repo (we should change this to inside the repo w/ gitignore files later)
```
cd $RNASEQDIR
cd ..
mkdir test/mouse_refs
cd test/mouse_refs
ncftpget ftp://ftp.ensembl.org//pub/release-83/fasta/mus_musculus/dna/Mus_musculus.GRCm38.dna.primary_assembly.fa.gz
ncftpget ftp://ftp.ensembl.org/pub/release-83/fasta/mus_musculus/cdna/Mus_musculus.GRCm38.cdna.all.fa.gz
ncftpget ftp://ftp.ensembl.org/pub/release-83/gtf/mus_musculus/Mus_musculus.GRCm38.83.chr.gtf.gz
gunzip *.gz
```

## Determine the number of CPUs your machine can use
```
nproc
```

## Prepare the reference data warehouse
These steps will prepare the organism reference genome for use with the RNA-Seq pipeline. The following steps should be run only once per reference genome.

### Create a `prepref` manifest file
### Execute `prepref` utility

# Run the pipeline
## Create a `fcounts` manifest file
## Create a metadata file
## Create a trimmomatic blacklist file
## Execute pipeline