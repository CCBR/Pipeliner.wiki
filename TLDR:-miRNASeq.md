## Overview: 
An end-to-end pipeline for miRSeq, beginning from raw single-end FASTQ files and ending with differential expression. The alignment is performed using miRDeep2 and differential expression with EdgeR, first by creating a generalized linear model (GLM) and performing a likelihood ratio test. (LRT).

![scRNASeq_Pipeline](Images/miRSeq_doc/mirseq_pipeline.png)

## Setup

In the rawData directory, create a directory to contain all the FASTQ files. Navigate to the directory and create softlinks or hardlinks for the fastq.gz files (absolute file path is recommended) . Follow the naming conventions as described in the [RNA-Seq documentation](https://github.com/CCBR/Pipeliner/wiki/TLDR-RNA-seq#rules-for-naming-raw-data-files). In short:

* Use the format:

  `<sampleName>.R1.fastq.gz`

* <u>Do not use spaces</u> in the sample name.
* <u>Do not use hyphens or minus signs (i.e. `-`)</u> in the sample name 
* <u>Do not</u> start sample names with a <u>number</u>

* <u>Do not use the terms `sample`, `R1`, or `R2`</u> in the sample name itself.
* You may use underscores (i.e. `_`) in the filename

In the GUI, follow standard usage to select the miRSeq pipeline and the organism genome of interest. Current supported genomes are hg38 (human) and mm10 (mouse).

![mirSeq_GUI_launch](Images/miRSeq_Doc/mirseq_gui.png)





