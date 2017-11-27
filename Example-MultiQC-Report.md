# MultiQC Report
A modular tool to aggregate results from bioinformatics analyses across many samples into a single report.
Not sure where to start? Watch a tutorial video [here](https://www.youtube.com/watch?v=qPbIlO_KWN0).
## General Statistics 
A tabular form of general statistics can be found at the begining of the MultiQC report file. Which look like this:
[[Images/RNA-Seq_Doc/MultiQC_Report/General Statistics.png|alt=Fig. General Statistics]] 

_Fig. General Statistics_
# Cutadapt
[Cutadapt](https://cutadapt.readthedocs.io/en/stable/) is a tool to find and remove adapter sequences, primers, poly-Atails and other types of unwanted sequence from your high-throughput sequencing reads.

This plot shows the number of reads with certain lengths of adapter trimmed. Obs/Exp shows the raw counts divided by the number expected due to sequencing errors. A defined peak may be related to adapter length. See the [cutadapt documentation](http://cutadapt.readthedocs.io/en/latest/guide.html#how-to-read-the-report) for more information on how these numbers are generated.

[[Images/RNA-Seq_Doc/MultiQC_Report/Cutadapt.png|alt=Fig. Cutadapt]] _Fig. Cutadapt_

# FastQ Screen
[FastQ Screen](http://www.bioinformatics.babraham.ac.uk/projects/fastq_screen/) allows you to screen a library of sequences in FastQ format against a set of sequence databases so you can see if the composition of the library matches with what you expect.

[[Images/RNA-Seq_Doc/MultiQC_Report/General Statistics.png|alt=Fig. General Statistics]] _Fig. FastQ Screen_

# FastQC
[FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a quality control tool for high throughput sequence data, written by Simon Andrews at the Babraham Institute in Cambridge.



[ddd](https://github.com/CCBR/Pipeliner/blob/102bbbc2e24ae286f6ddb9c5ce58996ccb854dde/multiqc_report.html)
[[Images/RNA-Seq_Doc/MultiQC_Report.png|alt=Fig. 2. Project_Information]] _Fig. 2. Project_Information_

***
