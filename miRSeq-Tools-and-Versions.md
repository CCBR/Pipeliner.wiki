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
|miRDeep2|2.0.0.8|Backbone for miRSeq alignment and quantification. Dependencies include `Bowtie1`, `ViennaRNA`, `RandFold`, and `Perl`|[8](#ref8), [9](#ref9), [10](#ref10), [11](#ref11), [12](#ref12)|
|edgeR|3.28.1|Normalization and differential miR expression analysis|[13](#ref13), [14](#ref14)|

#### References
<a name=ref1><sup>1</sup></a> Andrews, S. "FastQC: A quality control tool for high throughput sequence data." http://www.bioinformatics.babraham.ac.uk/projects/fastqc/. Version 0.11.5

<a name=ref2><sup>2</sup></a> 

<a name=ref3><sup>3</sup></a> 

<a name=ref4><sup>4</sup></a> 

<a name=ref5><sup>5</sup></a> 

<a name=ref6><sup>6</sup></a> 

<a name=ref7><sup>7</sup></a> 

<a name=ref8><sup>8</sup></a> Friedlander, Mackowiak, _et al._ 2012. "miRDeep2 accurately identifies known and hundreds of novel microRNA genes in seven animal clades." _Nucleic Acids Res._ 40(1): 37-52. [doi: 10.1093/nar/gkr688](https://doi.org/10.1093/nar/gkr688)

<a name=ref9><sup>9</sup></a> Langmead, Trapnell, _et al._ 2009. "Ultrafast and memory-efficient alignment of short DNA sequences to the human genome." _Genome Biol._ 10: R25.  [doi: 10.1186/gb-2009-10-3-r25](https://doi.org/10.1186/gb-2009-10-3-r25)

<a name=ref10><sup>10</sup></a> 

<a name=ref11><sup>11</sup></a> 
> 
<a name=ref12><sup>12</sup></a>

<a name=ref13><sup>13</sup></a> Robinson, McCarthy, and Smyth. 2010. "edgeR: a Bioconductor package for differential expression analysis of digital gene expression data. _Bioinformatics_ 26: 139-140. [doi: 10.1093/bioinformatics/btp616](https://doi.org/10.1093/bioinformatics/btp616)

<a name=ref14><sup>14</sup></a> McCarthy, Chen, and Smyth. 2012. "Differential expression analysis of multifactor RNA-Seq experiments with respect to biological variation." _Nucleic Acids Res._ 40(10): 4288-4297. [doi: 10.1093/nar/gks042](https://doi.org/10.1093/nar/gks042)
