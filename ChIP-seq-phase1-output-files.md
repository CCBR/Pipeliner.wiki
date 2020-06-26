

# Table of Contents

- [Rawdata files](#rawdata-files)
- [Sequencing quality and contamination assessments](#sequencing-quality-and-contamination-assessments)
  - [FastQC](#fastqc)
  - [FastQScreen](#fastqscreen)
  - [Kraken/Krona](#krakenkrona)
- [ChIP quality and replicate concordance assessments](#chip-quality-and-replicate-concordance-assessments)
  - [Deeptools outputs](#deeptools-outputs)
  - [ChIP-seq relevant QC](#chip-seq-relevant-qc)
  - [Multiqc report](#multiqc-report)
- [Alignment and Visualization files](#alignment-and-visualization-files)
  - [Bams](#bams)
  - [Bigwigs](#bigwigs)
- [Other important files](#other-important-files)

Successful completion of Phase 1 of the ChIPseq tutorial demo data will create the following file/folder structure:

## Rawdata files

Symlinks to the raw fastq files:

```bash
<working_dir>
│ 
│ 
├── CTCF_ChIP_macrophage_p20_1.R1.fastq.gz -> /data/CCBR_Pipeliner/testdata/chipseq//SRR3081748_1.fastq.gz
├── CTCF_ChIP_macrophage_p20_2.R1.fastq.gz -> /data/CCBR_Pipeliner/testdata/chipseq//SRR3081749_1.fastq.gz
├── ...
├── ...
```

## Sequencing quality and contamination assessments:

### FastQC

`rawfastqc` and `fastqc` folders contains sequencing quality assessment results using [fastqc](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) for raw and preprocess fastq files. Each file has a *.zip* archive and a *.html* report. These results are also summarized across samples in the *multiqc_report.html* file.

```bash
<working_dir>
│ 
│
├── rawfastQC
│   ├── CTCF_ChIP_macrophage_p20_1.R1_fastqc.html
│   ├── CTCF_ChIP_macrophage_p20_1.R1_fastqc.zip
│   ├── ...
│   ├── ...
├── fastQC
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_fastqc.html
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_fastqc.zip
│   ├── ...
│   ├── ...
```

### FastQScreen

1 million reads from each sample are screened against the following database using [Fastqscreen](https://www.bioinformatics.babraham.ac.uk/projects/fastq_screen/):

* Human
* Mouse
* Bacteria
* Fungi
* Viruses
* [UniVec](https://www.ncbi.nlm.nih.gov/tools/vecscreen/univec/)
* Ribosomal sequences

The results are saved in the `FQscreen` and `FQscreen2` folders. You can expect 6 files per sample as shown the example below:

```bash
<working_dir>
│ 
│ 
├── FQscreen
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_screen.html
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_screen.png
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_screen.txt
│   ├── ...
│   ├── ...
├── FQscreen2
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_screen.html
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_screen.png
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_screen.txt
│   ├── ...
│   ├── ...
```

### Kraken/Krona

[Kraken](https://ccb.jhu.edu/software/kraken/) provides a k-mer based approach which assigns each read to a bacterial reference in an "all known bacterial species" database. These are reported in the `*.taxa.txt` files per sample. These assignments can then be interactively visualized in a html file using [Krona](https://github.com/marbl/Krona/wiki).

```bash
<working_dir>
│ 
│ 
├── kraken
│   ├── CTCF_ChIP_macrophage_p20_1.trim.fastq.kraken_bacteria.krona.html
│   ├── CTCF_ChIP_macrophage_p20_1.trim.fastq.kraken_bacteria.taxa.txt
│   ├── ...
│   ├── ...
```

## ChIP quality and replicate concordance assessments

### Deeptools outputs

deeptools` folder has the following set of files for each group (a group includes all replicates for that group including input samples):

* [fingerprint](https://deeptools.readthedocs.io/en/develop/content/tools/plotFingerprint.html?highlight=fingerprint#background) plot related files:
  * `fingerprint.metrics.Q5DD.tsv`: fingerprint plot stats
  * `fingerprint.Q5DD.pdf`: fingerprint plot with Q5DD data
  * `fingerprint.sorted.pdf`: fingerprint plot with unfiltered data
* [heatmap and profile](https://deeptools.readthedocs.io/en/develop/content/tools/plotHeatmap.html) plots focused on various genomic loci:
  * *metagene*: all genes in the genome normalized by gene length
  * *prot.metagene*: same as above but focused on protein-coding genes only
  * *TSS*: around transcription start sites of all genes
  * *prot.TSS*: same as above but focused on protein-coding genes only

```bash
<working_dir>
│ 
│ 
├── deeptools
│   ├── Macrophage_p20.fingerprint.metrics.Q5DD.tsv
│   ├── Macrophage_p20.fingerprint.Q5DD.pdf
│   ├── Macrophage_p20.fingerprint.sorted.pdf
│   ├── Macrophage_p20.metagene_heatmap.Q5DD.RPGC.pdf
│   ├── Macrophage_p20.metagene_heatmap.sorted.RPGC.pdf
│   ├── Macrophage_p20.metagene_profile.Q5DD.RPGC.pdf
│   ├── Macrophage_p20.metagene_profile.sorted.RPGC.pdf
│   ├── Macrophage_p20.prot.metagene_heatmap.Q5DD.RPGC.pdf
│   ├── Macrophage_p20.prot.metagene_heatmap.sorted.RPGC.pdf
│   ├── Macrophage_p20.prot.metagene_profile.Q5DD.RPGC.pdf
│   ├── Macrophage_p20.prot.metagene_profile.sorted.RPGC.pdf
│   ├── Macrophage_p20.prot.TSS_heatmap.Q5DD.RPGC.pdf
│   ├── Macrophage_p20.prot.TSS_heatmap.sorted.RPGC.pdf
│   ├── Macrophage_p20.prot.TSS_profile.Q5DD.RPGC.pdf
│   ├── Macrophage_p20.prot.TSS_profile.sorted.RPGC.pdf
│   ├── Macrophage_p20.TSS_heatmap.Q5DD.RPGC.pdf
│   ├── Macrophage_p20.TSS_heatmap.sorted.RPGC.pdf
│   ├── Macrophage_p20.TSS_profile.Q5DD.RPGC.pdf
│   ├── Macrophage_p20.TSS_profile.sorted.RPGC.pdf
│   ├── ...
│   ├── ...
```

`deeptools` folder `sorted_fingerprint` subfolder with fingerprint stats for unfiltered bam files.

```bash
<working_dir>
│ 
│ 
├── deeptools
│   ├── sorted_fingerprint
│   │   ├── Macrophage_p20.fingerprint.metrics.sorted.tsv
│   │   ├── Macrophage_p3.fingerprint.metrics.sorted.tsv
│   │   └── MEF_p20.fingerprint.metrics.sorted.tsv
```

`deeptools` folder contains principle component analysis plots with all samples.

```bash
<working_dir>
│ 
│ 
├── deeptools
│   ├── pca.Q5DD.RPGC.pdf
│   ├── pca.sorted.RPGC.pdf
```

`deeptools` folder also contain spearman correlation plots (heatmaps and scatterplots) with all samples

```bash
<working_dir>
│ 
│ 
├── deeptools
│   ├── spearman_heatmap.Q5DD.RPGC_mqc.png
│   ├── spearman_heatmap.Q5DD.RPGC.pdf
│   ├── spearman_heatmap.sorted.RPGC.pdf
│   ├── spearman_scatterplot.Q5DD.RPGC.pdf
│   └── spearman_scatterplot.sorted.RPGC.pdf
```

### ChIP-seq relevant QC

`QC` folder contains more ChIP-seq relevant qc metrics. For eg. 

* Preseq is used to assess library complexity. 
* NGSQC is used to compare ChIP quality between replicates/samples. These results are also summarized per group.

*QCTable.txt* neatly aggregrates all the QC metrics into a single tab-delimited file which can be easily read into Microsoft Excel.

```bash
<working_dir>
│ 
│
├── QC
│   ├── CTCF_ChIP_macrophage_p20_1.ccurve
│   ├── CTCF_ChIP_macrophage_p20_1.preseq.dat
│   ├── CTCF_ChIP_macrophage_p20_1.preseq.log
│   ├── ...
│   ├── ...
│   ├── CTCF_ChIP_macrophage_p20_1.Q5DD.NGSQC_report.txt
│   ├── CTCF_ChIP_macrophage_p20_1.Q5DD.NGSQC.txt
│   ├── ...
│   ├── ...
│   ├── Macrophage_p20.NGSQC.Q5DD.png
│   ├── ...
│   ├── ...
│   └── QCTable.txt
```

### Multiqc report

Along with some other housekeeping files the `Reports` folder contains the `multiqc_report.html` which graphically aggregates all QC assestments into one report.

```bash
<working_dir>
│ 
│
├── Reports
│   ├── ...
│   ├── ...
│   ├── multiqc_data
│   │   ├── multiqc_bcbio_metrics.txt
│   │   ├── multiqc_chip-specific_qc_metrics.txt
│   │   ├── multiqc_data.json
│   │   ├── multiqc_fastqc.txt
│   │   ├── multiqc_fastq_screen.txt
│   │   ├── multiqc_general_stats.txt
│   │   ├── multiqc.log
│   │   ├── multiqc_samtools_flagstat.txt
│   │   ├── multiqc_samtools_idxstats.txt
│   │   ├── multiqc_sources.txt
│   │   ├── seqbuster_isomirs.txt
│   │   └── seqbuster_mirs.txt
│   ├── multiqc_report.html
│   ├── ...
│   ├── ...
```

## Alignment and Visualization files:

### Bams

`bam` folder has following files for each sample:

 * `.bam`: binary version of the alignment file. There are 3 versions of alignment files:
   * `sorted.bam`: all alignments sorted by coordinates
   * `Q5.bam`: sorted alignments filtered to exclude alignments with MAPQ<5
   * `Q5DD.bam`: deduplicated version of the `Q5.bam` file
 * Each of the `.bam` files may also have the following secondary files:
   * `.bai`: index for the `.bam` file
   * `.flagstat`: file containing the alignment statistics
   * `.idxstat`: file containing number of reads aligning per chromosome
   * `.ppqt`: cross-correlation statistics
   * `.pdf`: cross-correlation plots
     * `.tagAlign.gz`: alignments in bed format for downstream peak calling by MACS2

```bash
<working_dir>
│ 
│ 
├── bam
│   ├── CTCF_ChIP_macrophage_p20_1.Q5.bam.bai
│   ├── CTCF_ChIP_macrophage_p20_1.Q5.bam.flagstat
│   ├── CTCF_ChIP_macrophage_p20_1.Q5.bam.idxstat
│   ├── CTCF_ChIP_macrophage_p20_1.Q5DD.bam
│   ├── CTCF_ChIP_macrophage_p20_1.Q5DD.bam.bai
│   ├── CTCF_ChIP_macrophage_p20_1.Q5DD.bam.flagstat
│   ├── CTCF_ChIP_macrophage_p20_1.Q5DD.bam.idxstat
│   ├── CTCF_ChIP_macrophage_p20_1.Q5DD.pdf
│   ├── CTCF_ChIP_macrophage_p20_1.Q5DD.ppqt
│   ├── CTCF_ChIP_macrophage_p20_1.Q5DD.tagAlign.gz
│   ├── CTCF_ChIP_macrophage_p20_1.sorted.bam
│   ├── CTCF_ChIP_macrophage_p20_1.sorted.bam.bai
│   ├── CTCF_ChIP_macrophage_p20_1.sorted.bam.flagstat
│   ├── CTCF_ChIP_macrophage_p20_1.sorted.bam.idxstat
│   ├── CTCF_ChIP_macrophage_p20_1.sorted.pdf
│   ├── CTCF_ChIP_macrophage_p20_1.sorted.ppqt
│   ├── ...
│   ├── ...
```

### Bigwigs

`.bigwig` folder contains alignments in [bigwig](https://genome.ucsc.edu/goldenpath/help/bigWig.html) format which is smaller than bam format and easy for quick visualizations using genome browsers like [IGV](https://software.broadinstitute.org/software/igv/). Each sample has 3 bigwig files:

* `.sorted.RPGC.bw`: created by normalizing the corresponding `.sorted.bam` file to 1X genome coverage
* `.Q5DD.RPGC.bw`: created by normalizing the corresponding `.Q5DD.bam` file to 1X genome coverage
* `.Q5DD.RPGC.inputnorm.bw`: created by subtracting the normalized input bigwig file from the normalized ChIP bigwig

```bash
<working_dir>
│ 
│ 
├── bigwig
│   ├── CTCF_ChIP_macrophage_p20_1.Q5DD.RPGC.bw
│   ├── CTCF_ChIP_macrophage_p20_1.Q5DD.RPGC.inputnorm.bw
│   ├── CTCF_ChIP_macrophage_p20_1.sorted.RPGC.bw
│   ├── ...
│   ├── ...
```

## Other important files

Some of the other important files in the `working_dir` are:

* `cluster.json`: outlines the resources requested for each *Snakemake* rule
* `Snakefile`: contains all the *Snakemake* rules
* `HPC_usage_table.txt`: tabular report of how each *Snakemake* rule utilized the HPC cluster with details
* `run.json`: json file saving all GUI selections
* `peakcall.tab`: tab-delimited file defining which samples are ChIP and what are their corresponding input samples

```bash

<working_dir>
│ 
│ 
├── cluster.json
├── Snakefile
├── HPC_usage_table.txt
├── run.json
├── peakcall.tab
├── ...
├── ...
```

All other folder and files in the `working_dir` are for housekeeping and are required for successful execution of the CCBR_Pipeliner.