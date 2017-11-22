## Introduction to Pipeliner 
Pipeliner provides access to some of the NGS data analysis pipelines used by CCBR on the [NIH Biowulf Cluster](https://hpc.nih.gov/) such as RNA-Seq, Exome-Seq, Genome-Seq, miR-Seq, ChIP-Seq and ScRNA-Seq. Pipeliner allows the user to select a set of genomes such as hg19, hg38, mm9, mm10 and data files as fastq sequence reads, and process them via a sequence of programs that constitute an analysis 'pipeline' to reach an endpoint e.g. QC report or list of differentially expressed genes/isoforms in RNA-Seq. This program provides a graphical user interface (GUI) in which pipeline options are configured using pulldowns and text entry fields. Once configured, the pipeline is executed on the [NIH Biowulf Cluster](https://hpc.nih.gov/).


## Pre-requisites
### An account with NIH Biowulf Cluster: 
NIH HPC accounts are restricted to NIH employees and contractors as determined by inclusion in the NIH Enterprise Directory (NED). Users must each have their own account; no shared accounts are allowed. In addition, as per NIH Password Policy, users are prohibited from sharing passwords with each other and each user must have a separate, unique password. NIH Volunteers and Guest Researchers can maintain Helix/Biowulf accounts for the duration of their NIH status. More details on how to get the account made is available [**here**](https://hpc.nih.gov/docs/accounts.html).

### A data directory:
Another pre-requisite is to have a raw data directory containing sequencing reads/fastq files. For example, to run RNA-Seq pipeline, the expected naming convention for all files is as follows: 
> samplename.R1.fastq.gz 

and/or 

> samplename.R2.fastq.gz 

Important note: The file name must be ending with **_".R1.fastq.gz"_** or **_".R2.fastq.gz"_**
***
## How to launch the Pipeliner GUI

Pipeliner runs on the NIH Biowulf cluster and uses a graphical interface. To use the program one must log into Biowulf using ssh with X11 packet forwarding. For instance:
 
`[user@biowulf~]$ ssh -Y username@biowulf.nih.gov` 

And now enter your password, once logged-in into NIH Biowulf cluster, type the following command to load the module:

`$ module load ccbrpipeliner` 

and launch the Pipeliner program: 

`$ ccbrpipe.sh` 

The GUI might take a few seconds to open.
[[Images/Pipeliner_introduction/Fig. Pipeliner_GUI.png|alt=Fig. Pipeliner_GUI]] _Fig. Pipeliner_GUI_
	
