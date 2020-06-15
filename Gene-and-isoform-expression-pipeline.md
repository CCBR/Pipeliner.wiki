Throughout the data analysis process, there are many steps that we must repeat. These are often steps like removing adapter sequences, aligning reads, running QC, quantifying gene counts, and much more. Pipeline*r* is a pipeline _runner_. This means that those repetitive steps we needed to run before are now **automated**. With Pipeline*r*, you can run the same best-practices NGS pipelines developed, tested, and benchmarked by experts at [CCBR](https://ccbr.ccr.cancer.gov/) and [NCBR](https://ncbr.ncifcrf.gov/).

This page is the main source of documentation for users that are getting started with the RNA-seq expression pipeline. If you have not read through our [theory and guide to RNA-seq](https://github.com/CCBR/Pipeliner/wiki/Theory-and-practical-guide-for-RNA-seq) page, please check it out! That section provides a conceptual overview to RNA-seq analysis and as well as a set of generalized guidelines for different quality-control metrics. Also, please check out our [expression pipeline resources](https://github.com/CCBR/Pipeliner/wiki/Differential-expression-pipeline-tools-and-versions) page for a comprehensive listing of supported reference genomes and different tools the (with version information) pipeline employs.

This section offers an introduction to the RNA-seq gene and isoform expression pipelines. **If you are a new user**, we recommend following our [guided tutorial]() with the provided test data set on Biowulf. If you are a new user and you would like to skip our guided tutorial, please see our [quick start section](). 

<insert graphic>

# Tutorial

**Estimated completion time:** `15 mins`

This section offers a tutorial that you can follow along on Biowulf. We have provided a test data set so you can learn how to setup and run this pipeline. 

> _**Please note:**_ To follow along with this tutorial, you must have a [Biowulf account](https://hpc.nih.gov/docs/accounts.html). 

### Getting started
Here is an overview for setting up the pipeline.
