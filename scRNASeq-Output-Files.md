# Table of Contents
* [Input Files](#input-files)
* [Single Sample Quality Control](#single-sample-quality-control)
* [Multisample Outputs](#multisample-outputs)

## Input files
### Initial input files

```
<WorkingDirectory>
│ 
│
├──...
├── sample1_NR.h5 -> /data/CCBR_Pipeliner/testdata/scrnaseq/h5/sample1_NR.h5
├── sample1_R.h5 -> /data/CCBR_Pipeliner/testdata/scrnaseq/h5/sample1_R.h5
├── sample2_NR.h5 -> /data/CCBR_Pipeliner/testdata/scrnaseq/h5/sample2_NR.h5
├── sample2_R.h5 -> /data/CCBR_Pipeliner/testdata/scrnaseq/h5/sample2_R.h5
├──...
```

### Input tab files
<WorkingDirectory>
│ 
│
├── contrasts.tab
├──...

## Single Sample Quality Control

## Multisample Outputs

## Differential Expression
Coming soon

## Miscellaneous Pipeliner Outputs
```
<WorkingDirectory>
│ 
│ 
├── cluster.json

├── filtered
│   ├── sample1_NR_doublets.rds
│   ├── sample1_NR.rds
│   ├── sample1_R_doublets.rds
│   ├── sample1_R.rds
│   ├── sample2_NR_doublets.rds
│   ├── sample2_NR.rds
│   ├── sample2_R_doublets.rds
│   └── sample2_R.rds
├── flags
│   ├── sample1_NR.txt
│   ├── sample1_R.txt
│   ├── sample2_NR.txt
│   └── sample2_R.txt
├── groups.tab
├── HPC_usage_table.txt
├── integration
│   ├── merged
│   │   └── R-NR
│   │       └── R-NR.rds
│   └── seurat_batch_corrected
│       └── R-NR
│           └── R-NR.rds
├── logfiles
│   └── blank
├── pairs
├── pipeline_ctrl.sh
├── QC
│   ├── QC_Report_sample1_NR.html
│   ├── QC_Report_sample1_R.html
│   ├── QC_Report_sample2_NR.html
│   ├── QC_Report_sample2_R.html
│   ├── sample1_NR
│   │   └── images
│   │       ├── cellAnnotUMAP_BP_encode_sample1_NR.pdf
│   │       ├── cellAnnotUMAP_dice_sample1_NR.pdf
│   │       ├── cellAnnotUMAP_HPCA_sample1_NR.pdf
│   │       ├── cellAnnotUMAP_monaco_sample1_NR.pdf
│   │       ├── cellAnnotUMAP_Novershtern_sample1_NR.pdf
│   │       ├── cellAnnotVln_BP_encode_sample1_NR.pdf
│   │       ├── cellAnnotVln_dice_sample1_NR.pdf
│   │       ├── cellAnnotVln_HPCA_sample1_NR.pdf
│   │       ├── cellAnnotVln_monaco_sample1_NR.pdf
│   │       ├── cellAnnotVln_Novershtern_sample1_NR.pdf
│   │       ├── cellCycle_sample1_NR.pdf
│   │       ├── cellsRemovedVenn_sample1_NR.png
│   │       ├── cellsRemovedVenn_sample1_NR.png.2020-07-08_18-53-14.log
│   │       ├── clusterResolution_0.4_sample1_NR.pdf
│   │       ├── clusterResolution_0.6_sample1_NR.pdf
│   │       ├── clusterResolution_0.8_sample1_NR.pdf
│   │       ├── clusterResolution_1.0_sample1_NR.pdf
│   │       ├── clusterResolution_1.2_sample1_NR.pdf
│   │       ├── doublets_sample1_NR.pdf
│   │       ├── filterStats_sample1_NR.png
│   │       ├── mitoPct_postFilter_sample1_NR.pdf
│   │       ├── mitoPct_preFilter_sample1_NR.pdf
│   │       ├── nCount_postFilter_sample1_NR.pdf
│   │       ├── nCount_preFilter_sample1_NR.pdf
│   │       ├── nFeature_postFilter_sample1_NR.pdf
│   │       ├── nFeature_preFilter_sample1_NR.pdf
│   │       ├── primaryAnnotation_sample1_NR.pdf
│   │       ├── silhouetteResolution_0.4_sample1_NR.pdf
│   │       ├── silhouetteResolution_0.6_sample1_NR.pdf
│   │       ├── silhouetteResolution_0.8_sample1_NR.pdf
│   │       ├── silhouetteResolution_1.0_sample1_NR.pdf
│   │       └── silhouetteResolution_1.2_sample1_NR.pdf
│   ├── sample1_R
│   │   └── images
│   │       ├── cellAnnotUMAP_BP_encode_sample1_R.pdf
│   │       ├── cellAnnotUMAP_dice_sample1_R.pdf
│   │       ├── cellAnnotUMAP_HPCA_sample1_R.pdf
│   │       ├── cellAnnotUMAP_monaco_sample1_R.pdf
│   │       ├── cellAnnotUMAP_Novershtern_sample1_R.pdf
│   │       ├── cellAnnotVln_BP_encode_sample1_R.pdf
│   │       ├── cellAnnotVln_dice_sample1_R.pdf
│   │       ├── cellAnnotVln_HPCA_sample1_R.pdf
│   │       ├── cellAnnotVln_monaco_sample1_R.pdf
│   │       ├── cellAnnotVln_Novershtern_sample1_R.pdf
│   │       ├── cellCycle_sample1_R.pdf
│   │       ├── cellsRemovedVenn_sample1_R.png
│   │       ├── cellsRemovedVenn_sample1_R.png.2020-07-08_18-16-39.log
│   │       ├── clusterResolution_0.4_sample1_R.pdf
│   │       ├── clusterResolution_0.6_sample1_R.pdf
│   │       ├── clusterResolution_0.8_sample1_R.pdf
│   │       ├── clusterResolution_1.0_sample1_R.pdf
│   │       ├── clusterResolution_1.2_sample1_R.pdf
│   │       ├── doublets_sample1_R.pdf
│   │       ├── filterStats_sample1_R.png
│   │       ├── mitoPct_postFilter_sample1_R.pdf
│   │       ├── mitoPct_preFilter_sample1_R.pdf
│   │       ├── nCount_postFilter_sample1_R.pdf
│   │       ├── nCount_preFilter_sample1_R.pdf
│   │       ├── nFeature_postFilter_sample1_R.pdf
│   │       ├── nFeature_preFilter_sample1_R.pdf
│   │       ├── primaryAnnotation_sample1_R.pdf
│   │       ├── silhouetteResolution_0.4_sample1_R.pdf
│   │       ├── silhouetteResolution_0.6_sample1_R.pdf
│   │       ├── silhouetteResolution_0.8_sample1_R.pdf
│   │       ├── silhouetteResolution_1.0_sample1_R.pdf
│   │       └── silhouetteResolution_1.2_sample1_R.pdf
│   ├── sample2_NR
│   │   └── images
│   │       ├── cellAnnotUMAP_BP_encode_sample2_NR.pdf
│   │       ├── cellAnnotUMAP_dice_sample2_NR.pdf
│   │       ├── cellAnnotUMAP_HPCA_sample2_NR.pdf
│   │       ├── cellAnnotUMAP_monaco_sample2_NR.pdf
│   │       ├── cellAnnotUMAP_Novershtern_sample2_NR.pdf
│   │       ├── cellAnnotVln_BP_encode_sample2_NR.pdf
│   │       ├── cellAnnotVln_dice_sample2_NR.pdf
│   │       ├── cellAnnotVln_HPCA_sample2_NR.pdf
│   │       ├── cellAnnotVln_monaco_sample2_NR.pdf
│   │       ├── cellAnnotVln_Novershtern_sample2_NR.pdf
│   │       ├── cellCycle_sample2_NR.pdf
│   │       ├── cellsRemovedVenn_sample2_NR.png
│   │       ├── cellsRemovedVenn_sample2_NR.png.2020-07-08_18-35-31.log
│   │       ├── clusterResolution_0.4_sample2_NR.pdf
│   │       ├── clusterResolution_0.6_sample2_NR.pdf
│   │       ├── clusterResolution_0.8_sample2_NR.pdf
│   │       ├── clusterResolution_1.0_sample2_NR.pdf
│   │       ├── clusterResolution_1.2_sample2_NR.pdf
│   │       ├── doublets_sample2_NR.pdf
│   │       ├── filterStats_sample2_NR.png
│   │       ├── mitoPct_postFilter_sample2_NR.pdf
│   │       ├── mitoPct_preFilter_sample2_NR.pdf
│   │       ├── nCount_postFilter_sample2_NR.pdf
│   │       ├── nCount_preFilter_sample2_NR.pdf
│   │       ├── nFeature_postFilter_sample2_NR.pdf
│   │       ├── nFeature_preFilter_sample2_NR.pdf
│   │       ├── primaryAnnotation_sample2_NR.pdf
│   │       ├── silhouetteResolution_0.4_sample2_NR.pdf
│   │       ├── silhouetteResolution_0.6_sample2_NR.pdf
│   │       ├── silhouetteResolution_0.8_sample2_NR.pdf
│   │       ├── silhouetteResolution_1.0_sample2_NR.pdf
│   │       └── silhouetteResolution_1.2_sample2_NR.pdf
│   └── sample2_R
│       └── images
│           ├── cellAnnotUMAP_BP_encode_sample2_R.pdf
│           ├── cellAnnotUMAP_dice_sample2_R.pdf
│           ├── cellAnnotUMAP_HPCA_sample2_R.pdf
│           ├── cellAnnotUMAP_monaco_sample2_R.pdf
│           ├── cellAnnotUMAP_Novershtern_sample2_R.pdf
│           ├── cellAnnotVln_BP_encode_sample2_R.pdf
│           ├── cellAnnotVln_dice_sample2_R.pdf
│           ├── cellAnnotVln_HPCA_sample2_R.pdf
│           ├── cellAnnotVln_monaco_sample2_R.pdf
│           ├── cellAnnotVln_Novershtern_sample2_R.pdf
│           ├── cellCycle_sample2_R.pdf
│           ├── cellsRemovedVenn_sample2_R.png
│           ├── cellsRemovedVenn_sample2_R.png.2020-07-08_18-01-42.log
│           ├── clusterResolution_0.4_sample2_R.pdf
│           ├── clusterResolution_0.6_sample2_R.pdf
│           ├── clusterResolution_0.8_sample2_R.pdf
│           ├── clusterResolution_1.0_sample2_R.pdf
│           ├── clusterResolution_1.2_sample2_R.pdf
│           ├── doublets_sample2_R.pdf
│           ├── filterStats_sample2_R.png
│           ├── mitoPct_postFilter_sample2_R.pdf
│           ├── mitoPct_preFilter_sample2_R.pdf
│           ├── nCount_postFilter_sample2_R.pdf
│           ├── nCount_preFilter_sample2_R.pdf
│           ├── nFeature_postFilter_sample2_R.pdf
│           ├── nFeature_preFilter_sample2_R.pdf
│           ├── primaryAnnotation_sample2_R.pdf
│           ├── silhouetteResolution_0.4_sample2_R.pdf
│           ├── silhouetteResolution_0.6_sample2_R.pdf
│           ├── silhouetteResolution_0.8_sample2_R.pdf
│           ├── silhouetteResolution_1.0_sample2_R.pdf
│           └── silhouetteResolution_1.2_sample2_R.pdf
├── Reports
│   ├── activatables.js
│   ├── cal.on.target.pl
│   ├── ccbr_pipeliner_git_commit_version.txt
│   ├── initialqc.stats
│   ├── makeasnake.log
│   ├── makeasnake.log.2020_07_08_16_42_34
│   ├── make.json.py
│   ├── ngser.html
│   ├── ngser.pl
│   ├── pipeliner.js
│   ├── reporter2.py
│   ├── run_qc.sh
│   ├── scrnaQC.dot
│   ├── scrnaQC.dot2
│   ├── scrnaQC.summary
│   ├── scrnaQC.svg
│   ├── snakemake.log
│   ├── snakemake.log.2020_07_08_16_29_14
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
├── Rplots.pdf
├── run.json
├── samples
├── Scripts
│   ├── ...
├── slurmfiles
│   ├── blank
│   ├── ...
├── Snakefile
└── submit_slurm.sh
