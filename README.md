
## Analysis Code for "Evolution of new cerebellar nuclei by excitatory progenitor diversification in the early rhombic lip"

Manjari M-G Anant, Eli Zuercher, Maggie Lowman, Caleb Shi, Dylan Z. Faltine-Gonzalez, Michael L. Piacentino, Jean Fan, Justus M. Kebschull

### Resources

- **bioRxiv preprint:** https://www.biorxiv.org/content/10.64898/2026.09.17.751883v2
- **Data Explorer Website:** https://mmganant.github.io/CNdev_website/
- **Data Repository:** https://zenodo.org/records/22100739

### Figures and Analysis Code

This repository contains the analysis and visualization code for single-cell transcriptomic, epigenomic, and BARseq3 spatial transcriptomic datasets used in this study.

```text
CNdev_analysis/
├── single-cell/
│   ├── Cb_URL.rmd
│   │   # Characterization of upper rhombic lip-derived cell populations
│   ├── Cb_excCN.rmd
│   │   # Identification and developmental analysis of excitatory CN cell types
│   ├── Cb_inhibitory.rmd
│   │   # Identification and developmental analysis of inhibitory CN cell types
│   ├── MousevsChickenDev.rmd
│   │   # Cross-species comparison of mouse and chicken CN development
│   ├── RL_cyclingprog.rmd
│   │   # Characterization and fate prediction of cycling rhombic lip progenitors
│   └── scATACseq_analysis.rmd
│       # Chromatin accessibility and transcription factor motif analyses
│
└── spatial-barseq3/
    ├── individual_tps/
    │   ├── E11.5/
    │   │   ├── raw_pipeline/
    │   │   │   # Raw BARseq3 image processing and transcript decoding
    │   │   ├── label_transfer.py
    │   │   │   # Cell type annotation using single-cell RNA-seq references
    │   │   └── cell_type_analysis.py
    │   │       # Spatial characterization of annotated cell types
    │   ├── E12.5/
    │   │   ├── raw_pipeline/
    │   │   ├── label_transfer.py
    │   │   └── cell_type_analysis.py
    │   └── ...
    │
    ├── excCN_allslices.ipynb
    │   # Spatial organization of excitatory CN cell types across sections
    │   # and developmental time points
    ├── excCN_barseq3corr_M-Lquant.ipynb
    │   # Spatial correlation and quantification of mediolateral segregation
    │   # of excitatory CN cell types
    ├── inhibitory_integration.ipynb
    │   # Spatial and temporal integration of inhibitory CN cell types
    ├── integrated_all_slices_all_tps.ipynb
    │   # Integration of BARseq3 datasets across sections and time points
    └── scrnaseq_spatial_correlations.ipynb
        # Correlation of gene expression profiles between single-cell
        # RNA-seq and BARseq3 datasets
```

Each developmental time point in `spatial-barseq3/individual_tps/` follows the same general analysis structure, including raw data processing, cell type annotation, and spatial analysis.
