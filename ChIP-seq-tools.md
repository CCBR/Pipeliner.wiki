# Table of Contents

- [Quality control pipeline (phase1)](#quality-control-pipeline-phase-1)
  - [Quality control assessment tools](#quality-control-assessment-tools)
  - [Data processing tools](#data-processing-tools)

## Quality control pipeline (phase 1)

### Quality control assessment tools

| Tool                     | Version | Notes                                                        |
| ------------------------ | ------- | ------------------------------------------------------------ |
| FastQC<sup>1</sup>       | 0.11.5  | Assess sequencing quality, run before and after adapter trimming |
| Kraken<sup>2</sup>       | 1.1     | Assess microbial taxonomic composition                       |
| KronaTools<sup>3</sup>   | 2.7     | Visualize kraken output                                      |
| FastQ Screen<sup>4</sup> | 0.9.3   | Assess contamination; additional dependencies: bowtie2/2.3.4, perl/5.24.3 |
| Preseq<sup>5</sup>       | 2.0.3   | Estimate library complexity                                  |
| NGSQC<sup>6</sup>        |         | NEED TO PUT SOMETHING HERE                                   |
| MultiQC<sup>7</sup>      | 1.7     | Aggregate sample statistics and quality-control information across all samples |

### Data processing tools

| Tool                   | Version | Notes                                                        |
| ---------------------- | ------- | ------------------------------------------------------------ |
| Cutadapt<sup>8</sup>   | 1.18    | Remove adapter sequences and perform quality trimming        |
| BWA<sup>9</sup> mem    | 0.7.17  | Read alignment, first to identify reads aligning to blacklisted regions and later for the remainder of the genome |
| Picard<sup>10</sup>    | 2.17.11 | Run SamToFastq (for blacklist read removal) and MarkDuplicates (to remove PCR duplicates in PE data) |
| SAMtools<sup>11</sup>  | 1.6     | Remove reads with mapQ less than 6. Also run flagstat and idxstats to calculate alignment statistics. |
| MACS<sup>12</sup>      | 2.1.1   | Run filterdup on SE data (`--keep-dup=”auto”`) to remove PCR duplicates |
| Bedtools<sup>13</sup>  | 2.27.1  | Run intersect and bedtobam to convert .tag.Align.gz to .bam for use with Deeptools (specific to SE data) |
| ppqt<sup>14</sup>      | 2.0     | Also known as phantompeakqualtools, used to calculate estimated fragment length (used for bigwig and peak calling for SE data). Also produces QC metrics: NSC and RSC. |
| deepTools<sup>15</sup> | 3.0.1   | Used for bigwig creation and multiple QC metrics. Use bamcoverage to create RPGC-normalized data: `--binSize 25 --smoothLength 75 --normalizeUsing RPGC`. For PE data, add `--centerReads`. For Control SE, add `-e 200`. For ChIP SE, add `-e [estimated fragment length]`. For control subtraction (inputnorm), use bigwigCompare: `--binSize 25 --operation ‘subtract’`. Run multiBigWigSummary, plotCorrelation, plotPCA, plotFingerprint, computeMatrix, plotHeatmap, and plotProfile for QC plots. |


### References

**<sup>1</sup>FastQC:** Andrews, S. (2010). FastQC: a quality control tool for high throughput sequence data. [https://www.bioinformatics.babraham.ac.uk/projects/fastqc/](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)

**<sup>2</sup>Kraken:** Wood, D. E. and S. L. Salzberg (2014). "Kraken: ultrafast metagenomic sequence classification using exact alignments." Genome Biol 15(3): R46. [http://ccb.jhu.edu/software/kraken/](http://ccb.jhu.edu/software/kraken/)

**<sup>3</sup>Krona:** Ondov, B. D., et al. (2011). "Interactive metagenomic visualization in a Web browser." BMC Bioinformatics 12(1): 385. [https://github.com/marbl/Krona/wiki](https://github.com/marbl/Krona/wiki)

**<sup>4</sup>FastQ Screen:** Wingett, S. and S. Andrews (2018). "FastQ Screen: A tool for multi-genome mapping and quality control." F1000Research 7(2): 1338. [https://www.bioinformatics.babraham.ac.uk/projects/fastq_screen/](https://www.bioinformatics.babraham.ac.uk/projects/fastq_screen/)

**<sup>5</sup>Preseq:** Daley, T. and A.D. Smith (2013). Predicting the molecular complexity of sequencing libraries. Nat Methods 10(4): 325-7. [http://smithlabresearch.org/software/preseq/](http://smithlabresearch.org/software/preseq/)

**<sup>6</sup>NGSQC:** Mendoza-Parra M., et al. (2013). A quality control system for profiles obtained by ChIP sequencing. Nucleic Acids Research 41(21,): e196.

**<sup>7</sup>MultiQC:** Ewels, P., et al. (2016). "MultiQC: summarize analysis results for multiple tools and samples in a single report." Bioinformatics 32(19): 3047-3048. [https://multiqc.info/docs/](https://multiqc.info/docs/)

**<sup>8</sup>Cutadapt:** Martin, M. (2011). "Cutadapt removes adapter sequences from high-throughput sequencing reads." EMBnet 17(1): 10-12. [https://cutadapt.readthedocs.io/en/stable/](https://cutadapt.readthedocs.io/en/stable/)

**<sup>9</sup>BWA:** Li H. and Durbin R. (2009) Fast and accurate short read alignment with Burrows-Wheeler Transform. Bioinformatics 25: 1754-60. [http://bio-bwa.sourceforge.net/bwa.shtml](http://bio-bwa.sourceforge.net/bwa.shtml)

**<sup>10</sup>Picard:** The Picard toolkit. [https://broadinstitute.github.io/picard/](https://broadinstitute.github.io/picard/)

**<sup>11</sup>SAMtools:** Li, H., et al. (2009). "The Sequence Alignment/Map format and SAMtools." Bioinformatics 25(16): 2078-2079. [http://www.htslib.org/doc/samtools.html](http://www.htslib.org/doc/samtools.html)

**<sup>12</sup>MACS:** Zhang, Y., et al. (2008). Model-based Analysis of ChIP-Seq (MACS). Genome Biol 9: R137. [https://github.com/macs3-project/MACS](https://github.com/macs3-project/MACS)

**<sup>13</sup>Bedtools:** Quinlan, A.R. (2014). BEDTools: The Swiss‐Army Tool for Genome Feature Analysis. Current Protocols in Bioinformatics, 47: 11.12.1-11.12.34. [https://bedtools.readthedocs.io/en/latest/index.html](https://bedtools.readthedocs.io/en/latest/index.html)

**<sup>14</sup>ppqt:** Landt S.G., et al. (2012). ChIP-seq guidelines and practices of the ENCODE and modENCODE consortia. Genome Res 22(9): 1813-31. [https://github.com/kundajelab/phantompeakqualtools](https://github.com/kundajelab/phantompeakqualtools)

**<sup>15</sup>deepTools:** Ramírez, F., et al. (2016). [deepTools2: A next Generation Web Server for Deep-Sequencing Data Analysis](http://nar.oxfordjournals.org/content/early/2016/04/12/nar.gkw257.abstract), Nucleic Acids Research, 44(W1), W160-W165.

