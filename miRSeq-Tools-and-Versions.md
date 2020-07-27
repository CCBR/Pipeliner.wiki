## Reference Genomes
|Name|Species|Common name|Annotation Version|
|----|-------|-----------|------------------|
|hg38|_Homo sapiens_|Human|Genome Reference Consortium Human Build 38|
|mm10|_Mus musculus_|House mouse|Genome Reference Consortium Mouse Build 38

## Software
### Quality control and pre-processing
|Package/Tool|Version|Usage|Reference|
|------------|-------|-----|---------|
|FastQC|0.11.5|Preliminary quality control on FASTQ reads before and after adapter trimming|[1](#ref1)|
|Cutadapt|1.18|Adapter sequence trimming|[2](#ref2)|
|Kraken|1.1|Assesses microbial contamination|[3](#ref3)|
|KronaTools|2.7|Visualizes results from Kraken|[4](#ref4)
|FastQ Screen|0.9.3|Assesses sequence contamination|[5](#ref5)|
|MultiQC|1.4|QC report aggregation and generation|[6](#ref6)|
|FASTX-Toolkit|0.0.14|FASTA and FASTQ conversion kit|[7](#ref7)|

### Alignment and differential expression
|Package/Tool|Version|Usage|Reference|
|------------|-------|-----|---------|
|miRDeep2|2.0.0.8|Backbone for miRSeq alignment and quantification. Dependencies include `Bowtie1`, `ViennaRNA`, `RandFold`, and `Perl`|[8](#ref8), [9](#ref9), [10](#ref10), [11](#ref11)|
|edgeR|3.28.1|Normalization and differential miR expression analysis|[12](#ref12), [13](#ref13)|

#### References
<a name=ref1><sup>1</sup></a> Andrews,S. "FastQC: A quality control tool for high throughput sequence data." http://www.bioinformatics.babraham.ac.uk/projects/fastqc/. Version 0.11.5