# Introduction to Pipeliner 
Pipeliner provides access to some of the NGS data analysis pipelines used by CCBR on the NIH Biowulf Linux Cluster. Pipeliner allows the user to select a set of data files, such as fastq sequence reads, and process them via a sequence of programs that constitute an analysis 'pipeline' to reach an endpoint, such as a QC report or a list of differentially expressed genes/isoforms. The program provides a graphical interface in which pipeline options are configured using pulldowns and text entry fields. Once configured, the pipeline is executed on the Biowulf cluster.
## Pre-requisites
1. An account on the NIH Biowulf Linux Cluster
Pipeliner runs on the NIH Biowulf cluster and uses a graphical interface. To use the program one must log into Biowulf using ssh with X11 packet forwarding. For instance: 
[user@biowulf~]$ ssh -Y username@biowulf.nih.gov 
2. A data directory containing fastq files
For RNA-Seq pipeline, the expected naming convention for all files is as follows: 
samplename.R1.fastq.gz and/or samplename.R2.fastq.gz 

# Running Pipeliner
Once logged in into NIH Biowulf cluster, launch the Pipeliner program: 
    module load ccbrpipeliner 
    ccbrpipe.sh 
After a delay of a few seconds, the GUI opens:
•	
## Running the RNASeq pipeline 
Please refer above for specific instructions to launch the CCBRpipeliner. Here, we assume you succeed to launch the Graphical User Interface (GUI) as shown below: 
