## Introduction to Pipeliner 
Pipeliner provides access to some of the NGS data analysis pipelines used by CCBR on the [NIH Biowulf Cluster](https://hpc.nih.gov/). Pipeliner allows the user to select a set of data files, such as fastq sequence reads, and process them via a sequence of programs that constitute an analysis 'pipeline' to reach an endpoint, such as a QC report or a list of differentially expressed genes/isoforms. The program provides a graphical user interface (GUI) in which pipeline options are configured using pulldowns and text entry fields. Once configured, the pipeline is executed on the [NIH Biowulf Cluster](https://hpc.nih.gov/).


## Pre-requisites
1. An account on the NIH Biowulf Linux Cluster
Pipeliner runs on the NIH Biowulf cluster and uses a graphical interface. To use the program one must log into Biowulf using ssh with X11 packet forwarding. For instance:
 
    `[user@biowulf~]$ ssh -Y username@biowulf.nih.gov` 

2. A data directory containing sequencing reads / fastq files
For RNA-Seq pipeline, the expected naming convention for all files is as follows: 
> samplename.R1.fastq.gz 

and/or 

> samplename.R2.fastq.gz 
***
## How to launch the Pipeliner GUI

Once logged-in into NIH Biowulf cluster, type the following command to load the module:

`module load ccbrpipeliner` 

and launch the Pipeliner program: 

`ccbrpipe.sh` 

The GUI might take a few seconds to open.
[[Images/RNA-Seq_Doc/Fig. 1. Pipeliner_GUI.png|alt=Fig. 1. Pipeliner_GUI]] _Fig. 1. Pipeliner_GUI_
	
