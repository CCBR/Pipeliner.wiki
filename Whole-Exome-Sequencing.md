This section offers an introduction to the Whole Exome Sequencing (WES) pipelines available in the CCBR Pipeliner module, an overview of each workflows, and detailed descriptions of the QC and variant calling outputs. For detailed descriptions of the individual tools outlined in the WES workflows, refer to the specific tool's documentation and web sites (tools are listed below).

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

### WES Workflow Selection and Options

Next, in the 'Options' box at the bottom of the GUI, you can specify the branch of the WES workflow that you would like to run. In this case, choose 'InitialQC'. In addition, you must provide the full path to the BED file providing the WES targets corresponding to the kit that was used to generate your target-enriched library. By default, we provide the path to the Agilent Sure Select v5+UTRs BED file. If your WES enrichment was performed with a different set of targets, you must provide the appropriate BED file for the results of the pipeline to be trustworthy. The format for this file is a simple 4-column BED file with the columns ordered 'Chromosome,Start,Stop,Annotation' (Annotation is typically gene-level IDs or some corresponding information). No column header should be present.

Once this last option has been specified, you're ready to test and then run your pipeline! First, click the 'Initialize Directory' button, which will create the directory specified in the 'Working Directory' input field. If this completes successfully, a small box will appear telling you it was successful. Next, click the 'Dry Run' button. This is a complete run of the workflow, without actually processing any of the data. This step is used as a sanity check to ensure that all of the inputs and outputs of each rule in the workflow are properly specified, and that the file names were correctly interpreted. If it is successful, a window will open listing the inputs and outputs for each rule to be run, and if you scroll down to the bottom of the window, you should see a count of the number of times each rule should be run. If you have this count at the bottom of the window, and now errors are listed, then the dry run was successful. Now, click the 'Run' button. After a few seconds (sometimes longer, don't panic!), if submission is successful, a box will pop up telling you your pipeline has been submitted, and you will receive an email 

### Tracking Your Pipeline

Progress and success/failure of your pipeline can be tracked several ways:
1. Within the GUI, set up the fields exactly as you did above when you started the pipeline, but instead of initializing, select 'Progress' from the 'View' menu at the top of the GUI. This will generate a workflow, with the the completed steps in colored circles, and the incomplete steps in gray.
2 Alternatively, you can simply read the last line of the 'snakemake.log' file in the 'Reports' directory within the the working directory. This file is written to every time a job is submitted or completed, giving you information concerning the % jobs completed, as well as any error messages describing failed jobs.

## InitialQC Workflow and Outputs

The main outputs of the initialQC portion of the WES pipeline are the 'multiqc_report.html' and the final BAM files that serve as input for all variant calling tools (all named as SAMPLENAME.recal.bam). The multiqc_report.html file resides in the working directory, can be opened in any html viewer (e.g., Firefox, Safari, Chrome, etc.), and contains details of all QC metrics generated in our pipeline. Specifically, users should focus on the coverage statistics, read quality statistics, and duplication rates in the 'General Statistics' table at the top of the report, as well as utilizing the summarizing plots to examine contamination rates, trimming performance, and mapping/coverage performance.

# WES Variant Detection Workflows

Once you have thoroughly examined the QC outputs for your samples, and you are content with the overall quality of your data, you are ready to move on to variant detection. The CCBR Pipeliner module provides 3 options for variant detection that can be run following successful completion of the initialQC portion of the WES pipeline.

1. Germline Variant Calling - This workflow essentially executes GATK Best Practices with a few modifications to call germline SNPs and INDELs. In addition, we provide structural variants called using Manta v1.2.0, and basic analyses of sample relatedness and ancestry (e.g., % European, African, etc.)

2. Tumor-Normal Somatic Variant Calling - This workflow calls somatic SNPs and INDELs using three variant detection algorithms, generates copy number calls with CNVkit, structural variants with Manta v1.2.0 and Delly, estimates of contamination and tumor purity/clonality, and basic analyses of sample relatedness and ancestry (e.g., % European, African, etc.)

3. Tumor-only Somatic Variant Calling - This workflow calls somatic SNPs and INDELs using only MuTect2, generates copy number calls with CNVkit, structural variants with Manta v1.2.0 and Delly, and basic analyses of sample relatedness and ancestry (e.g., % European, African, etc.)

## Germline Variant Detection Pipeline

### SNPs and INDELs
This pipeline is essentially the GATK Best Practices with a few alterations detailed below. Briefly, joint SNP and INDEL variant detection is conducted across all samples included in a pipeline run using the GATK Haplotypcaller under default settings. This produces the 'combined.vcf' call file, which is then masked for off-target calls (those not found within the exome capture target regions) to produce the file 'exome.recode.vcf'. This file is subsequently filtered at two levels of stringency based on several GATK annotations:

1. A strict set of criteria (QD < 2.0, FS > 60.0, MQ < 40.0, MQRankSum < -12.5, ReadPosRankSum < -8.0 for SNPs; QD < 2.0, FS > 200.0, ReadPosRankSum < -20.0 for INDELs) generates the 'exome.strictFilter.vcf'. This call set is highly stringent, maximizing the true positive rate at the expense of an elevated false negative rate. This call set is really only intended for more general population genetic scale analyses (e.g., burden tests, admixture, linkage/pedigree based analysis, etc.) where the elevated false positive rate of WES can be significantly confounding.

2. A relaxed set of criteria (QD < 2.0, FS > 60.0 for SNPs; QD < 2.0, FS > 200.0 for INDELs) generates the 'exome.relaxedFilter.vcf' file. This call set is an attempt to optimize the balance between false positive and false negative, and is generally suitable for all discovery applications. Unless you have strong justification otherwise, the 'exome.relaxedFilter.vcf' file should be used for all downstream analyses.

### Structural Variants
Structural variants are called using Manta, and the resulting joint VCF is manta_out/results/variants/diploidSV.vcf.gz.

### Additional Outputs
1. sample_network.bmp - this file is found in the main working directory, and is a phylogenetic network depicting the relationships amongst all samples including in the pipeline run, based on raw genetic distance. This figure essentially acts a QC to ensure that any related samples actually appear related, multiple samples from the same person, pedigree, or ethnic group actually cluster as expected, etc.

2. admixture_out/admixture_table.tsv - this text file can be directly opened in excel, and depicts the proportion ancestry for the 5 super populations of the 100 genomes dataset (EUR=European, EAS=East Asian, SAS=South Asian, AFR=African, AMR=Americas) of each sample run through the pipeline.

3. full_annot.txt.zip - this is the full annotation table generated by the AVIA annotation tool (https://avia-abcc.ncifcrf.gov/apps/site/sub_analysis/?id=3). This tab-delimited table can be opened in excel or any text editing tool, and corresponds to all variants called in the 'exome.relaxedFilter.vcf' call set. It contains extensive annotations concerning predicted impacts of individual mutations (e.g., SIFT, Polyphen, etc.), known SNP/INDEL identifiers (e.g., dbSNP, COSMIC, ClinVar, etc.), population allele frequencies (ExAC, 1k Genomes), and much more.