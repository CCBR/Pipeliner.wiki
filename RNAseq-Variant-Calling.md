This section offers an introduction to the Variant Calling from RNAseq pipeline available in the CCBR Pipeliner module, an overview of the workflow, and detailed descriptions of the QC and variant calling outputs. For detailed descriptions of the individual tools outlined in the WGS workflows, refer to the specific tool's documentation and web sites (tools are listed below).

# RNAseq Variant Calling Workflow

Unlike the exome and genome variant calling pipelines, the variant calling from RNAseq pipeline is run as a single step, with all QC and variant calling run with one continuous workflow. This is because the RNAseq variant calling pipeline generally runs much faster than the WES and WGS pipelines, making a split QC/Variant calling workflow unnecessary. As a result, the user only needs to initialize the pipeline and execute it a single time, and the full complement of outputs will be generated. That means DO NOT RUN THE INITIALQC, BUT START DIRECTLY WTH VARIANT CALLING FROM RAW DATA.

Following initialization of the GUI, the user is required to supply a project ID (this can be left as the default 'project', or can be changed to something more meaningful), and email address (must be an NIH email address 'user.name@nih.gov' to use several proprietary NIH-licensed tools), and a flow cell ID (can be any additional descriptor you prefer).

Next, in the 'Pipeline Family' dropdown menu, select 'rnaseq'. In the 'Genome' dropdown menu, select the human or mouse reference genome version you prefer for your analysis. Currently, mm9 is not supported for variant calling.

### Input Specification

Inputs for this pipeline are expected to be raw gzipped fastq files, from paired-end library construction only. SINGLE-END DATA IS NOT SUPPORTED. In addition, all read files for a single pipeline run are to be present in a single directory. There are currently two options for file naming:
 1. Each sample should have two gzipped fastq files named as follows: SAMPLENAME.R1.fastq.gz, SAMPLENAME.R2.fastq.gz
 2. Files can have any other extension beyond the SAMPLENAME portion of the file name, as long as paired files for a sample have identical SAMPLENAMEs. However, if the file extension does NOT match that described above (SAMPLENAME.R1.fastq.gz), then an additional file named 'labels.txt' must reside in the same directory. Within this file, the user must provide in two tab-separated columns the full name of the original file as named in the data directory (column 1) and the properly formatted file name as described above (e.g., SAMPLENAME.R1.fastq.gz) (column 2). If the 'labels.txt' file is provided, then all files in the data directory must be provided in the labels.txt file, not just the files for which renaming is required. In addition, sample renaming occurs at the fastq file level, NOT at the sample level. As a result, the 'labels.txt' file must contain an entry for every file separately, as follows:
SAMPLENAME1_1000_R1_fastq.gz  SAMPLENAME1.R1.fastq.gz
SAMPLENAME1_1000_R2_fastq.gz  SAMPLENAME1.R2.fastq.gz
SAMPLENAME2_1000_R1_fastq.gz  SAMPLENAME2.R1.fastq.gz
SAMPLENAME2_1000_R2_fastq.gz  SAMPLENAME2.R2.fastq.gz

Once all read files have been placed in a single data directory, and they have been properly named or a 'labels.txt' files has been provided, you can use the 'Open Directory' button next to the 'Data Directory' input field to navigate to the directory that contains your input data. Similarly, you can then use the 'Open Directory' button next to the 'Working Directory' input field to navigate to a parent directory where you want output data to be written. Once you have pointed to this parent directory, you must then add an additional unique name for a working directory to be created. As an example:

 1. Use open directory to navigate to '/data/CCBR/projects'
 2. In the 'Working Directory' input field, add to this path the name of the directory that will be created and within which all pipeline outputs will be written: '/data/CCBR/projects/pipe_out_to_be_created'

### RNASeq Variant Calling Workflow Selection and Options

Next, in the 'Options' box at the bottom of the GUI, choose 'Variant Calling'. Once this option has been specified, you're ready to test and then run your pipeline! First, click the 'Initialize Directory' button, which will create the directory specified in the 'Working Directory' input field. If this completes successfully, a small box will appear telling you it was successful. Next, click the 'Dry Run' button. This is a complete run of the workflow, without actually processing any of the data. This step is used as a sanity check to ensure that all of the inputs and outputs of each rule in the workflow are properly specified, and that the file names were correctly interpreted. If it is successful, a window will open listing the inputs and outputs for each rule to be run, and if you scroll down to the bottom of the window, you should see a count of the number of times each rule should be run. If you have this count at the bottom of the window, and no errors are listed, then the dry run was successful. Now, click the 'Run' button. After a few seconds (sometimes longer, don't panic!), if submission is successful, a box will pop up telling you your pipeline has been submitted, and you will receive an email.

### Tracking Your Pipeline

Progress and success/failure of your pipeline can be tracked several ways:
1. Within the GUI, set up the fields exactly as you did above when you started the pipeline, but instead of initializing, select 'Progress' from the 'View' menu at the top of the GUI. This will generate a workflow, with the the completed steps in colored circles, and the incomplete steps in gray.
2 Alternatively, you can simply read the last line of the 'snakemake.log' file in the 'Reports' directory within the working directory. This file is written to every time a job is submitted or completed, giving you information concerning the % jobs completed, as well as any error messages describing failed jobs.

## Workflow Outputs

### QC
The main QC output of the RNAseq Variant Calling pipeline is the 'multiqc_report.html'. The multiqc_report.html file resides in the working directory, can be opened in any html viewer (e.g., Firefox, Safari, Chrome), and contains details of all QC metrics generated in our pipeline. Specifically, users should focus on the coverage statistics, read quality statistics, and duplication rates in the 'General Statistics' table at the top of the report, as well as utilizing the summarizing plots to examine contamination rates, trimming performance, and mapping/coverage performance. Specific to RNAseq data, users should also closely examine the gene coverage plots and feature counts to ensure that gene-level coverage is not overly biased towards one end of genes, and that the coverage of coding and noncoding regions is approximately as expected (this is heavily dictated by the type of library; e.g., total RNA vs mRNA selection).

### Variant Calling Outputs
Once you have thoroughly examined the QC outputs for your samples, and you are content with the overall quality of your data, you can proceed to the variant calls. For the RNAseq variant calling pipeline, we provide only a single workflow for variant detection, which is optimized for germline variant detection. However, because allelic balance assumptions are not valid for RNAseq expression data (i.e., heterozygous alleles will often NOT be expressed in anything remotely close to equal proportions), any somatic allele that is expressed at detectable levels can be called provided the reads covering it are of sufficient quality and mappable.

The RNASeq Variant Calling workflow executes GATK Best Practices without modification, calling only SNPs and short INDELs. While we do not provide structural variant calling (gene fusion detection) in this workflow, we do have a gene fusion calling pipeline that can be run independently. Briefly, joint SNP and INDEL variant detection is conducted across all samples included in the pipeline run using the GATK Haplotypcaller under default settings. This produces the 'combined.vcf' call file. Because RNAseq is inherently "noisy" due to variation in expression at both the gene and allele levels, this combined.vcf is NOT intended for downstream analysis, as it will contain a large number of false positive calls and therefore requires extensive filtering. The final call set appropriate for downstream analysis is found in the combined.strictFilter.vcf file in the main working directory.

### Additional Outputs
1. sample_network.bmp - this file is found in the main working directory, and is a phylogenetic network depicting the relationships amongst all samples included in the pipeline run, based on raw genetic distance. This figure essentially acts as a QC to ensure that any related samples actually appear related, multiple samples from the same person, pedigree, or ethnic group actually cluster as expected, etc.

2. admixture_out/admixture_table.tsv - this text file can be directly opened in excel, and depicts the proportion ancestry for the 5 super populations of the 1000 genomes dataset (EUR=European, EAS=East Asian, SAS=South Asian, AFR=African, AMR=Americas) of each sample run through the pipeline.

3. full_annot.txt.zip - this is the full annotation table generated by the AVIA annotation tool (https://avia-abcc.ncifcrf.gov/apps/site/sub_analysis/?id=3). After decompressing, this tab-delimited table can be opened in excel or any text editing tool, and corresponds to all variants called in the 'combined.strictFilter.vcf' call set. It contains extensive annotations concerning predicted impacts of individual mutations (e.g., SIFT, Polyphen, etc.), known SNP/INDEL identifiers (e.g., dbSNP, COSMIC, ClinVar, etc.), population allele frequencies (ExAC, 1k Genomes), and much more.