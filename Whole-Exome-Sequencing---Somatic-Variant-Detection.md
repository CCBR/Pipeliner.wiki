This section offers an introduction to the WES Somatic Variant Calling pipeline, an overview of the workflow, and detailed descriptions of the QC and variant calling outputs. For detailed descriptions of the individual tools outlined in the WES workflows, refer to the specific tool's documentation and web sites.

# Initial QC

For all exome and genome pipelines, workflows consist of 2 stages: initial QC, and variant calling. The initialQC portion of the workflow MUST ALWAYS BE EXECUTED TO COMPLETION BEFORE VARIANT CALLING. Following initialization of the GUI, the user is required to supply a project ID (this can be left as the default 'project', or can be changed to something more meaningful), and email address (must be an NIH email address 'user.name@nih.gov' to use several proprietary NIH-licensed tools), and a flow cell ID (can be any additional descriptor you prefer).

Next, in the 'Pipeline Family' dropdown menu, select 'exomeseq'. In the 'Genome' dropdown menu, select the human or mouse reference genome version you prefer for your analysis. Currently, mm9 is not fully supported. In addition, some tools are not available for hg38 (e.g., MutSigCV), and will not run if hg38 is selected. We recommend hg19 for all human analyses, unless the user has good reason to prefer hg38.

### Input Specification

Inputs for all WES and WGS pipelines are expected to be raw gzipped fastq files, from paired-end library construction only. SINGLE-END DATA IS NOT SUPPORTED. In addition, all read files for a single pipeline run are to be present in a single directory. There are currently two options for file naming:
 1. Each sample should have two gzipped fastq files named as follows: SAMPLENAME.R1.fastq.gz, SAMPLENAME.R2.fastq.gz
 2. Files can have any other extension beyond the SAMPLENAME portion of the file name, as long as paired files for a sample have identical SAMPLENAMEs. However, if the file extension does NOT match that described above (SAMPLENAME.R1.fastq.gz), then an additional file named 'labels.txt' must reside in the same directory. Within this file, the user must provide in two tab-separated columns the full name of the original file as named in the data directory (column 1) and the properly formatted file name as described above (e.g., SAMPLENAME.R1.fastq.gz) (column 2). If the 'labels.txt' file is provided, then all files in the data directory must be provided in the labels.txt file, not just the files for which renaming is required. In addition, sample renaming occurs at the fastq file level, NOT at the sample level. As a result, the 'labels.txt' file must contain an entry for every file separately, as follows:
SAMPLENAME1_1000_R1_fastq.gz  SAMPLENAME1.R1.fastq.gz
SAMPLENAME1_1000_R2_fastq.gz  SAMPLENAME1.R2.fastq.gz
SAMPLENAME2_1000_R1_fastq.gz  SAMPLENAME2.R1.fastq.gz
SAMPLENAME2_1000_R2_fastq.gz  SAMPLENAME2.R2.fastq.gz

Once all read files have been placed in a single data directory, and they have been properly named or a 'labels.txt' files has been provided, you can use the 'Open Directory' button next to the 'Data Directory' input field to navigate to the directory that contains your input data. Similarly, you can then use the 'Open Directory' button next to the 'Working Directory' input field to navigate to a parent directory where you want output data to be written. Once you have pointed to this parent directory, you must then add an additional unique name for a working directory to be created. As an example:

 1. Use open directory to navigate to '/data/CCBR/projects'
 2. In the 'Working Directory' input field, add to this path the name of the directory that will be created and within which all pipeline outputs will be written: '/data/CCBR/projects/pipe_out_to_be_created'