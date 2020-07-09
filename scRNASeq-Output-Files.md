# Table of Contents
* [Input Files](#input-files)
    * [Initial input files](#initial-input-files)
    * [Input tab files](#input-tab-files)
* [Single Sample Quality Control](#single-sample-quality-control)
    * [Filtered sample outputs](#filtered-sample-outputs)
* [Multisample Outputs](#multisample-outputs)

## Input Files
### Initial input files
The initial input files are obtained from the raw data directory during the `Initialize Directory` step.

```
<WorkingDirectory>
│ 
│
├── ...
├── sample1_NR.h5 -> /data/CCBR_Pipeliner/testdata/scrnaseq/h5/sample1_NR.h5
├── sample1_R.h5 -> /data/CCBR_Pipeliner/testdata/scrnaseq/h5/sample1_R.h5
├── sample2_NR.h5 -> /data/CCBR_Pipeliner/testdata/scrnaseq/h5/sample2_NR.h5
├── sample2_R.h5 -> /data/CCBR_Pipeliner/testdata/scrnaseq/h5/sample2_R.h5
├── ...
```

### Input tab files
These are the tab-delimited files created by the user to indicate groups and contrasts.

```
<WorkingDirectory>
│ 
│
├── contrasts.tab
├── ...
├── groups.tab
├── ...
```

## Single Sample Quality Control

### Filtered Sample Outputs


```
├── filtered
│   ├── sample1_NR_doublets.rds
│   ├── sample1_NR.rds
│   ├── sample1_R_doublets.rds
│   ├── sample1_R.rds
│   ├── sample2_NR_doublets.rds
│   ├── sample2_NR.rds
│   ├── sample2_R_doublets.rds
│   └── sample2_R.rds
├── flags
│   ├── sample1_NR.txt
│   ├── sample1_R.txt
│   ├── sample2_NR.txt
│   └── sample2_R.txt
```

### Quality control reports

```
├── QC
│   ├── QC_Report_sample1_NR.html
│   ├── QC_Report_sample1_R.html
│   ├── QC_Report_sample2_NR.html
│   ├── QC_Report_sample2_R.html
│   ├── sample1_NR
│   │   └── images
│   │       ├── cellAnnotUMAP_BP_encode_sample1_NR.pdf
│   │       ├── ...
│   │       ├── cellAnnotVln_BP_encode_sample1_NR.pdf
│   │       ├── ...
│   │       ├── cellCycle_sample1_NR.pdf
│   │       ├── cellsRemovedVenn_sample1_NR.png
│   │       ├── ...
│   │       ├── clusterResolution_0.4_sample1_NR.pdf
│   │       ├── clusterResolution_0.6_sample1_NR.pdf
│   │       ├── ...
│   │       ├── doublets_sample1_NR.pdf
│   │       ├── filterStats_sample1_NR.png
│   │       ├── mitoPct_postFilter_sample1_NR.pdf
│   │       ├── mitoPct_preFilter_sample1_NR.pdf
│   │       ├── ...
│   │       ├── silhouetteResolution_0.4_sample1_NR.pdf
│   │       ├── ...
│   ├── sample1_R
│   │   └── images
│   │       ├── ...
│   ├── ...
```

## Multisample Outputs

```
├── integration
│   ├── merged
│   │   └── R-NR
│   │       └── R-NR.rds
│   └── seurat_batch_corrected
│       └── R-NR
│           └── R-NR.rds
```
## Differential Expression
Coming soon

## Miscellaneous Pipeliner Outputs


```
<WorkingDirectory>
│ 
│ 
├── cluster.json
├── ...
├── HPC_usage_table.txt
├── ...
├── logfiles
│   └── blank
├── pairs
├── pipeline_ctrl.sh
├── ...
├── Reports
│   ├── ...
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
