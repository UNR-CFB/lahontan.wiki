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
`blastn -outfmt 6 'std sstrand'`
#### Inspect results
`nano`

## Align reads to reference genome w/ splicing information
`hisat2-build`
`extractsplicesites.py`
`hisat2`
`samtools`

## Generate gene-level unique counts
`featurecounts`