# 螺旋测试 HelixBench

中文 | [English](README.en.md)

螺旋测试 HelixBench 是一组用于比较 AI 模型绘图能力的生物信息可视化任务。项目提供数据和简短提示词，涵盖多组学热图、系统发育树、基因组轨道和单细胞图，也包含食用油成分图这样的统计可视化任务。

不同模型使用相同数据和提示词作图，可以从数据表达、布局和视觉效果等方面比较结果。各任务数据位于对应的编号目录。

## 汇总提示词

```text
请按照下方 GitHub 仓库 README 中的 10 个任务提示词，使用各任务对应的数据，逐一完成可视化。
GitHub 仓库：https://github.com/mumdark/HelixBench
```

## 1. ComplexHeatmap 多组学热图

使用 `01_ComplexHeatmap_TCGA/breast.TCGA.rda` 中的 BRCA 多组学数据，绘制一张多组学聚类热图。将 mRNA、miRNA、蛋白组和乳腺癌亚型信息整合在同一张图中，清晰展示不同亚型的分群与表达模式，整体风格适合科研论文展示。

![mixOmics 官方示例的本地复现](ref/01_heatmap.png)

参考：mixOmics 官方示例的本地复现（[来源](https://mixomicsteam.github.io/mixOmics-Vignette/id_06.html)）。

## 2. Circos 染色质状态转换与甲基化

使用 `02_Circos_chromatin_methylation/chromatin_transition.RData` 中的数据，绘制一张展示两组样本间染色质状态转换及甲基化变化的环形弦图。重点表现不同染色质状态之间的转换关系，并在外圈呈现相应的甲基化信息，使图形具有清晰的层次感。

![circlize 官方示例的本地复现](ref/02_circos.png)

参考：circlize 官方示例的本地复现（[来源](https://jokergoo.github.io/circlize_book/book/a-complex-example-of-chord-diagram.html)）。

## 3. 963 个微生物基因组圆形系统发育树

使用 `03_Phylogeny_963_kegg/` 中的系统发育树和四张注释表，绘制一张带多层环形注释的圆形系统发育树。展示微生物的门分类、ATP 合成功能、脂肪酸代谢功能、丰度信息和基因组长度，让图形能够体现系统发育关系与功能特征之间的联系。

![ggtreeExtra 示例的本地复现](ref/03_phylogeny.png)

参考：ggtreeExtra 示例的本地复现（[来源](https://github.com/YuLab-SMU/plotting-tree-with-data-using-ggtreeExtra)）。

## 4. TCGA-LAML OncoPrint

使用 `04_OncoPrint_TCGA_LAML/` 中的 TCGA-LAML 突变、临床、拷贝数和显著基因数据，绘制一张综合性的 OncoPrint 突变景观图。图中应展示主要突变基因、突变类型、患者临床分型、拷贝数改变和相关统计信息，整体应具有论文级别的可读性。

![maftools 官方示例的本地复现](ref/04_oncoprint.png)

参考：maftools 官方示例的本地复现（[来源](https://bioconductor.org/packages/devel/bioc/vignettes/maftools/inst/doc/oncoplots.html)）。

## 5. Hi-C、TAD 与表观组轨道

使用 `05_HiC_TAD_chromatin_tracks/aligned_data/` 中已经统一染色体命名的 Hi-C 数据和轨道文件，绘制一张 Hi-C 多轨道基因组浏览图。展示指定区域的 Hi-C 接触矩阵、TAD 边界、分离评分、染色质状态、表观组峰、染色质互作和基因注释，并确保所有轨道在同一基因组坐标轴上对齐。

![pyGenomeTracks 官方示例原图](ref/05_hic.png)

参考：pyGenomeTracks 官方示例原图（[来源](https://pygenometracks.readthedocs.io/en/latest/content/examples.html)）。

## 6. RNA 剪接 Sashimi 图

使用 `06_Sashimi_ggsashimi/` 中的 BAM、BAI、GTF 和样本分组信息，绘制目标区域 `chr10:27040584-27048100` 的 RNA 剪接可视化图。展示 Endothelial、Epithelial 和 Mesenchymal 三组样本的测序覆盖度、剪接 junction 弧线、junction 支持数以及 ABI1 的转录本结构。

![ggsashimi 同源数据的 Rsamtools 本地复现](ref/06_sashimi.png)

参考：ggsashimi 同源数据的 Rsamtools 本地复现（[来源](https://github.com/guigolab/ggsashimi/tree/master/examples)）。

## 7. 单细胞 Pancreas UMAP

使用 `07_UMAP_pancreas_annotated/endocrinogenesis_day15.h5ad` 中的数据，绘制一张胰腺细胞 UMAP 图。使用预先计算好的 UMAP 坐标和细胞亚群注释，清晰展示各个细胞群的位置、边界和名称，并优化配色、标签和图例布局，使其适合论文或报告展示。

![VeloVI 示例的同源数据本地复现](ref/07_umap.png)

参考：VeloVI 示例的同源数据本地复现（[来源](https://yoseflab.github.io/velovi_reproducibility/uncertainty/pancreas.html)）。

## 8. 食用油脂肪组成横向堆叠条形图

使用 `08_Marsilea_OilWell/cooking_oils.csv` 中的数据，绘制一张比较不同食用油脂肪组成的横向堆叠条形图。展示饱和脂肪、多不饱和脂肪、单不饱和脂肪、反式脂肪和 Omega-3/Omega-6 含量，并按照适合的烹饪温度分组，使图形兼具信息密度和可读性。

![Marsilea 官方示例的本地复现](ref/08_oils.png)

参考：Marsilea 官方示例的本地复现（[来源](https://marsilea.readthedocs.io/en/stable/examples/Gallery/plot_oil_well.html)）。

## 9. 多重序列比对与保守性图

使用 `09_Marsilea_SeqAlign/sequence_alignment.csv` 中的蛋白质多重序列比对数据，绘制一张序列比对图。展示氨基酸字符及其类别配色、每个位点的 sequence logo 和保守性信息，清晰突出局部保守与变异区域。

![Marsilea 官方示例的本地复现](ref/09_seqalign.png)

参考：Marsilea 官方示例的本地复现（[来源](https://marsilea.readthedocs.io/en/stable/examples/Gallery/plot_seqalign.html)）。

## 10. 单细胞转录组与蛋白组联合气泡图

使用 `10_Marsilea_scMultiomics/` 中的单细胞多组学数据，绘制一张并排展示转录组和蛋白组表达特征的联合气泡图。使用颜色表示平均表达量、点大小表示细胞群中的表达比例，并呈现免疫细胞谱系、细胞数量、标记基因及蛋白互作关系。

![Marsilea 官方示例的本地复现](ref/10_multiomics.png)

参考：Marsilea 官方示例的本地复现（[来源](https://marsilea.readthedocs.io/en/stable/examples/Gallery/plot_sc_multiomics.html)）。

## 🤝 Contributions / 贡献

欢迎提出问题、建议和提交 Pull Request！

