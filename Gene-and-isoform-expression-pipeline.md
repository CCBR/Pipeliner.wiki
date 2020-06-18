This page is the main source of documentation for users that are getting started with the RNA-seq expression pipeline. If you have not read through our [theory and guide to RNA-seq](https://github.com/CCBR/Pipeliner/wiki/Theory-and-practical-guide-for-RNA-seq) page, please check it out! That section provides a conceptual overview to RNA-seq analysis and as well as a set of generalized guidelines for different quality-control metrics. Also, please check out our [expression pipeline resources](https://github.com/CCBR/Pipeliner/wiki/Differential-expression-pipeline-tools-and-versions) page for a comprehensive listing of supported reference genomes and different tools the (with version information) pipeline employs.

Throughout the data analysis process, there are many steps that we must repeat. These are often steps like removing adapter sequences, aligning reads, running QC, quantifying gene counts, and much more. Pipeline*r* is a pipeline _runner_. This means that those repetitive steps we needed to run before are now **automated**. With Pipeline*r*, you can run the same best-practices NGS pipelines developed, tested, and benchmarked by experts at [CCBR](https://ccbr.ccr.cancer.gov/) and [NCBR](https://ncbr.ncifcrf.gov/).


This section offers an introduction to the RNA-seq gene and isoform expression pipelines. **If you are a new user**, we recommend following our [guided tutorial](https://github.com/CCBR/Pipeliner/wiki/Gene-and-isoform-expression-pipeline#tutorial) with the provided test data set on Biowulf. If you are a new user and you would like to skip our guided tutorial, please see our [quick start section](https://github.com/CCBR/Pipeliner/wiki/Gene-and-isoform-expression-pipeline#quick-start). 

# Overview
The RNA-seq expression workflow is composed of two steps (or pipelines). In the first pipeline, gene and isoform expression are quantified and pre- and post- alignment QC is performed. In the second pipeline, differential expression analysis is performed. In both pipelines, a series of interactive reports are generated to allow a user to explore their results.

### Quantification and Quality-control pipeline 

In the first pipeline, the sequencing quality of each sample is independently assessed using FastQC, Preseq, Picard tools, RSeQC, SAMtools, and QualiMap. FastQ Screen and Kraken + Krona are used to screen for various sources of contamination. Adapter sequences are removed using Cutadapt prior to mapping to the user-selected reference genome. STAR is run in a two-pass mode where splice-junctions are collected and aggregated across all samples and provided to the second-pass of STAR. Gene and isoform expression levels are quantified using RSEM and subread. The expected counts from RSEM are merged across samples to create a two counts matrices for genes and isoforms.

[[Images/RNA-Seq_Doc/RNA-seq_QC_Expression_Pipeline_v2.png|alt= RNASeq Quantification Pipeline]] <sup>**Fig 1. An Overview of the Quantification and Quality-control Pipeline.** Gene and isoform counts are quantified and a series of QC-checks are performed to assess the quality of the data. This pipeline stops at the generation of a raw counts matrix, which is input to the next sub-workflow. To run the pipeline, a user must select their raw data directory (i.e. the location to their FastQ files), a reference genome, and output directory (i.e. the location where the pipeline performs the analysis). Quality-control information is summarized across all samples in the MultiQC report.</sup>

### Differential Expression pipeline

In the second step, the count matrices from RSEM are filtered to remove low count genes (i.e. `[CPM < 0.5] >=  X samples`) prior to differential expression analysis. The filtered raw gene count matrix is normalized, and differential expression analysis is performed between user-defined groups of samples (i.e. contrasts) using three different methods: DESeq2, limma, and edgeR. Enriched pathways are identified via `l2p` over-representation test using gene sets from the Molecular Signatures Database. 

> _**Please note:**_ As input, this sub-workflow will accept the raw counts matrix generated in the first step (i.e. RNA-seq quantification and quality-control pipeline), or it will accept a user-provided raw counts matrix. 

[[Images/RNA-Seq_Doc/RNA-seq_DE_Pipeline.png|alt= RNASeq DE Pipeline]] <sup>**Fig 2. An overview of the Differential Expression Pipeline.** Three different methods (Deseq2, limma, and edgeR) are employed to find differentially expressed genes for each user-defined contrast. EBSeq is used to find differentially expressed isoforms. A PCA report containing before and after normalization plots (using DESeq2, limma, and edgeR) is generated for each contrast.</sup>


# Quick Start
This section contains information for [launching]() Pipeline*r*, [setting up]() Pipeline*r*, and detailed steps for running the following pipelines: 
 - [Quantification and Quality-control pipeline]()
 - [Differential Expression Pipeline]()

## Launch Pipeline*r* 
To get started with the tutorial please, login into Biowulf with X11 forwarding enabled:  
```sh
# Step 0. Login
ssh -Y $USER@biowulf.nih.gov
```
X11 is needed to instantiate Pipeliner's Tkinter-based graphical user interface.

Although it is not required, we recommend running Pipeliner from an interactive node. This will speed up certain steps that require some overhead later like dry-running the pipeline. You can get an interactive node on Biowulf by running the following command.
```sh
# Recommended Step
sinteractive --mem=16g --cpus-per-task=4
```

To see a complete listing of available Pipeliner modules on Biowulf, please run the following command:
```sh
# Optional Step
module avail
```
We recommend running the latest version of Pipeliner. In this tutorial, we will be using `ccbrpipeliner/4.0.2`. Please note that we use [semantic versioning](https://semver.org/) for each of our releases so version major versions will not be compatible with each other (i.e. `3.0` is not compatible with `4.0`). Please keep a note of the Pipeliner version that you are using for all of your analysis needs.

As previously mentioned, we will be using `4.0.2`. Please load that module into your environment:
```sh
# Step 1.) Load Pipeliner
module load ccbrpipeliner/4.0.2
```
Loading Pipeliner will add all of its dependencies and executables into your `$PATH`.

> _**Please note:**_ If you do not give an exact version, the default version will be loaded into your environment. The default version is not guaranteed to stay the same so it is generally better to explicitly provide an exact version to load.

You are now ready to start Pipeliner's graphical user interface. To start the GUI, please run the following command:
```sh
# Step 2.) Launch Pipeliner
ccbrpipe.sh
```
After running `ccbrpipe.sh`, you should now see Pipeliner's user interface:
<p align="center">
 <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/gui_open.png" width="50%" height="50%"/>
</p>

> _**Please note:**_ If you receive a message stating **`_tkinter.TclError: no display name and no $DISPLAY environment variable`**, this may be due to logging into Biowulf without enabling X11 forwarding. Please see your [FAQ](https://github.com/CCBR/Pipeliner/wiki/7.-FAQ#faq) for more information. 

## Setup Pipeline*r*

In this section we assume, you have successfully [Lauched Pipeliner]().

**Step 0.) Enter required fields in Project Information**     
Please fill out the following required fields: `Project Id` and `Email Address`. 

**Step 1.) Select Pipeline Family and Genome in Global Settings**  
From the `Pipeline Family` drop-down, please select **`rnaseq`**. From the `Genome` drop-down, please select a reference genome. You can find more information about each available reference genome on our [resources page](https://github.com/CCBR/Pipeliner/wiki/Differential-expression-pipeline-tools-and-versions#reference-genomes). Once selected, a new `RNAseq` tab will appear.

<p align="center">
 <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/refgenome.png" width="50%" height="50%"/>
</p>

**Step 1.) Provide PATHS**  
_To run the pipeline, you will need to provide two PATHS:_
 1. `Data Directory`: an existing PATH on the filesystem to your raw data (i.e. FASTQ files)
    - Files must adhere to our naming convention. Please see the rules below for naming your files.  
 2. `Working Directory`: PATH to the analysis output 
    - If this is your first time running the pipeline for a given set of samples, this should be a new PATH on the filesystem (i.e. Pipeliner will create this folder when selecting `Initialize Directory` and copy over its required resources into this PATH). If you are carrying on your analysis, this will be the same directory you initialized in a previous run of Pipeliner.

<p align="center">
 <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/select_init.png" width="50%" height="50%"/>
</p>

> _**Please note:**_ Pipeliner expects input files to follow a specific naming convention: **basename**.R1.fastq.gz, **basename**.R2.fastq.gz. FastQ files should end with the following extensions: `.R1.fastq.gz` and `.R2.fastq.gz`.

Within **`basename`**, there are additional conventions you must follow. Please carefully read through all the rules for creating filenames. 

#### Rules for naming raw data files
  1. ❌ Filenames _should NOT_ contain spaces!  
  2. ❌ Filenames _should NOT_ contain hyphens or minus signs (i.e. `-`)!  
  3. ❌ Filenames _should NOT_ start with a number!  
  4. ❌ Filenames _should NOT_ contain the strings `sample`, `R1` or `R2`!  
  5. ✅ Filenames can contain underscores.


## Run Quantification and Quality-control pipeline 

In this section we assume, you have successfully [Lauched Pipeliner]() and [Setup Pipeliner]().

**Step 0.) Select pipeline**  
To run this pipeline, select **`Quality Control Analysis`** from the `Pipeline` field in the Options section.

**Optional**  
If this the first time running the pipeline for a given set of samples, you will need to initialize your working directory. Please click the `Initialize Directory` button. 

> _**Please note:**_ This will create the directory you defined in the `Working Directory` field. You only need to do this one time for any user-defined `Working Directory`. Please do not click this button again after the directory has been initialized or when you run the second half of the RNA-seq pipeline (Differential Expression pipeline). 

**Step 1.) Understanding required sample metadata**  
Next, you will need to provide `groups.tab` file. The `groups.tab` is a tab-delimited sample sheet file with three required columns. This file contains metadata for each sample. Here are an example and a description of each column: 
```
Wildtype_S1	WT	WT_1
Wildtype_S2	WT	WT_2
Knockout_S1	KO	KO_1
Knockout_S2	KO	KO_2
```
 - **`Column_1`**: Contains the set of base names for each sample where `basename` ~ **basename**.fastq.gz. Please note that if you have paired-end data, you should only have one line in the `groups.tab` file for each sample.
 - **`Column_2`**: Contains group information for each sample. This sample metadata is used for coloring plots and for defining groups of samples in differential expression analysis 
 - **`Column_3`**: Contains label information for each sample. This metadata is used for creating an alias for each sample. The information in this column is used to create abbreviated sample names (or labels) when figures are generated.

**Creating a `groups.tab` file** is easy! You can use your text editor of choice to create the file. 

> _**Please note:**_ If you use excel to create your groups file, you could run into some unexpected problems. Even after saving a file as TSV in excel, Microsoft products tend to add a new-line character that is not posix-compliant. You may need to run a tool like `dos2unix` on your file to fix this problem. As so, it is best to use a real text editor when creating this file. There are many free, open-source options: emacs, nano, neovim, vim, doom, evil, spacemacs, VS Code, Sublime Text, Atom, Text Wrangler, TextMate, Notepad++, etc.

It is also worth noting that you can have more than two groups in your `groups.tab`; however, the relationship between sample and group must be `1:1`. This means that you cannot have a sample belonging to more than one group. 

Again, the first column represents the sample's basename (filename without the `.R?.fastq.gz` extension); the second represents the sample's group; and, the third column represents an alias/label (an abbreviation) used for plotting figures.  

**Step 2.) Providing sample metadata**   
There are two ways to provide Pipeline*r* with group information:  
 1. Select **`Set Groups`** from the `Sample Information` section. Paste the group information from your text editor into the pop-up box and click **`save`**.  
 2. Create or copy a file called `groups.tab` in your working directory, then select **`Set Groups`** from the `Sample Information` section and click **`load`** + **`save`**.  

<p align="center">
 <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/groups.png" width="50%" height="50%"/>
</p>

**Step 3.) Dry-run the pipeline**  
Please select the **`Dry-run`** button. This will generate the pipeline's *Snakefile*, *run.json*, and it will dry run the pipeline.

<p float="left" align="center">
  <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/ready2dryrun.png" align="top" width="30%" height="30%"/>
  <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/dryrun.png" width="30%" height="30%"/>
</p>

**Step 4.) Run the pipeline**
You are now ready to run the pipeline. Please select the **`Run`** button. In a few moments, a pop-up box will appear stating that the job is starting. Please select **`OK`**. 

# Tutorial

**Estimated completion time:** `15 mins`

This section offers a tutorial that you can follow along on Biowulf. We have provided a test data set so you can learn how to set-up and run this pipeline. 

> _**Please note:**_ To follow along with this tutorial, you must have a [Biowulf account](https://hpc.nih.gov/docs/accounts.html).

### Getting started with the Quantification and Quality-control pipeline

This section provides step-by-step instructions for setting up the first pipeline (Quantification and Quality-control pipeline) and a brief description of the pipeline's output files and directories. We assume that you have already successfully launched the GUI. If not, please see the [Launch Pipeliner](https://github.com/CCBR/Pipeliner/wiki/Gene-and-isoform-expression-pipeline#quick-start). 

**About the Demo Dataset**  
We have provided a test dataset that you can use to follow along with this tutorial. The raw data for this demo resides in `/data/CCBR_Pipeliner/testdata/rnaseq/expression_demo/`. This demo dataset consists of 24 paired-end FastQ files for 12 samples. originating from a human cell-line. Libraries were constructed with a poly-A selection library preparation kit. There are three groups each with 4 replicates: `Cntrl`, `TgA`, and `TgB`. The `Cntrl` samples represent a baseline biological state while `TgA` and `TgB` samples represent the same cell-line after the treatment of two drugs: `A` and `B`.  
Here is a listing of all the samples in the demo dataseet:
```
# Cntrl group
Cntrl_S62.R1.fastq.gz	Cntrl_S62.R2.fastq.gz
Cntrl_S63.R1.fastq.gz	Cntrl_S63.R2.fastq.gz
Cntrl_S64.R1.fastq.gz	Cntrl_S64.R2.fastq.gz
Cntrl_S65.R1.fastq.gz	Cntrl_S65.R2.fastq.gz

# TgA group
TreatmentA_S66.R1.fastq.gz	TreatmentA_S66.R2.fastq.gz
TreatmentA_S67.R1.fastq.gz	TreatmentA_S67.R2.fastq.gz
TreatmentA_S68.R1.fastq.gz	TreatmentA_S68.R2.fastq.gz
TreatmentA_S69.R1.fastq.gz	TreatmentA_S69.R2.fastq.gz

# TgB group
TreatmentB_S70.R1.fastq.gz	TreatmentB_S70.R2.fastq.gz
TreatmentB_S71.R1.fastq.gz	TreatmentB_S71.R2.fastq.gz
TreatmentB_S72.R1.fastq.gz	TreatmentB_S72.R2.fastq.gz
TreatmentB_S73.R1.fastq.gz	TreatmentB_S73.R2.fastq.gz
```

> _**Please Note:**_ that "R1" and "R2" do not represent the replicate number. They denote forward and reverse reads, respectively. 

Pipeliner expects input files to follow a specific naming convention: `<sampleName>.R1.fastq.gz`, `<sampleName>.R2.fastq.gz`. FastQ files should end with the following extensions: `.R1.fastq.gz` and `.R2.fastq.gz`. Within `<sampleName>`, there are additional conventions you must follow. Please carefully read through [all the rules](https://github.com/CCBR/Pipeliner/wiki/Gene-and-isoform-expression-pipeline#rules-for-naming-raw-data-files) for creating filenames.

Before you can run the expression pipeline, there are a few key pieces of information that must be provided.

**Step 0. Fill out the `Project Information` section**  
This section contains three fields: `Project Id`, `Email address`, `Flow Cell ID`. For this demo, you can set _Project Id_ to `project`. This will be the name of the pipeline's master job. Please enter your email address in the `Email address` field.

**Step 1. Select the correct Pipeline Family**  
Please select **`rnaseq`** from the pipeline family drop-down menu.

<p align="center">
    <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/pfamily.png" width="50%" height="50%"/>
</p>

> _**Please note:**_ The `scrnaseq` option is for single-cell data. This tutorial and pipeline are for bulk RNA-seq. To run the single-cell RNA-seq pipeline, please see its documentation.

**Step 2. Select the Reference Genome**  
As mentioned above, these samples originate from a human cell-line. Please select `hg38` from the `Genome` drop-down menu.
<p align="center">
    <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/refgenome.png" width="50%" height="50%"/>
</p>

> _**Please Note:**_ If you select a reference genome that is not supported by the pipeline, a pop-up box will notify you.

**Step 3. Select your Data Directory**   
If you are following along with this tutorial, you can use the included demo dataset. Please select the **`Open Directory`** button and navigate to the following path in the pop-up box:  
```
/data/CCBR_Pipeliner/testdata/rnaseq/expression_demo/
```
Once you have pointed-to or navigated to the directory above, select **`OK`**. You should receive a message that 24 files were found:
<p align="center">
    <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/found_data.png" width="50%" height="50%"/>
</p>

**Step 3. Select your Working Directory**  
You are now ready to select your working directory. This is where all of the pipeline's output files will be created. In this tutorial, I set the working directory to `/scratch/demo/rnaseq`, but you could set it to another location like `/scratch/demo/yourUserName/`. The only pre-requisite is that this directory should not exist. The process very similar to the step above except, you will point to a directory that does not exist on the filesystem.

**Step 4. Initialize your Working Directory**   

In this step, we will initialize or create the Working Directory defined in the step above. Please select the **`Initialize Directory`** button. During this step, the required resources to run the pipeline are copied into the working directory. After a few moments, you should receive a notification stating the directory was successfully initialized:
<p align="center">
    <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/select_init.png" width="50%" height="50%"/>
</p>

**Step 5. Select the Pipeline**  

You are now ready to select the Quantification and Quality-control Pipeline. In the options section, please select **`Quality Control Analysis`** from the `Pipeline` field.

**Step 6. Load Group Information**  
In the options, you will need to provide group information for each sample. Select **`Set Groups`** from the `Sample Information` section. Paste the group information below into the pop-up box and click **`save`**.  

Example `groups.tab` file
```
Cntrl_S62	Cntrl	Cntrl_1
Cntrl_S63	Cntrl	Cntrl_2
Cntrl_S64	Cntrl	Cntrl_3
Cntrl_S65	Cntrl	Cntrl_4
TreatmentA_S66	TgA	TgA_1
TreatmentA_S67	TgA	TgA_2
TreatmentA_S68	TgA	TgA_3
TreatmentA_S69	TgA	TgA_4
TreatmentB_S70	TgB	TgB_1
TreatmentB_S71	TgB	TgB_2
TreatmentB_S72	TgB	TgB_3
TreatmentB_S73	TgB	TgB_4
```

**Step 7. Dry-run the pipeline**  
Please select the **`Dry-run`** button. This will generate the pipeline's *Snakefile*, *run.json*, and it will dry run the pipeline.

<p float="left" align="center">
  <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/ready2dryrun.png" align="top" width="30%" height="30%"/>
  <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/dryrun.png" width="30%" height="30%"/>
</p>

**Step 8. Run the pipeline**   
You are now ready to run the Quantification and Quality-control pipeline! Please select the **`Run`** button. In a few moments, a pop-up box will appear stating that the job is starting. Please select **`OK`**.

<p align="center">
   <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/starting_job.png" width="50%" height="50%"/>
</p>

That's it! You will receive an automated email when the pipeline starts and ends.
 
<p align="center">
   <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/Fig. InitialQC_Started_SlurmEmail.png" width="50%" height="50%"/>
</p>

You can now close out of the GUI. It should be noted that this pipeline takes around 3-4 hours to run. If you are curious to see what jobs are running, you can run `sjobs` (or `squeue -u $USER`). All of Pipeliner's jobs beign with the prefix `pl:`. 

<p align="center">
   <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/sjobs.png" width="50%" height="50%"/>
</p>


Before running the second pipeline, it is important to ensure the pipeline has run to completion. There are a lot of factors that can cause a job to fail, some of which are out of our hands. To see if all the jobs have finished successfully, navigate to the Reports directory within your working directory, and examine the last few lines of the snakemake.log file. This file tracks the progress of all the jobs that get submitted to the cluster. If the pipeline has run to completion, it will look like this: 

<p align="center">
   <img src="https://github.com/CCBR/Pipeliner/wiki/Images/RNA-Seq_Doc/Fig. SnakemakeLog.png" width="50%" height="50%"/>
</p>

If the pipeline reports that it's **`(100%) done`**, you are ready to run the second half of the pipeline: Differential Expression Pipeline.
