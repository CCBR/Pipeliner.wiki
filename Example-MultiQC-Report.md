# MultiQC Report
A modular tool to aggregate results from bioinformatics analyses across many samples into a single report.
Not sure where to start? Watch a tutorial video [here](https://www.youtube.com/watch?v=qPbIlO_KWN0).
## General Statistics 
A tabular form of general statistics can be found at the begining of the MultiQC report file. Which look like this:
[[Images/RNA-Seq_Doc/MultiQC_Report/General Statistics.png|alt=Fig. General Statistics]] 

_Fig. General Statistics_
# Cutadapt
[Cutadapt](https://cutadapt.readthedocs.io/en/stable/) is a tool to find and remove adapter sequences, primers, poly-Atails and other types of unwanted sequence from your high-throughput sequencing reads.

This plot shows the number of reads with certain lengths of adapter trimmed. Obs/Exp shows the raw counts divided by the number expected due to sequencing errors. A defined peak may be related to adapter length. See the [cutadapt documentation](http://cutadapt.readthedocs.io/en/latest/guide.html#how-to-read-the-report) for more information on how these numbers are generated.

[[Images/RNA-Seq_Doc/MultiQC_Report/Cutadapt.png|alt=Fig. Cutadapt]] _Fig. Cutadapt_

# FastQ Screen
[FastQ Screen](http://www.bioinformatics.babraham.ac.uk/projects/fastq_screen/) allows you to screen a library of sequences in FastQ format against a set of sequence databases so you can see if the composition of the library matches with what you expect.

[[Images/RNA-Seq_Doc/MultiQC_Report/General Statistics.png|alt=Fig. General Statistics]] _Fig. FastQ Screen_

# FastQC
[FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a quality control tool for high throughput sequence data, written by Simon Andrews at the Babraham Institute in Cambridge.

# Per Sequence Quality Scores
The number of reads with average quality scores. Shows if a subset of reads has poor quality. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/3%20Per%20Sequence%20Quality%20Scores.html).

# Per Base Sequence Content
The proportion of each base position for which each of the four normal DNA bases has been called. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/4%20Per%20Base%20Sequence%20Content.html).

# Per Sequence GC Content
The average GC content of reads. Normal random library typically have a roughly normal distribution of GC content. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/5%20Per%20Sequence%20GC%20Content.html).

# Per Base N Content
The percentage of base calls at each position for which an N was called. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/6%20Per%20Base%20N%20Content.html).

# Sequence Length Distribution
The distribution of fragment sizes (read lengths) found. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/7%20Sequence%20Length%20Distribution.html).

# Sequence Duplication Levels
The relative level of duplication found for every sequence. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/8%20Duplicate%20Sequences.html).

# Overrepresented sequences
The total amount of overrepresented sequences found in each library. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/9%20Overrepresented%20Sequences.html) for further information.

# Adapter Content
The cumulative percentage count of the proportion of your library which has seen each of the adapter sequences at each position. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/10%20Adapter%20Content.html). Only samples with ≥ 0.1% adapter contamination are shown.

# STAR
[STAR](https://github.com/alexdobin/STAR) is an ultrafast universal RNA-seq aligner.
* Alignment Scores 
* Gene Counts
Statistics from results generated using `--quantMode GeneCounts`. The three tabs show counts for unstranded RNA-seq, counts for the 1st read strand aligned with RNA and counts for the 2nd read strand aligned with RNA.
# featureCounts
[Subread featureCounts](http://bioinf.wehi.edu.au/featureCounts/) is a highly efficient general-purpose read summarization program that counts mapped reads for genomic features such as genes, exons, promoter, gene bodies, genomic bins and chromosomal locations.

# RSeQC
[RSeQC](http://rseqc.sourceforge.net/) package provides a number of useful modules that can comprehensively evaluate high throughput RNA-seq data.
* Read Distribution
[Read Distribution](http://rseqc.sourceforge.net/#read-distribution-py) calculates how mapped reads are distributed over genome features.
* Infer experiment
[Infer experiment](http://rseqc.sourceforge.net/#infer-experiment-py) counts the percentage of reads and read pairs that match the strandedness of overlapping transcripts. It can be used to infer whether RNA-seq library preps are stranded (sense or antisense).

# Picard
[Picard](http://broadinstitute.github.io/picard/) is a set of Java command line tools for manipulating high-throughput sequencing data.
* Mark Duplicates
* RnaSeqMetrics Assignment
Number of bases in primary alignments that align to regions in the reference genome.
* Gene Coverage

# Preseq
[Preseq](http://smithlabresearch.org/software/preseq/) estimates the complexity of a library, showing how many additional unique reads are sequenced for increasing total read count. A shallow curve indicates complexity saturation. The dashed line shows a perfectly complex library where total reads = unique reads.

* Complexity curve
Note that the x axis is trimmed at the point where all the datasets show 80% of their maximum y-value, to avoid ridiculous scales.

# Samtools
[Samtools](http://www.htslib.org/) is a suite of programs for interacting with high-throughput sequencing data.

Samtools Flagstat
This module parses the output from `samtools flagstat`. All numbers in millions.




[ddd](https://github.com/CCBR/Pipeliner/blob/102bbbc2e24ae286f6ddb9c5ce58996ccb854dde/multiqc_report.html)
[[Images/RNA-Seq_Doc/MultiQC_Report.png|alt=Fig. 2. Project_Information]] _Fig. 2. Project_Information_

***
