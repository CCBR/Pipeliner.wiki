# Running the RNASeq-pipeline 
This section offers introduction to RNASeq-pipeline and a brief overview of the processing workflow, followed by step-by-step instruction for using two sections for initial quality control assessment and analysis of differential gene expression. Finally, the generated output files and directories  are briefly discussed.
Please, refer different page for specific instructions on [how to launch the CCBRpipeliner GUI](https://github.com/CCBR/Pipeliner/wiki/Introduction-to-Pipeliner#how-to-launch-the-pipeliner-gui). Here, we assume you succeed to launch the GUI and ready to run the RNASeq-pipeline.

## Example dataset:

The example used consists of paired-end (PE) mRNA-Seq dataset, a poly-A selected library from human cells. There are four samples in total. Each group of samples (i.e Test and Control) contains two technical replicates. Since, it is PE data there are two read files for each sample e.g. 
* test_1.R1.fastq.gz 
* test_1.R2.fastq.gz
 
Note that "R1" and "R2" do not represent the replicate number, but they denote forward and reverse reads, respectively. The current objective is to determine the differentially expressed genes from the dataset that pass the initialQC phase.

## Phase 1: Initial QC 
### Project information 
After launching the GUI, in the project information section the text-box (please see dashed yellow color box in the following figure) needs to be filled up e.g. the Project ID (please see examples on right-hand side of the text box), NIH email address in _Email address_ (a mandatory field) and _Flow Cell ID_ text box (please see examples in right-hand side).

[[Images/RNA-Seq_Doc/Fig. Project_Information.png|alt=Fig. Project_Information]] _Fig. Project_Information_

### Global Settings
Now, in the _Global Settings_ section, select a family of pipeline that you are intended to run (please see dashed blue color box in the following figure). Click on scroll down menu Select a pipeline and make the selection. Also, select a _Genome_ by clicking on the scroll down menu e.g. hg38 etc. Currently, the CCBR Pipeliner RNASeq pipeline only supports the following genome builds:
* hg19
* hg38
* mm9
* mm10

[[Images/RNA-Seq_Doc/Fig. Global_Settings.png|alt=Fig. Global_Settings]] _Fig. Global_Settings_

### Project Description and RNASeq
A project description or notes can be added in a text box that appears after clicking the _Project Description_ tab (please see dashed red color box in the following figure).

[[Images/RNA-Seq_Doc/Fig. Project_description and RNA-Seq.png|alt=Fig. Project_description and RNA-Seq]] _Fig. Project_description and RNA-Seq_

In the pipeline tab RNASeq, to enter the _Data Directory_ a full path can be typed to the directory containing all the fastq files or one can browse to the directory using _Open Directory_ e.g. /data/rawdata/.

[[Images/RNA-Seq_Doc/Fig. Select_Data_Directory.png|alt=Fig. Select_Data_Directory]] _Fig. Select_Data_Directory_

Once you select the correct raw data directory with fastq files and click _OK_ the GUI will show up a message box confirming whether the data is paired-end or single-end and the name of the files recognized. 

[[Images/RNA-Seq_Doc/Fig. Uploaded_read-files.png|alt=Fig. Uploaded_read-files]] _Fig. Uploaded_read-files_

It is important to remember while filling up _Working Directory_: the working directory should not be pre-existing as the pipeline will create it automatically. 

[[Images/RNA-Seq_Doc/Fig. Select_Work_Directory.png|alt=Fig. Select_Work_Directory]] _Fig. Select_Work_Directory_

Clicking _Initialize Directory_ will confirm if working directory is created successfully. Successful creation of the directory will pop-up following message:

[[Images/RNA-Seq_Doc/Fig. Initialized_work_directory.png|alt=Fig. Initialized_work_directory]] _Fig. Initialized_work_directory_

Since, initialQC is the first phase of the pipeline, _Quality Control Analysis_ is selected as default in the _Options_ box. 

[[Images/RNA-Seq_Doc/Fig. Select_Pipeline_Options.png|alt=Fig. Select_Pipeline_Options]] _Fig. Select_Pipeline_Options_


Click on the button _Dry run_ to check if the initial QC phase tasks and the pipeline is configured properly. A successful dry run will display all tasks to be run and it will look something like this: 




If there is no error message in the _Dry run_, then click on the button _Run_ to run this pipeline QC phase on Biowulf cluster. 

[[Images/RNA-Seq_Doc/Fig. InitailQC_DryRun.png|alt=Fig. InitailQC_DryRun]] _Fig. InitailQC_DryRun_


Once the job is submitted into the NIH Biowulf cluster it'll show the following message:
 

[[Images/RNA-Seq_Doc/Fig. Run_InitialQC.png|alt=Fig. Run_InitialQC]] _Fig. Run_InitialQC_

The pipeline will generate an email when it begins running, and will also generate an email when it stops and you can close the GUI.  
[[Images/RNA-Seq_Doc/Fig. InitialQC_Started_SlurmEmail.png|alt=Fig. InitialQC_Started_SlurmEmail]] _Fig. InitialQC_Started_SlurmEmail_

To ensure it has run to completion, simply navigate to the Reports directory within your working directory, open the snakemake.log file in any text editor, and examine the last few lines. This file tracks progress of all jobs in your pipeline, and if the pipeline runs to completion it will look like this: 

[[Images/RNA-Seq_Doc/Fig. SnakemakeLog.png|alt=Fig. SnakemakeLog]] _Fig. SnakemakeLog_

On the command prompt, you can check the status of your jobs by using this command: 
`sjobs` (or `squeue –u` <username>) 

After the Initial QC part of the pipeline is complete all the resulting output files and directories can be found in workingDir/ and can be summarized as follows:

### Output form Initial QC

Results from Initial QC will be generated after the pipeline phase 1 completes successfully, the working directory _workingDir_ will contain the following folders/files:
* Reports: contains reports related to the job submitted and initialQC, including a very useful file summary of QC. The file [multiqc_report.html](https://github.com/CCBR/Pipeliner/wiki/Example-MultiQC-Report#multiqc-report) is a comprehensive and interactive HTML page aggregating QC metrics across several tools. To download the example MultiQC file [click here](Images/RNA-Seq_Doc/MultiQC_Report/multiqc_report.html.zip).
* Bam: Contains aligned read files (.bam) and its index files (.bai)
* FQscreen: results after screening FastQ file against a sequence databases so you can quickly see if your libraries contain the types of sequence you think they do, and if not then what sources of contamination might be in there. 
* kraken: Contains output files generated from kraken-report and *.krona.html files for visualization of reports.
* logfiles: Contains all the log files for the submitted jobs.
* preseq: Contains files for Preseq complexity curve for each library.
* QC: contains fastQC results on the adapter-clipped fastq files.
* rawQC: Contains the output report html files generated from fastQC module
* RSeQC: contains files (*.Rdist.info) generated after calculating the distribution of mapped reads over genome features and their strandedness (*.strand.info).
* Scriptsfiles: contains all the script files (perl, python and R) to execute the commands in 
* Slurmfiles: output log files for individual slurm job submitted into the cluster.
* STAR_files : STAR aligner out files.
* Trim: contains temporary adapter-clipped fastq files (both paired and unpaired)
***


## Phase 2: Differential expression workflow 
It is important to know that the second phase of the CCBRPipeliner can only be run after successful completion of initialQC phase. This workflow is to be executed in the same working directory (e.g. workingDir/) as that specified in the InitialQC phase, so that the pipeline can identify the output files from the InitialQC run, that are being used as input files to the differential expression workflow.
In the GUI, enter all the information again in the Project information and Global Settings box and Project Description tab as it was done before for initialQC phase of the pipeline. 
Now, select the _Differential Expression Analysis_ sub-pipeline by clicking the _pipeline_ list in the _Options_ box. 

[[Images/RNA-Seq_Doc/Fig. Select_Pipeline_Option_DEG.png|alt=Fig. Select_Pipeline_Option_DEG]] _Fig. Select_Pipeline_Option_DEG_


One can choose option _yes, Report Differentially Expressed genes_ if a set of contrasts needs to be used or just choose the default _no, Do not Report Differentially Expressed genes_ if only interested in genes or transcripts counts.

[[Images/RNA-Seq_Doc/Fig. Report_DEG_or_Not.png|alt=Fig. Report_DEG_or_Not]] _Fig. Report_DEG_or_Not_


In the next step, it is required to set your criteria for gene filtering: minimum reads counts shared by at least a number of samples. The minimum read count is used to compute a minimum count per millon (CPM) threshold based on the maximum library size. This filtering removes genes that are not expressed in any sample (all counts are zeros), as well as filters out genes with very low CPM below the computed CPM threshold. In _Low Abundance Gene Thresholds_ box the default value for _Include genes with_ is ≥ 0.5 CPM and in at least 2 _samples_.


In order to define the list of samples into the group (condition) and label (for plots) information, please click on the button _Set Groups_. You can load or type in all the information needed separated by tab. After filling in the information, make sure to click on ‘Save’ to save this information (a file groups.tab will be created in the working directory). 

[[Images/RNA-Seq_Doc/Fig. Load_Sample_Groups.png|alt=Fig. Load_Sample_Groups]] _Fig. Load_Sample_Groups_


Alternatively, groups can also be loaded from a predefined file _groups.tab_. No field name is required. Here is one example with a screen shot of GUI: 
<sample> <Group_name> <label>
test_1	test	test1
test_2	test	test2
control_1	control	control1
control_2	control	control2


[[Images/RNA-Seq_Doc/Fig. Save_Sample_Groups.png|alt=Fig. Save_Sample_Groups]] _Fig. Save_Sample_Groups_

Now, to report differentially expressed genes, it is required to provide contrasts, click on the button “Set Contrasts”.

You need to enter the name of the groups to compare (contrasts). Like sample groups, you can always type a contrast per line where the first group (group1) will be compared to the second group (group2 as control). Make sure to save this information (a file contrasts.tab will be created). 

[[Images/RNA-Seq_Doc/Fig. Load_Contrasts.png|alt=Fig. Load_Contrasts]] _Fig. Load_Contrasts_


Also, You can load (read) the data from a predefined file _contrasts.tab_. No field name is required. Here is one example with a screen shot of GUI:
<Group_name>	<Group_name>
test	control

[[Images/RNA-Seq_Doc/Fig. Save_Contrasts.png|alt=Fig. Save_Contrasts]] _Fig. Save_Contrasts_

Click on button _Dry run_ to check this phase tasks and settings, if there is no error message in the _Dry run_, then click on the button _Run_ to run this pipeline differential expression analysis phase on Biowulf cluster.

[[Images/RNA-Seq_Doc/Fig. DEG_DryRun.png|alt=Fig. DEG_DryRun]] _Fig. DEG_DryRun_


The pipeline will generate an email when it begins running, and will also generate an email when it stops/fails.

[[Images/RNA-Seq_Doc/Fig. DEG_Started_SlurmEmail.png|alt=Fig. DEG_Started_SlurmEmail]] _Fig. DEG_Started_SlurmEmail_


### Output from DEG analysis

Once the pipeline completes successfully, the working directory should contain the following directories:
* DEG_RSEM_isoforms:
*.rsem.isoforms.results: isoform-level counts from RSEM
* DEG_RSEM_genes: Contains results of differential expression at the gene-level based on RSEM raw counts from three DE algorithms: Limma, DESeq2 and Edge.
* *.rsem.genes.results: gene-level counts from RSEM
* Reports: Contains reports related to the job submitted and initialQC, including a very useful file summary of QC. The file multiqc_report.html is a comprehensive and interactive HTML page aggregating QC metrics across several tools.
* DEG_Subread_Junctions: contains results of differential expression at the gene level, counting only exon-exon junction-spanning reads (useful if the library is total RNA, where we see a large proportion of intronic reads, originating from unspliced RNA). All 3 DE methods are applied to find differentially expressed genes.
* DEG_Subread_genes:
* DEG_Subread_genejunctions:
* STAR_files: [STAR version 2.5.2b](https://github.com/alexdobin/STAR) aligner out files e.g. RawCountFileStar.txt, sampletable.txt etc.
* logfiles: Contains all the log files for the submitted jobs.
* Slurmfiles : output log files for individual slurm job submitted into the cluster.
* Folder DEG_junctions: contains results of differential expression at the junction- level. Here we are simply quantifying reads across each known splice-junction in the chosen genome. So, the output contains read counts for each exon-exon junction in the genome (not collapsing by gene). Then all 3 methods are applied to find differentially expressed junctions.

Files:
  * HPC_usage_table.txt
  * cluster.json
  * run.json
  * Snakefile
  * pipeline_ctrl.sh
  * submit_slurm.sh


***