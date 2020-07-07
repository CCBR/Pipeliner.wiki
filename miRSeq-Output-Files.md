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
    * [miRDeep2: Annotated Reads Only](#miRDeep2:-Annotated-Reads-Only)
    * [miRDeep2: Novel Read Mapping](#miRDeep2:-Novel-Read-Mapping)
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

### Adapter trimmed reads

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
