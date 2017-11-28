This section offers an introduction to the Whole Genome Sequencing (WGS) pipelines available in the CCBR Pipeliner module, an overview of each workflows, and detailed descriptions of the QC and variant calling outputs. For detailed descriptions of the individual tools outlined in the WES workflows, refer to the specific tool's documentation and web sites (tools are listed below).

# Initial QC

For all exome and genome pipelines, workflows consist of 2 stages: initial QC and variant calling. The initialQC portion of the workflow MUST ALWAYS BE EXECUTED TO COMPLETION BEFORE VARIANT CALLING. Following initialization of the GUI, the user is required to supply a project ID (this can be left as the default 'project', or can be changed to something more meaningful), and email address (must be an NIH email address 'user.name@nih.gov' to use several proprietary NIH-licensed tools), and a flow cell ID (can be any additional descriptor you prefer).

Next, in the 'Pipeline Family' dropdown menu, select 'genomeseq'. In the 'Genome' dropdown menu, select the human or mouse reference genome version you prefer for your analysis. Currently, mm9 is not fully supported. In addition, some tools are not available for hg38 (e.g., MutSigCV), and will not run if hg38 is selected. We recommend hg19 for all human analyses, unless the user has good reason to prefer hg38.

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

### WGS Workflow Selection and Options

Next, in the 'Options' box at the bottom of the GUI, you can specify the branch of the WGS workflow that you would like to run. In this case, choose 'InitialQC'. Once this option has been specified, you're ready to test and then run your pipeline! First, click the 'Initialize Directory' button, which will create the directory specified in the 'Working Directory' input field. If this completes successfully, a small box will appear telling you it was successful. Next, click the 'Dry Run' button. This is a complete run of the workflow, without actually processing any of the data. This step is used as a sanity check to ensure that all of the inputs and outputs of each rule in the workflow are properly specified, and that the file names were correctly interpreted. If it is successful, a window will open listing the inputs and outputs for each rule to be run, and if you scroll down to the bottom of the window, you should see a count of the number of times each rule should be run. If you have this count at the bottom of the window, and now errors are listed, then the dry run was successful. Now, click the 'Run' button. After a few seconds (sometimes longer, don't panic!), if submission is successful, a box will pop up telling you your pipeline has been submitted, and you will receive an email 

### Tracking Your Pipeline

Progress and success/failure of your pipeline can be tracked several ways:
1. Within the GUI, set up the fields exactly as you did above when you started the pipeline, but instead of initializing, select 'Progress' from the 'View' menu at the top of the GUI. This will generate a workflow, with the the completed steps in colored circles, and the incomplete steps in gray.
2 Alternatively, you can simply read the last line of the 'snakemake.log' file in the 'Reports' directory within the working directory. This file is written to every time a job is submitted or completed, giving you information concerning the % jobs completed, as well as any error messages describing failed jobs.

## InitialQC Workflow and Outputs

The main outputs of the initialQC portion of the WGS pipeline are the 'multiqc_report.html' and the final BAM files that serve as input for all variant calling tools (all named as SAMPLENAME.recal.bam). The multiqc_report.html file resides in the working directory, can be opened in any html viewer (e.g., Firefox, Safari, Chrome, etc.), and contains details of all QC metrics generated in our pipeline. Specifically, users should focus on the coverage statistics, read quality statistics, and duplication rates in the 'General Statistics' table at the top of the report, as well as utilizing the summarizing plots to examine contamination rates, trimming performance, and mapping/coverage performance.

# WGS Variant Detection Workflows

Once you have thoroughly examined the QC outputs for your samples, and you are content with the overall quality of your data, you are ready to move on to variant detection. The CCBR Pipeliner module provides 3 options for variant detection that can be run following successful completion of the initialQC portion of the WGS pipeline.

1. Germline Variant Calling - This workflow essentially executes GATK Best Practices with a few modifications to call germline SNPs and INDELs. In addition, we provide structural variants called using Manta v1.2.0, Delly, and Svaba. We also provide copy number calling using Canvas, and basic analyses of sample relatedness and ancestry (e.g., % European, African, etc.).

2. Tumor-Normal Somatic Variant Calling - This workflow calls somatic SNPs and INDELs using three variant detection algorithms, generates copy number calls with CNVkit and Canvas, structural variants with Manta v1.2.0, Delly and Svaba, estimates of contamination and tumor purity/clonality, and basic analyses of sample relatedness and ancestry (e.g., % European, African, etc.).

3. Tumor-only Somatic Variant Calling - This workflow calls somatic SNPs and INDELs using only MuTect2, generates copy number calls with Canvas, structural variants with Manta v1.2.0, and basic analyses of sample relatedness and ancestry (e.g., % European, African, etc.).

## Germline Variant Detection Pipeline

This pipeline can be started in exactly the same manner as the initialQC workflow described above, with the exception that you do NOT need to initialize another working directory. Simply point the 'Data Directory' and 'Working Directory' fields to the same location as you did for the initialQC workflow, select 'Germline' in the Options box, and proceed to the Dry Run and Run buttons, in that order again.

### SNPs and INDELs
This pipeline is essentially the GATK Best Practices with a few alterations detailed below. Briefly, joint SNP and INDEL variant detection is conducted across all samples included in a pipeline run using the GATK Haplotypcaller under default settings. This produces the 'combined.vcf' call file. This file is subsequently filtered at two levels of stringency based on several GATK annotations:

1. A strict set of criteria (QD < 2.0, FS > 60.0, MQ < 40.0, MQRankSum < -12.5, ReadPosRankSum < -8.0 for SNPs; QD < 2.0, FS > 200.0, ReadPosRankSum < -20.0 for INDELs) generates the 'combined.strictFilter.vcf'. This call set is highly stringent, maximizing the true positive rate at the expense of an elevated false negative rate. This call set is really only intended for more general population genetic scale analyses (e.g., burden tests, admixture, linkage/pedigree based analysis, etc.) where false positives can be significantly confounding.

2. A relaxed set of criteria (QD < 2.0, FS > 60.0 for SNPs; QD < 2.0, FS > 200.0 for INDELs) generates the 'combined.relaxedFilter.vcf' file. This call set is an attempt to optimize the balance between false positive and false negative, and is generally suitable for all discovery applications. Unless you have strong justification otherwise, the 'combined.relaxedFilter.vcf' file should be used for all downstream analyses.

### Structural Variants
Structural variants called using Manta result in a joint VCF residing at manta_out/results/variants/diploidSV.vcf.gz. Structural variants and INDELs produced by Svaba reside in svaba_out/. Delly outputs can be found in delly_out/.

### Additional Outputs
1. sample_network.bmp - this file is found in the main working directory, and is a phylogenetic network depicting the relationships amongst all samples included in the pipeline run, based on raw genetic distance. This figure essentially acts as a QC to ensure that any related samples actually appear related, multiple samples from the same person, pedigree, or ethnic group actually cluster as expected, etc.

2. admixture_out/admixture_table.tsv - this text file can be directly opened in excel, and depicts the proportion ancestry for the 5 super populations of the 1000 genomes dataset (EUR=European, EAS=East Asian, SAS=South Asian, AFR=African, AMR=Americas) of each sample run through the pipeline.

3. full_annot.txt.zip - this is the full annotation table generated by the AVIA annotation tool (https://avia-abcc.ncifcrf.gov/apps/site/sub_analysis/?id=3). After decompressing, this tab-delimited table can be opened in excel or any text editing tool, and corresponds to all variants called in the 'combined.relaxedFilter.vcf' call set. It contains extensive annotations concerning predicted impacts of individual mutations (e.g., SIFT, Polyphen, etc.), known SNP/INDEL identifiers (e.g., dbSNP, COSMIC, ClinVar, etc.), population allele frequencies (ExAC, 1k Genomes), and much more.

## Tumor-Normal Somatic Variant Detection Pipeline

The tumor-normal pipelines require the tumor-normal pairs to be specified, and there are two ways to do this:

1. The paired normal and tumor samples can be specified directly in the GUI. When you specify 'Somatic Tumor-Normal' in the Pipeline dropdown menu of the Options box, a 'Pairs' window will open. Within that window you can write in the pairs, with each pair on a separate line, the normal sample in the first column, the tumor sample in the second column, and with a tab separating the columns.
2. Another way to provide the sample pairings is to have them written in a text file named 'pairs', in the same format as required in the pairs box (Normal\tTumor\n; a unique pair on each line). You can place this file in the working directory (you'll have to replace the 'pairs' files that already resides there) and then simply click the 'Load' button below the 'Pairs' box. This will load the pairs directly into the JSON.

Individual germline samples samples can be used multiple times (e.g., for multiple tumors from the same patient), as long as one of the two samples in the pair is unique. You cannot run the exact pair in duplicate in the same run.

### SNPs and INDELs
SNPs and/or short INDELs (shorter than the length of the NGS read) are independently called using 3 tools:
1. MuTect2 - results found in mutect2_out directory. We STRONGLY recommend using the final MuTect2 variant calls for all downstream analyses. We use a panel of normals (PON) developed from the ExAC (excluding TCGA) dataset, filtered for variants <0.001 in the general population, and also including an in-house set of blacklisted recurrent germline variants that are not found in population databases. We provide additional callers for comparison and due to the preference of more heavily used callers by some investigators, and also for the eventual approach of joint somatic detection across multiple callers.
2. Strelka - results found in strelka_out directory
3. Mutect - results found in mutect_out directory

For each of these tools, variants are called in a paired tumor-normal fashion, with default settings. For each sample, the resulting VCF is fully annotated using VEP v88 and converted to a MAF file using the vcf2maf tool. Resulting MAF files are found in the onctotator_out directory within each caller's results directory (e.g., mutect2_out/oncotator_out/NORMAL+TUMOR.maf). Individual sample MAF files are then merged within the oncotator_out directory for each caller (e.g., mutect2_out/oncotator_out/mutect2_merged.maf), and MutSigCV is run for each caller separately (e.g., mutect2_out/mutsigCV_out/). In addition, within each caller's output directory, an oncoplot for the top 30 non-silent mutated genes and a general MAF summary are generated. Finally, within each caller's output directory, a database file is generated (e.g., mutect2_out/mutect2_variants.database) that can be uploaded to the CCBR Variant Browser (http://ccbrweb.nci.nih.gov/vcfbrowser.html) and filtered based on any of the annotations, and then exported for downstream analysis.

### Structural Variants
Structural variants are called for each tumor-normal pair using multiple callers (Manta, Svaba, and Delly). Manta somatic VCFs for each pair can be found in manta_out/NORMAL+TUMOR/results/variants/somaticSV.vcf.gz. For svaba, *svaba.somatic.sv.vcf and *svaba.somatic.indel.vcf files for each tumor-normal pair are written in the svaba_out directory. For delly, separate VCFs for transversions (*_trans.vcf), deletions (*_del.vcf), insertions (*_ins.vcf), inversions (*_inv.vcf), and duplications (*_dup.vcf) are generated for each tumor-normal pair in the delly_out directory.

### Copy Number Variants
Two different tools are used for copy number calling.
Copy number variation is called in a paired tumor-normal mode using CNVkit v0.8.5, and results are written in the cnvkit_out directory. Each tumor-normal pair has an output directory within the cnvkit_out directory, and each pair's directory contains a scatter plot of log2 copy number ratios for that tumor (TUMORNAME.png), in addition to several other segment-style output files CNVkit generates. In the main cnvkit_out directory, each tumor-normal pair has a *.gainloss and *_calls.cns file. The gainloss file contains all genes involved in putative copy number changes. The calls file has a list of all called copy number segments, the absolute copy number of each segment, the allelic copy number for each segment, the genes included in the segment, b-allele frequencies, log2 ratios, depth, probe count, and weight. The final summary files that most users are going to want to analyses are in the main cnvkit_out directory.
1. CNplot.pdf - This file plots copy number summaries across the genome (autosomes only) across all samples in the pipeline run. The y-axis depicts the percent of samples involved in an event in a given genomic window, while the x-axis represents genomic position. Light red depicts copy number gain proportions (2 < CN < 5), light blue depict copy number loss (CN = 1), dark red depicts high level amplifications (CN >= 5), and dark blue depicts homozygous deletions (CN = 0).
2. CNVkit_summary_heatmap.pdf - Heatmap illustrating genome-wide patterns in log2 ratios across all samples.
3. *Genes.txt summary files - a collection of tables summarizing at the gene level all high level amplifications (AmplifiedGene.txt), homozygous deletions (DeletedGenes.txt), losses of heterozygosity (LOHGenes.txt), and a table of all called non-diploid genes (AllCNValteredGenes.txt). Each table lists every relevant gene in alphabetical order, the number of samples in the analysis for which the event was detected, the array of samples for which it was called, the copy number of each of these samples, and the start and end point of the segment for each event.

We also call CNVs (and tumor purity and policy as well) with Canvas, with outputs written to the canvas_out directory. For each tumor-normal pair, a separate directory is generated (e.g., canvas_out/NORMAL+TUMOR/) with CNV VCFs for the tumor and normal written separately. In addition, in the header of each tumor VCF, estimates for purity and policy are given.

An important consideration for copy number calling from exome is the impact of tumor impurity. In general, we do not recommend 'believing' the CNV results produced via our pipeline for any sample(s) <60% tumor purity or <80X mean depth. While increased depth can overcome these purity limitations, exceptional caution is recommended for relatively impure samples. To assess the confidence of CNV calls for these potentially suboptimal samples, we generate *segmetrics reports for every segment for each tumor-normal pair.

### Germline Variants
Germline SNPs and INDELs are called jointly across all samples following the WES Germline workflow (outlined above), and the final VCF (combined.vcf) is written in the germline_vcfs directory.

### Tumor Purity, Contamination, Sample Network, Admixture
To estimate tumor purity and contamination, we utilized ThetA2 and Conpair, respectively. This results of these two tools are summarized in the final multiqc_report.html file generated in the main working directory, and the outputs for these tools are generated in the conpair_out and theta_out directories. A sample phylogenetic network illustrating the relationships amongst all samples in the analysis based on raw genetic distance is generated (sample_network.bmp) in the main working directory. In addition, an admixture table (admixture_out/admixture_table.tsv) is generated that can be directly opened in excel, and depicts the proportion ancestry for the 5 super populations of the 1000 genomes dataset (EUR=European, EAS=East Asian, SAS=South Asian, AFR=African, AMR=Americas) of each sample run through the pipeline.

## Tumor-Only Somatic Variant Detection Pipeline

In general, the tumor-only pipeline is a stripped down version of the tumor-normal pipeline. We only run MuTect2 for somatic variant detection, with the same PON and filtering as described above for the tumor-normal pipeline. In addition, we call copy number variants with CNVkit against a flat reference. This is a suboptimal approach, but potentially still useful in conjunction with other evidence for a copy number event (e.g., dramatic shifts in expression or b-allele frequency shifts). Last, contamination and tumor purity estimates are excluded from the tumor-only pipeline.