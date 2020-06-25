

Successful completion of Phase 1 of the ChIPseq tutorial demo data will create the following file/folder structure:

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

`.bigwig` folder contains alignments in bigwig format which is smaller than bam format and easy for quick visualizations using genome browsers like [IGV](https://software.broadinstitute.org/software/igv/). Each sample has 3 bigwig files:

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

`deeptools` folder has the following set of files for each group (a group includes all replicates for that group including input samples):

* fingerprint plot related files:
  * `fingerprint.metrics.Q5DD.tsv`: fingerprint plot stats
  * `fingerprint.Q5DD.pdf`: fingerprint plot with Q5DD data
  * `fingerprint.sorted.pdf`: fingerprint plot with unfiltered data
* heatmap and profile plots focused on various genomic loci:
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



```bash






├── cluster.json
├── HPC_usage_table.txt
├── logfiles
│   └── blank
├── pairs
├── peakcall.tab
├── pipeline_ctrl.sh
├── run.json
├── samples
├── Snakefile


├── fastQC
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_fastqc.html
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_fastqc.zip
│   ├── CTCF_ChIP_macrophage_p20_2.R1.trim_fastqc.html
│   ├── CTCF_ChIP_macrophage_p20_2.R1.trim_fastqc.zip
│   ├── CTCF_ChIP_macrophage_p3_1.R1.trim_fastqc.html
│   ├── CTCF_ChIP_macrophage_p3_1.R1.trim_fastqc.zip
│   ├── CTCF_ChIP_macrophage_p3_2.R1.trim_fastqc.html
│   ├── CTCF_ChIP_macrophage_p3_2.R1.trim_fastqc.zip
│   ├── CTCF_ChIP_MEF_p20_1.R1.trim_fastqc.html
│   ├── CTCF_ChIP_MEF_p20_1.R1.trim_fastqc.zip
│   ├── CTCF_ChIP_MEF_p20_2.R1.trim_fastqc.html
│   ├── CTCF_ChIP_MEF_p20_2.R1.trim_fastqc.zip
│   ├── WCE_p20_input.R1.trim_fastqc.html
│   ├── WCE_p20_input.R1.trim_fastqc.zip
│   ├── WCE_p3_input.R1.trim_fastqc.html
│   └── WCE_p3_input.R1.trim_fastqc.zip
├── FQscreen
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_screen.html
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_screen.png
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_screen.txt
│   ├── CTCF_ChIP_macrophage_p20_2.R1.trim_screen.html
│   ├── CTCF_ChIP_macrophage_p20_2.R1.trim_screen.png
│   ├── CTCF_ChIP_macrophage_p20_2.R1.trim_screen.txt
│   ├── CTCF_ChIP_macrophage_p3_1.R1.trim_screen.html
│   ├── CTCF_ChIP_macrophage_p3_1.R1.trim_screen.png
│   ├── CTCF_ChIP_macrophage_p3_1.R1.trim_screen.txt
│   ├── CTCF_ChIP_macrophage_p3_2.R1.trim_screen.html
│   ├── CTCF_ChIP_macrophage_p3_2.R1.trim_screen.png
│   ├── CTCF_ChIP_macrophage_p3_2.R1.trim_screen.txt
│   ├── CTCF_ChIP_MEF_p20_1.R1.trim_screen.html
│   ├── CTCF_ChIP_MEF_p20_1.R1.trim_screen.png
│   ├── CTCF_ChIP_MEF_p20_1.R1.trim_screen.txt
│   ├── CTCF_ChIP_MEF_p20_2.R1.trim_screen.html
│   ├── CTCF_ChIP_MEF_p20_2.R1.trim_screen.png
│   ├── CTCF_ChIP_MEF_p20_2.R1.trim_screen.txt
│   ├── WCE_p20_input.R1.trim_screen.html
│   ├── WCE_p20_input.R1.trim_screen.png
│   ├── WCE_p20_input.R1.trim_screen.txt
│   ├── WCE_p3_input.R1.trim_screen.html
│   ├── WCE_p3_input.R1.trim_screen.png
│   └── WCE_p3_input.R1.trim_screen.txt
├── FQscreen2
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_screen.html
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_screen.png
│   ├── CTCF_ChIP_macrophage_p20_1.R1.trim_screen.txt
│   ├── CTCF_ChIP_macrophage_p20_2.R1.trim_screen.html
│   ├── CTCF_ChIP_macrophage_p20_2.R1.trim_screen.png
│   ├── CTCF_ChIP_macrophage_p20_2.R1.trim_screen.txt
│   ├── CTCF_ChIP_macrophage_p3_1.R1.trim_screen.html
│   ├── CTCF_ChIP_macrophage_p3_1.R1.trim_screen.png
│   ├── CTCF_ChIP_macrophage_p3_1.R1.trim_screen.txt
│   ├── CTCF_ChIP_macrophage_p3_2.R1.trim_screen.html
│   ├── CTCF_ChIP_macrophage_p3_2.R1.trim_screen.png
│   ├── CTCF_ChIP_macrophage_p3_2.R1.trim_screen.txt
│   ├── CTCF_ChIP_MEF_p20_1.R1.trim_screen.html
│   ├── CTCF_ChIP_MEF_p20_1.R1.trim_screen.png
│   ├── CTCF_ChIP_MEF_p20_1.R1.trim_screen.txt
│   ├── CTCF_ChIP_MEF_p20_2.R1.trim_screen.html
│   ├── CTCF_ChIP_MEF_p20_2.R1.trim_screen.png
│   ├── CTCF_ChIP_MEF_p20_2.R1.trim_screen.txt
│   ├── WCE_p20_input.R1.trim_screen.html
│   ├── WCE_p20_input.R1.trim_screen.png
│   ├── WCE_p20_input.R1.trim_screen.txt
│   ├── WCE_p3_input.R1.trim_screen.html
│   ├── WCE_p3_input.R1.trim_screen.png
│   └── WCE_p3_input.R1.trim_screen.txt
├── kraken
│   ├── CTCF_ChIP_macrophage_p20_1.trim.fastq.kraken_bacteria.krona.html
│   ├── CTCF_ChIP_macrophage_p20_1.trim.fastq.kraken_bacteria.taxa.txt
│   ├── CTCF_ChIP_macrophage_p20_2.trim.fastq.kraken_bacteria.krona.html
│   ├── CTCF_ChIP_macrophage_p20_2.trim.fastq.kraken_bacteria.taxa.txt
│   ├── CTCF_ChIP_macrophage_p3_1.trim.fastq.kraken_bacteria.krona.html
│   ├── CTCF_ChIP_macrophage_p3_1.trim.fastq.kraken_bacteria.taxa.txt
│   ├── CTCF_ChIP_macrophage_p3_2.trim.fastq.kraken_bacteria.krona.html
│   ├── CTCF_ChIP_macrophage_p3_2.trim.fastq.kraken_bacteria.taxa.txt
│   ├── CTCF_ChIP_MEF_p20_1.trim.fastq.kraken_bacteria.krona.html
│   ├── CTCF_ChIP_MEF_p20_1.trim.fastq.kraken_bacteria.taxa.txt
│   ├── CTCF_ChIP_MEF_p20_2.trim.fastq.kraken_bacteria.krona.html
│   ├── CTCF_ChIP_MEF_p20_2.trim.fastq.kraken_bacteria.taxa.txt
│   ├── kraken_bacteria.taxa.summary.txt
│   ├── WCE_p20_input.trim.fastq.kraken_bacteria.krona.html
│   ├── WCE_p20_input.trim.fastq.kraken_bacteria.taxa.txt
│   ├── WCE_p3_input.trim.fastq.kraken_bacteria.krona.html
│   └── WCE_p3_input.trim.fastq.kraken_bacteria.taxa.txt
├── QC
│   ├── CTCF_ChIP_macrophage_p20_1.ccurve
│   ├── CTCF_ChIP_macrophage_p20_1.preseq.dat
│   ├── CTCF_ChIP_macrophage_p20_1.preseq.log
│   ├── CTCF_ChIP_macrophage_p20_1.Q5DD.NGSQC_report.txt
│   ├── CTCF_ChIP_macrophage_p20_1.Q5DD.NGSQC.txt
│   ├── CTCF_ChIP_macrophage_p20_2.ccurve
│   ├── CTCF_ChIP_macrophage_p20_2.preseq.dat
│   ├── CTCF_ChIP_macrophage_p20_2.preseq.log
│   ├── CTCF_ChIP_macrophage_p20_2.Q5DD.NGSQC_report.txt
│   ├── CTCF_ChIP_macrophage_p20_2.Q5DD.NGSQC.txt
│   ├── CTCF_ChIP_macrophage_p3_1.ccurve
│   ├── CTCF_ChIP_macrophage_p3_1.preseq.dat
│   ├── CTCF_ChIP_macrophage_p3_1.preseq.log
│   ├── CTCF_ChIP_macrophage_p3_1.Q5DD.NGSQC_report.txt
│   ├── CTCF_ChIP_macrophage_p3_1.Q5DD.NGSQC.txt
│   ├── CTCF_ChIP_macrophage_p3_2.ccurve
│   ├── CTCF_ChIP_macrophage_p3_2.preseq.dat
│   ├── CTCF_ChIP_macrophage_p3_2.preseq.log
│   ├── CTCF_ChIP_macrophage_p3_2.Q5DD.NGSQC_report.txt
│   ├── CTCF_ChIP_macrophage_p3_2.Q5DD.NGSQC.txt
│   ├── CTCF_ChIP_MEF_p20_1.ccurve
│   ├── CTCF_ChIP_MEF_p20_1.preseq.dat
│   ├── CTCF_ChIP_MEF_p20_1.preseq.log
│   ├── CTCF_ChIP_MEF_p20_1.Q5DD.NGSQC_report.txt
│   ├── CTCF_ChIP_MEF_p20_1.Q5DD.NGSQC.txt
│   ├── CTCF_ChIP_MEF_p20_2.ccurve
│   ├── CTCF_ChIP_MEF_p20_2.preseq.dat
│   ├── CTCF_ChIP_MEF_p20_2.preseq.log
│   ├── CTCF_ChIP_MEF_p20_2.Q5DD.NGSQC_report.txt
│   ├── CTCF_ChIP_MEF_p20_2.Q5DD.NGSQC.txt
│   ├── Macrophage_p20.NGSQC.Q5DD.png
│   ├── Macrophage_p3.NGSQC.Q5DD.png
│   ├── MEF_p20.NGSQC.Q5DD.png
│   ├── QCTable.txt
│   ├── WCE_p20_input.ccurve
│   ├── WCE_p20_input.preseq.dat
│   ├── WCE_p20_input.preseq.log
│   ├── WCE_p20_input.Q5DD.NGSQC_report.txt
│   ├── WCE_p20_input.Q5DD.NGSQC.txt
│   ├── WCE_p3_input.ccurve
│   ├── WCE_p3_input.preseq.dat
│   ├── WCE_p3_input.preseq.log
│   ├── WCE_p3_input.Q5DD.NGSQC_report.txt
│   └── WCE_p3_input.Q5DD.NGSQC.txt
├── rawfastQC
│   ├── CTCF_ChIP_macrophage_p20_1.R1_fastqc.html
│   ├── CTCF_ChIP_macrophage_p20_1.R1_fastqc.zip
│   ├── CTCF_ChIP_macrophage_p20_2.R1_fastqc.html
│   ├── CTCF_ChIP_macrophage_p20_2.R1_fastqc.zip
│   ├── CTCF_ChIP_macrophage_p3_1.R1_fastqc.html
│   ├── CTCF_ChIP_macrophage_p3_1.R1_fastqc.zip
│   ├── CTCF_ChIP_macrophage_p3_2.R1_fastqc.html
│   ├── CTCF_ChIP_macrophage_p3_2.R1_fastqc.zip
│   ├── CTCF_ChIP_MEF_p20_1.R1_fastqc.html
│   ├── CTCF_ChIP_MEF_p20_1.R1_fastqc.zip
│   ├── CTCF_ChIP_MEF_p20_2.R1_fastqc.html
│   ├── CTCF_ChIP_MEF_p20_2.R1_fastqc.zip
│   ├── WCE_p20_input.R1_fastqc.html
│   ├── WCE_p20_input.R1_fastqc.zip
│   ├── WCE_p3_input.R1_fastqc.html
│   └── WCE_p3_input.R1_fastqc.zip
├── Reports
│   ├── activatables.js
│   ├── cal.on.target.pl
│   ├── ccbr_pipeliner_git_commit_version.txt
│   ├── InitialChIPseqQC.dot
│   ├── InitialChIPseqQC.dot2
│   ├── InitialChIPseqQC.gif
│   ├── InitialChIPseqQC.png
│   ├── InitialChIPseqQC.summary
│   ├── InitialChIPseqQC.svg
│   ├── initialqc.stats
│   ├── makeasnake.log
│   ├── makeasnake.log.2020_06_21_23_35_27
│   ├── make.json.py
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
│   ├── ngser.html
│   ├── ngser.pl
│   ├── pipeliner.js
│   ├── reporter2.py
│   ├── run_qc.sh
│   ├── snakemake.log
│   ├── snakemake.log.2020_06_21_23_32_33
│   ├── sorttable.js
│   ├── stats2html.py
│   ├── stats.css
│   ├── sum-fastq-lite.py
│   ├── summarize_fastqc_reports.py
│   ├── summarize_NGSQCToolkit_reports.py
│   ├── summarize_qualimap_reports.py
│   ├── tabs.css
│   ├── tabs.gif
│   ├── toc.js
│   └── writeexcel.py
├── Scripts
│   ├── admixplot.R
│   ├── admixture_post.pl
│   ├── admixture_prep.pl
│   ├── align_qc.R
│   ├── atac_nrf.py
│   ├── avia_check_status.pl
│   ├── avia_make_bed.pl
│   ├── avia.pl
│   ├── avia.sh
│   ├── bam2strandedbw.pe.sh
│   ├── bam2strandedbw.se.sh
│   ├── bam_count_concord_stats.py
│   ├── cal.on.target.pl
│   ├── ChIPseeker.rmd
│   ├── cnplot.R
│   ├── CollectPipelineStats2Tab_v2.3.pl
│   ├── combine.py
│   ├── Coverage_calc4.pl
│   ├── coverage.R
│   ├── createtable
│   ├── CustomSeuratFunctions.R
│   ├── dedupcol.R
│   ├── deseq2call.R
│   ├── deseq2.R
│   ├── Deseq2Report.Rmd
│   ├── DiffBind_pipeliner.Rmd
│   ├── doublets.R
│   ├── EBSeq.py
│   ├── ebseq.R
│   ├── EbseqReport.Rmd
│   ├── edgeRcall.R
│   ├── edgeR.R
│   ├── EdgerReport.Rmd
│   ├── FC2karyo.py
│   ├── filterMetrics
│   ├── filtersamples.py
│   ├── filtersamples.R
│   ├── filterSampleTable.py
│   ├── filter_usage_summary.py
│   ├── fontfile
│   ├── frip_plot.py
│   ├── fusingFusion.py
│   ├── fusionCounter.py
│   ├── fusionSummary.sh
│   ├── genecounts.R
│   ├── genejunctioncounts.R
│   ├── get_read_length.py
│   ├── get_rnaseqvar_read_length.pl
│   ├── get_strandness.py
│   ├── gtf2bed.pl
│   ├── integrateBatches.R
│   ├── jaccard_score.py
│   ├── joincounts.R
│   ├── junctioncounts.R
│   ├── karyoploter.R
│   ├── karyoplot.py
│   ├── kraken_process_taxa.sh
│   ├── limmacall.R
│   ├── limma_edgeR_DESeq2_venn.R
│   ├── LimmaReport.Rmd
│   ├── limmavoom.R
│   ├── maftools.R
│   ├── magick.R
│   ├── make_database.pl
│   ├── make_freec_pass1_exome_tn_config.pl
│   ├── make_freec_pass1_wgs_tn_config.pl
│   ├── make_freec_pass2_exome_tn_config.pl
│   ├── make_freec_pass2_wgs_tn_config.pl
│   ├── make_freec_wgs_tumoronly_config.pl
│   ├── make_fusioninspector_input.pl
│   ├── make_oncofuse_input.pl
│   ├── make_pindel_config.pl
│   ├── make_sample_network.pl
│   ├── make_theta_config.pl
│   ├── merge_rsem_results.py
│   ├── ngsqc_plot.py
│   ├── pcacall.R
│   ├── PcaReport.Rmd
│   ├── phantompeakqualtools
│   │   ├── peakCallingPipelineForIdr.txt
│   │   ├── README.txt
│   │   ├── run_spp_nodups.R
│   │   ├── run_spp.R
│   │   └── spp_1.10.1.tar.gz
│   ├── plotngsplot.sh
│   ├── prep_mafs.pl
│   ├── reformat_bed.pl
│   ├── reformat_bed.py
│   ├── rsemcounts.R
│   ├── run_alview.pl
│   ├── runChIPseeker.R
│   ├── runDiffBind.R
│   ├── run_sequenza.R
│   ├── scrna_cca_call.R
│   ├── scrna_cca.Rmd
│   ├── scrna_cluster_call.R
│   ├── scrna_cluster.Rmd
│   ├── scrna_initial_call.R
│   ├── scrna_initial.Rmd
│   ├── scrna_jackstraw_call.R
│   ├── scrna_jackstraw.Rmd
│   ├── scrna_multicluster_call.R
│   ├── scrna_multicluster.Rmd
│   ├── scrnaQC.R
│   ├── scrnaQC_Reports.R
│   ├── scrnaQC.Rmd
│   ├── sleuth.R
│   ├── split.combined.py
│   ├── summarize_CNVs.pl
│   ├── summarize_usage.pl
│   ├── Tab2Excel_v2.3.pl
│   └── vcfAnnFirst_snpEff.py
│   ├── blank
└── trim
```

