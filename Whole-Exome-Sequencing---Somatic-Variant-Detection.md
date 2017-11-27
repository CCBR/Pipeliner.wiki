This section offers an introduction to the WES Somatic Variant Calling pipeline, an overview of the workflow, and detailed descriptions of the QC and variant calling outputs. For detailed descriptions of the individual tools outlined in the WES workflows, refer to the specific tool's documentation and web sites.

# Initial QC

For all exome and genome pipelines, workflows consist of 2 stages: initial QC, and variant calling. The initialQC portion of the workflow MUST ALWAYS BE EXECUTED TO COMPLETION BEFORE VARIANT CALLING. Following initialization of the GUI, the user is required to supply a project ID (this can be left as the default 'project', or can be changed to something more meaningful), and email address (must be an NIH email address 'user.name@nih.gov' to use several proprietary NIH-licensed tools), and a flow cell ID (can be any additional descriptor you prefer).

Next, in the 'Pipeline Family' dropdown menu, select 'exomeseq'. In the 'Genome' dropdown menu, select the human or mouse reference genome version you prefer for your analysis. Currently, mm9 is not fully supported. In addition, some tools are not available for hg38 (e.g., MutSigCV), and will not run if hg38 is selected. We recommend hg19 for all human analyses, unless the user has good reason to prefer hg38.

### Input Specification

