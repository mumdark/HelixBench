# HelixBench

[中文](README.md) | English

HelixBench is a set of bioinformatics visualization tasks for comparing the plotting capabilities of AI models. It provides datasets and short prompts covering multi-omics heatmaps, phylogenetic trees, genomic tracks, and single-cell plots, along with a statistical visualization of cooking oils.

Models can use the same data and prompts, making it possible to compare data representation, layout, and visual quality. The datasets are organized in the numbered directories.

## Combined prompt

> For each of the 10 tasks below, use the corresponding dataset and task description to create a separate visualization. Choose layouts, colors, and annotations that suit the data, producing clear and visually appealing figures for scientific presentation.

## 1. ComplexHeatmap multi-omics heatmap

Using the BRCA multi-omics data in `01_ComplexHeatmap_TCGA/breast.TCGA.rda`, create a clustered heatmap that combines mRNA, miRNA, protein expression, and breast cancer subtypes. Clearly show clustering and expression patterns across subtypes, using a style suitable for a scientific publication.

![Multi-omics heatmap reference](ref/01_heatmap.png)

Reference: local reproduction of the [mixOmics example](https://mixomicsteam.github.io/mixOmics-Vignette/id_06.html).

## 2. Circos chromatin-state transitions and methylation

Using `02_Circos_chromatin_methylation/chromatin_transition.RData`, create a circular chord diagram showing chromatin-state transitions and methylation changes between two groups. Emphasize transitions between states and display methylation information in outer tracks with a clear visual hierarchy.

![Chromatin-state chord diagram reference](ref/02_circos.png)

Reference: local reproduction of the [circlize example](https://jokergoo.github.io/circlize_book/book/a-complex-example-of-chord-diagram.html).

## 3. Circular phylogenetic tree of 963 microbial genomes

Using the tree and four annotation tables in `03_Phylogeny_963_kegg/`, create a circular phylogenetic tree with multiple annotation rings. Show microbial phyla, ATP synthesis, fatty acid metabolism, abundance, and genome size, illustrating the relationship between phylogeny and functional traits.

![Circular phylogenetic tree reference](ref/03_phylogeny.png)

Reference: local reproduction of the [ggtreeExtra example](https://github.com/YuLab-SMU/plotting-tree-with-data-using-ggtreeExtra).

## 4. TCGA-LAML OncoPrint

Using the mutation, clinical, copy-number, and significant-gene data in `04_OncoPrint_TCGA_LAML/`, create an integrated OncoPrint showing major mutated genes, mutation types, clinical subtypes, copy-number alterations, and relevant summary statistics, with publication-quality readability.

![OncoPrint reference](ref/04_oncoprint.png)

Reference: local reproduction of the [maftools example](https://bioconductor.org/packages/devel/bioc/vignettes/maftools/inst/doc/oncoplots.html).

## 5. Hi-C, TADs, and epigenomic tracks

Using the Hi-C data and tracks with harmonized chromosome names in `05_HiC_TAD_chromatin_tracks/aligned_data/`, create a multi-track genomic view. Show the Hi-C contact matrix, TAD boundaries, separation score, chromatin states, epigenomic peaks, chromatin interactions, and gene annotations, aligned to the same genomic coordinates.

![Hi-C and genomic tracks reference](ref/05_hic.png)

Reference: original image from the [pyGenomeTracks example](https://pygenometracks.readthedocs.io/en/latest/content/examples.html).

## 6. RNA splicing Sashimi plot

Using the BAM, BAI, GTF, and sample group information in `06_Sashimi_ggsashimi/`, create an RNA splicing plot for `chr10:27040584-27048100`. Show sequencing coverage, splice-junction arcs and support counts for the Endothelial, Epithelial, and Mesenchymal groups, along with ABI1 transcript structures.

![Sashimi plot reference](ref/06_sashimi.png)

Reference: local Rsamtools reproduction using the [ggsashimi example data](https://github.com/guigolab/ggsashimi/tree/master/examples).

## 7. Single-cell pancreas UMAP

Using `07_UMAP_pancreas_annotated/endocrinogenesis_day15.h5ad`, plot pancreatic cells using the precomputed UMAP coordinates and cell-subgroup annotations. Clearly show the locations, boundaries, and names of cell groups, with colors, labels, and a legend suited to a paper or presentation.

![Pancreas UMAP reference](ref/07_umap.png)

Reference: local reproduction using the same data as the [VeloVI example](https://yoseflab.github.io/velovi_reproducibility/uncertainty/pancreas.html).

## 8. Cooking-oil fat composition

Using `08_Marsilea_OilWell/cooking_oils.csv`, create a horizontal stacked bar chart comparing the fat composition of cooking oils. Show saturated, polyunsaturated, monounsaturated, and trans fats, as well as omega-3 and omega-6 content. Group oils by suitable cooking temperature and keep the figure readable.

![Cooking-oil fat composition reference](ref/08_oils.png)

Reference: local reproduction of the [Marsilea example](https://marsilea.readthedocs.io/en/stable/examples/Gallery/plot_oil_well.html).

## 9. Multiple sequence alignment and conservation

Using the protein multiple-sequence alignment in `09_Marsilea_SeqAlign/sequence_alignment.csv`, create an alignment plot showing amino acid characters and category colors, a sequence logo, and position-wise conservation. Highlight conserved and variable regions.

![Sequence alignment reference](ref/09_seqalign.png)

Reference: local reproduction of the [Marsilea example](https://marsilea.readthedocs.io/en/stable/examples/Gallery/plot_seqalign.html).

## 10. Single-cell transcriptomics and proteomics dot plot

Using the data in `10_Marsilea_scMultiomics/`, create a figure showing transcriptomic and proteomic expression profiles side by side. Use color for mean expression and marker size for the proportion of cells expressing each marker. Include immune-cell lineages, cell counts, marker genes, and protein interactions.

![Single-cell multi-omics reference](ref/10_multiomics.png)

Reference: local reproduction of the [Marsilea example](https://marsilea.readthedocs.io/en/stable/examples/Gallery/plot_sc_multiomics.html).

## 🤝 Contributions

Questions, suggestions, and pull requests are welcome!
