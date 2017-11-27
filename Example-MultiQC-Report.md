# MultiQC Report
A modular tool to aggregate results from bioinformatics analyses across many samples into a single report.
Not sure where to start? Watch a tutorial video [here](https://www.youtube.com/watch?v=qPbIlO_KWN0). The example MultiQC file can be [downloaded here](Images/RNA-Seq_Doc/MultiQC_Report/multiqc_report.html.zip) (use right click and "save links as").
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

[[Images/RNA-Seq_Doc/MultiQC_Report/FastQ Screen.png|alt=Fig. FastQ Screen]] _Fig. FastQ Screen_

# FastQC
[FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a quality control tool for high throughput sequence data, written by Simon Andrews at the Babraham Institute in Cambridge.

[[Images/RNA-Seq_Doc/MultiQC_Report/FastQC.png|alt=Fig. FastQC]] _Fig. FastQC_

# Per Sequence Quality Scores
The number of reads with average quality scores. Shows if a subset of reads has poor quality. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/3%20Per%20Sequence%20Quality%20Scores.html).

[[Images/RNA-Seq_Doc/MultiQC_Report/Per Sequence Quality Score.png|alt=Fig. Per Sequence Quality Score]] _Fig. Per Sequence Quality Score_


# Per Base Sequence Content
The proportion of each base position for which each of the four normal DNA bases has been called. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/4%20Per%20Base%20Sequence%20Content.html).

[[Images/RNA-Seq_Doc/MultiQC_Report/Per base sequence content.png|alt=Fig. Per base sequence content]] _Fig. Per base sequence content_

# Per Sequence GC Content
The average GC content of reads. Normal random library typically have a roughly normal distribution of GC content. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/5%20Per%20Sequence%20GC%20Content.html).

[[Images/RNA-Seq_Doc/MultiQC_Report/Per sequence GC content.png|alt=Fig. Per sequence GC content]] _Fig. Per sequence GC content_

# Per Base N Content
The percentage of base calls at each position for which an N was called. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/6%20Per%20Base%20N%20Content.html).

[[Images/RNA-Seq_Doc/MultiQC_Report/Per base N content.png|alt=Fig. Per base N content]] _Fig. PPer base N content_

# Sequence Length Distribution
The distribution of fragment sizes (read lengths) found. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/7%20Sequence%20Length%20Distribution.html).

[[Images/RNA-Seq_Doc/MultiQC_Report/Sequence length distribution.png|alt=Fig. Sequence length distribution]] _Fig. Sequence length distribution_

# Sequence Duplication Levels
The relative level of duplication found for every sequence. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/8%20Duplicate%20Sequences.html).

[[Images/RNA-Seq_Doc/MultiQC_Report/Sequence duplication level.png|alt=Fig. Sequence duplication level]] _Fig. Sequence Duplication level_

# Overrepresented sequences
The total amount of overrepresented sequences found in each library. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/9%20Overrepresented%20Sequences.html) for further information.

[[Images/RNA-Seq_Doc/MultiQC_Report/Overrepresented sequences.png|alt=Fig. Overrepresented sequences]] _Fig. Overrepresented sequences_

# Adapter Content
The cumulative percentage count of the proportion of your library which has seen each of the adapter sequences at each position. See the [FastQC help](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/10%20Adapter%20Content.html). Only samples with ≥ 0.1% adapter contamination are shown.

[[Images/RNA-Seq_Doc/MultiQC_Report/Adapter content.png|alt=Fig. Adapter content]] _Fig. Adapter content_

# STAR
[STAR](https://github.com/alexdobin/STAR) is an ultrafast universal RNA-seq aligner.
* Alignment Scores 

[[Images/RNA-Seq_Doc/MultiQC_Report/STAR_alignment score.png|alt=Fig. STAR_alignment score]] _Fig. STAR_alignment score_

* Gene Counts
Statistics from results generated using `--quantMode GeneCounts`. The three tabs show counts for unstranded RNA-seq, counts for the 1st read strand aligned with RNA and counts for the 2nd read strand aligned with RNA.

[[Images/RNA-Seq_Doc/MultiQC_Report/Gene Counts.png|alt=Fig. Gene Counts]] _Fig. Gene Counts_

# featureCounts
[Subread featureCounts](http://bioinf.wehi.edu.au/featureCounts/) is a highly efficient general-purpose read summarization program that counts mapped reads for genomic features such as genes, exons, promoter, gene bodies, genomic bins and chromosomal locations.

[[Images/RNA-Seq_Doc/MultiQC_Report/featureCounts.png|alt=Fig. featureCounts]] _Fig. featureCounts_

# RSeQC
[RSeQC](http://rseqc.sourceforge.net/) package provides a number of useful modules that can comprehensively evaluate high throughput RNA-seq data.
* Read Distribution
[Read Distribution](http://rseqc.sourceforge.net/#read-distribution-py) calculates how mapped reads are distributed over genome features.

[[Images/RNA-Seq_Doc/MultiQC_Report/RSeQC.png|alt=Fig. RSeQC]] _Fig. RSeQC_

* Infer experiment
[Infer experiment](http://rseqc.sourceforge.net/#infer-experiment-py) counts the percentage of reads and read pairs that match the strandedness of overlapping transcripts. It can be used to infer whether RNA-seq library preps are stranded (sense or antisense).

[[Images/RNA-Seq_Doc/MultiQC_Report/Infer experiment.png|alt=Fig. Infer experiment]] _Fig. Infer experiment_


# Picard
[Picard](http://broadinstitute.github.io/picard/) is a set of Java command line tools for manipulating high-throughput sequencing data.
* Mark Duplicates

[[Images/RNA-Seq_Doc/MultiQC_Report/Picard.png|alt=Fig. Picard]] _Fig. Picard_

* RnaSeqMetrics Assignment

[[Images/RNA-Seq_Doc/MultiQC_Report/RnaSeqMetrics Assignment.png|alt=Fig. RnaSeqMetrics Assignment]] _Fig. RnaSeqMetrics Assignment_

Number of bases in primary alignments that align to regions in the reference genome.
* Gene Coverage

[[Images/RNA-Seq_Doc/MultiQC_Report/Gene Coverage.png|alt=Fig. Gene Coverage]] _Fig. Gene Coverage_


# Preseq
[Preseq](http://smithlabresearch.org/software/preseq/) estimates the complexity of a library, showing how many additional unique reads are sequenced for increasing total read count. A shallow curve indicates complexity saturation. The dashed line shows a perfectly complex library where total reads = unique reads.

* Complexity curve
Note that the x axis is trimmed at the point where all the datasets show 80% of their maximum y-value, to avoid ridiculous scales.

[[Images/RNA-Seq_Doc/MultiQC_Report/Preseq.png|alt=Fig. Preseq]] _Fig. Preseq_

# Samtools
[Samtools](http://www.htslib.org/) is a suite of programs for interacting with high-throughput sequencing data.

Samtools Flagstat
This module parses the output from `samtools flagstat`. All numbers in millions.

[[Images/RNA-Seq_Doc/MultiQC_Report/Samtools_Flagstat.png|alt=Fig. Samtools_Flagstat]] _Fig. Samtools_Flagstat_




[ddd](https://github.com/CCBR/Pipeliner/blob/102bbbc2e24ae286f6ddb9c5ce58996ccb854dde/multiqc_report.html)
[[Images/RNA-Seq_Doc/MultiQC_Report.png|alt=Fig. 2. Project_Information]] _Fig. 2. Project_Information_
***
