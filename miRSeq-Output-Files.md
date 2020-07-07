# Table of Contents

* [Inputs](#Inputs)
    * [Initial input files](#Initial-input-files)
    * [Input tab files](#Input-tab-files)
* [Quality Control](#Quality-Control)
    * [Pre-trim FastQC](#Pre-trim-FastQC)
    * [Adapter trimmed reads](#Adapter-trimmed-reads)
    * [Kraken outputs](#Kraken)
    * [Post-trim FastQC](#Post-trim-FastQC)
    * [Fastq Screen](#FastQ-Screen)
    * [MultiQC Report](#MultiQC-Report)
* [miRDeep2 Outputs](#miRDeep2-Outputs)
    * [Preliminary FASTA conversion](#Preliminary-FASTA-conversion)
    * [miRDeep2 Mapper](#miRDeep2-Mapper)
    * [miRDeep2: Annotated Reads Only](#miRDeep2-Annotated-Reads-Only)
    * [miRDeep2: Novel Read Mapping](#miRDeep2-Novel-Read-Mapping)
* [Differential expression](#Differential-expression)

## Inputs
### Initial input files
These files are generated during the `Initialize Directory` and are linked from the rawdata directory.

```
<WorkingDirectory>
│
│
├── Control_1_miRNA_S1.R1.fastq.gz -> /data/CCBR_Pipeliner/testdata/mirseq/fastq/Control_1_miRNA_S1.R1.fastq.gz
├── Control_2_miRNA_S2.R1.fastq.gz -> /data/CCBR_Pipeliner/testdata/mirseq/fastq/Control_2_miRNA_S2.R1.fastq.gz
├── ...
├── ...
├── TreatmentB_3_miRNA_S11.R1.fastq.gz -> /data/CCBR_Pipeliner/testdata/mirseq/fastq/TreatmentB_3_miRNA_S11.R1.fastq.gz
├── TreatmentB_4_miRNA_S12.R1.fastq.gz -> /data/CCBR_Pipeliner/testdata/mirseq/fastq/TreatmentB_4_miRNA_S12.R1.fastq.gz
```

### Input tab files 
These are the tab-delimited files created by the user to indicate groups and contrasts

```
<WorkingDirectory>
│
│
├── groups.tab
├── contrasts.tab
```

## Quality Control

### Pre-trim FastQC
These files are available in the `rawQC` directory and are produced by the first round of FastQC, performed on the reads before adapter trimming.

```
<WorkingDirectory>
│
│
├── rawQC
│   ├── Control_1_miRNA_S1.R1_fastqc.html
│   ├── Control_1_miRNA_S1.R1_fastqc.zip
│   ├── Control_2_miRNA_S2.R1_fastqc.html
│   ├── Control_2_miRNA_S2.R1_fastqc.zip
│   ├── ...
│   ├── TreatmentB_3_miRNA_S11.R1_fastqc.html
│   ├── TreatmentB_3_miRNA_S11.R1_fastqc.zip
│   ├── TreatmentB_4_miRNA_S12.R1_fastqc.html
│   └── TreatmentB_4_miRNA_S12.R1_fastqc.zip
├── ...
```

### Adapter trimmed reads
These files are produced by Cutadapt by trimming the adapter sequences from the read sequences.

```
<WorkingDirectory>
│
│
├── trim
│   ├── Control_1_miRNA_S1.R1.trim.fastq.gz
│   ├── Control_2_miRNA_S2.R1.trim.fastq.gz
│   ├── ...
│   ├── TreatmentB_3_miRNA_S11.R1.trim.fastq.gz
│   └── TreatmentB_4_miRNA_S12.R1.trim.fastq.gz
├── ...
```

### Kraken
Kraken is a tool for evaluating the degree of contamination in the individual samples and produces html reports for each sample.

```
<WorkingDirectory>
│
│
├── kraken
│   ├── Control_1_miRNA_S1.trim.fastq.kraken_bacteria.krona.html
│   ├── Control_1_miRNA_S1.trim.fastq.kraken_bacteria.taxa.txt
│   ├── Control_2_miRNA_S2.trim.fastq.kraken_bacteria.krona.html
│   ├── Control_2_miRNA_S2.trim.fastq.kraken_bacteria.taxa.txt
│   ├── ...
│   ├── TreatmentB_4_miRNA_S12.trim.fastq.kraken_bacteria.krona.html
│   └── TreatmentB_4_miRNA_S12.trim.fastq.kraken_bacteria.taxa.txt
├── ...
```

### Post-trim FastQC
FastQC is also performed after adapter trimming to evaluate the quality of the reads without appended adapter sequences. It also includes two files containing the read length statistics. These results are available in the QC directory.

```
<WorkingDirectory>
│
│
├── QC
│   ├── Control_1_miRNA_S1.R1.trim_fastqc.html
│   ├── Control_1_miRNA_S1.R1.trim_fastqc.zip
│   ├── Control_2_miRNA_S2.R1.trim_fastqc.html
│   ├── ...
│   ├── readlength.err
│   ├── readlength.txt
│   ├── ...
│   ├── TreatmentB_3_miRNA_S11.R1.trim_fastqc.html
│   ├── TreatmentB_3_miRNA_S11.R1.trim_fastqc.zip
│   ├── TreatmentB_4_miRNA_S12.R1.trim_fastqc.html
│   └── TreatmentB_4_miRNA_S12.R1.trim_fastqc.zip
├── ...
```
### FastQ Screen
FastQ Screen is run twice, with different configuration files. The results for the first run are stored in the `FQscreen` directory and perform a preliminary mapping to identify likely species from which the reads were obtained. The second run is stored in the `FQscreen2` directory and aligns the reads to ribosomal and UniVec sequences.

```
<WorkingDirectory>
│
│
├── FQscreen
│   ├── Control_1_miRNA_S1.R1.trim_screen.html
│   ├── Control_1_miRNA_S1.R1.trim_screen.png
│   ├── Control_1_miRNA_S1.R1.trim_screen.txt
│   ├── Control_2_miRNA_S2.R1.trim_screen.html
│   ├── Control_2_miRNA_S2.R1.trim_screen.png
│   ├── Control_2_miRNA_S2.R1.trim_screen.txt
│   ├── ...
│   ├── TreatmentB_4_miRNA_S12.R1.trim_screen.html
│   ├── TreatmentB_4_miRNA_S12.R1.trim_screen.png
│   └── TreatmentB_4_miRNA_S12.R1.trim_screen.txt
├── FQscreen2
│   ├── Control_1_miRNA_S1.R1.trim_screen.html
│   ├── Control_1_miRNA_S1.R1.trim_screen.png
│   ├── Control_1_miRNA_S1.R1.trim_screen.txt
│   ├── ...
│   ├── TreatmentB_4_miRNA_S12.R1.trim_screen.html
│   ├── TreatmentB_4_miRNA_S12.R1.trim_screen.png
│   └── TreatmentB_4_miRNA_S12.R1.trim_screen.txt
├── ...
```

### MultiQC Report
The MultiQC report, which compiles all the results of the different QC programs into a single html report, is in the Reports directory.

```
<WorkingDirectory>
│
│
├── Reports
│   ├── ...
│   ├── multiqc_data
│   │   ├── multiqc_data.json
│   │   ├── multiqc_fastqc.txt
│   │   ├── multiqc_fastq_screen.txt
│   │   ├── multiqc_general_stats.txt
│   │   ├── multiqc.log
│   │   └── multiqc_sources.txt
│   ├── multiqc_report.html
│   ├── ...
│   └── ...
├── ...

```
 
## miRDeep2 Outputs

### Preliminary FASTA conversion

### miRDeep2 Mapper

### miRDeep2: Annotated Reads Only

### miRDeep2: Novel Read Mapping

## Differential expression
Coming soon!

## Miscellaneous outputs from the Pipeliner Snakemake
Many of these files are produced by Pipeliner in order to run the pipeline to completion.

```
<WorkingDirectory>
|
|
├── cluster.json
├── HPC_usage_table.txt
├── pairs
├── pipeline_ctrl.sh
├── Reports
│   └── ...
├── run.json
├── samples
├── Scripts
│   └── ...
├── slurmfiles
│   └── ...
├── Snakefile
└── submit_slurm.sh
```
