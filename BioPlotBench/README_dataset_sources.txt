BIOINFORMATICS SINGLE-FIGURE VISUALIZATION DATASETS

01_ComplexHeatmap_TCGA
  Already normalized/filtered and matched: breast.TCGA$data.train$mrna,
  $mirna, $protein, $subtype (150 patients); load('breast.TCGA.rda').
  Source: https://github.com/mixOmics-org/mixOmics
  NOTE: This uses plot-ready BRCA multi-omics, rather than requiring GDC
  preprocessing for the previous CPTAC-GBM heatmap reference.

02_Circos_chromatin_methylation
  load('chromatin_transition.RData') -> mat, meth_mat_1, meth_mat_2.
  Source: https://jokergoo.github.io/circlize_book/book/a-complex-example-of-chord-diagram.html

03_Phylogeny_963_kegg
  Tree + four accompanying annotation tables are directly readable.
  tree: kegg.nwk; CSV: tippoint_attr, firstring_attr, secondring_attr,
  barplot_attr. This is the exact 963-genome example, NOT PhyloPhlAn folder.
  Source: https://github.com/YuLab-SMU/plotting-tree-with-data-using-ggtreeExtra
  Relevant script: Rmarkdown/supplementary_file.Rmd, section on KEGG.

04_OncoPrint_TCGA_LAML
  MAF + clinical + GISTIC CNV + MutSig already present.
  maftools::read.maf(...); see the official oncoplots vignette.
  Source: https://bioconductor.org/packages/devel/bioc/vignettes/maftools/inst/doc/oncoplots.html

05_HiC_TAD_chromatin_tracks
  Has .h5 and .cool Hi-C matrices, TAD BED, score track, chromatin-state,
  bigwig, and demo.ini preconfigured for chrX:3000000-3500000.
  Run from this directory with a compatible pyGenomeTracks installation:
    pyGenomeTracks --tracks demo.ini --region chrX:3000000-3500000 -o demo.png
  Source: https://github.com/deeptools/pyGenomeTracks
  NOTE: demo.ini contains both triangular and square Hi-C tracks; customize
  the configuration if you only want one triangular Hi-C representation.

06_Sashimi_ggsashimi
  Already aligned, small chr10 BAMs (plus .bai indices), GTF,
  input_bams.tsv, palette.txt and example_run.sh. Run from this directory
  with ggsashimi; no FASTQ alignment or junction discovery by user required.
  Source: https://github.com/guigolab/ggsashimi/tree/master/examples

07_UMAP_pancreas_annotated
  Precomputed X_umap embedding and obs['clusters'] / obs['clusters_coarse'];
  read directly using scanpy.read_h5ad('endocrinogenesis_day15.h5ad').
  Source: https://github.com/theislab/scvelo_notebooks

All files are author-provided or package-distributed sample files.
The downloading script is transport only and changes no values.
