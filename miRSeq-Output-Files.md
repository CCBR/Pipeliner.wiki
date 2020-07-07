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
|
|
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
|
|
├── groups.tab
├── contrasts.tab
```

## Quality Control

### Pre-trim FastQC
These files 
```

```

### Adapter trimmed reads
These files are produced by Cutadapt by trimming the adapter sequences from the read sequences.

```
<WorkingDirectory>
|
|
├── trim
│   ├── Control_1_miRNA_S1.R1.trim.fastq.gz
│   ├── Control_2_miRNA_S2.R1.trim.fastq.gz
│   ├── Control_3_miRNA_S3.R1.trim.fastq.gz
│   ├── Control_4_miRNA_S4.R1.trim.fastq.gz
│   ├── TreatmentA_1_miRNA_S5.R1.trim.fastq.gz
│   ├── TreatmentA_2_miRNA_S6.R1.trim.fastq.gz
│   ├── TreatmentA_3_miRNA_S7.R1.trim.fastq.gz
│   ├── TreatmentA_4_miRNA_S8.R1.trim.fastq.gz
│   ├── TreatmentB_1_miRNA_S9.R1.trim.fastq.gz
│   ├── TreatmentB_2_miRNA_S10.R1.trim.fastq.gz
│   ├── TreatmentB_3_miRNA_S11.R1.trim.fastq.gz
│   └── TreatmentB_4_miRNA_S12.R1.trim.fastq.gz
```

### Kraken

### Post-trim FastQC

### FastQ Screen

### MultiQC Report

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
├── run.json
├── samples
├── Scripts
│   └── ...
├── slurmfiles
│   └── ...
├── Snakefile
└── submit_slurm.sh
```
