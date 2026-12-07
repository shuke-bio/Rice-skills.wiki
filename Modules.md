# 模块与脚本

**18 个分析模块 · 137 个 R/Python 脚本 + 26 个 shell 封装**（全部位于 `scripts/`）。

| # | 模块 | 主要脚本 | 关键能力 |
|---|---|---|---|
| 1 | 转录组 | `transcriptomics/01–07` | QC → DESeq2/edgeR → GO/KEGG/GSEA → WGCNA → TF → 出版图 |
| 2 | 代谢组 | `metabolomics/01–07` | 预处理 → OPLS-DA/VIP → 通路 → 标志物 → 网络 |
| 3 | 多组学整合 | `integration/01–07` | MOFA → DIABLO → 联合通路 → 网络 → Circos → GRNBoost2 |
| 4 | 变异检测 | `variants/01–04` | BWA → GATK → VCF 过滤 → SnpEff |
| 5 | 群体遗传 | `popgen/01–07` | PCA/亲缘 → LD → Fst/π → ADMIXTURE → 系统树 → XP-EHH |
| 6 | GWAS | `gwas/01–11` | PLINK QC → GLM/MLM/FarmCPU（rMVP）或 GAPIT → 多位点/QEI/上位性 → 二分类 → 多亲本 → Meta |
| 7 | 泛基因组 | `pangenome/01–06` | 图构建 → SV/PAV → Pan-GWAS → 属级流程 → SINE |
| 8 | QTL/BSA | `qtl/01–05` | 连锁分析 → 共定位 → 区间 SNP → BSA 扫描 |
| 9 | 蛋白组 | `proteomics/01–05` | 预处理 → 差异蛋白 → UniProt 映射 → 结构域富集 |
| 10 | 表观组 | `epigenomics/01–02` | WGBS DMR；ATAC/ChIP 差异区域 |
| 11 | 表型/GS | `phenomics/01–08` | BLUP/遗传力 → GBLUP → AMMI/GGE → MeNet → 耐盐 RGB → 叶绿体计数 |
| 12 | 单细胞 | `single_cell/01` | Scanpy：QC → 聚类 → marker → PAGA |
| 13 | 空间组学 | `spatial/01` | Stereo-seq/Visium → 空间域 → Moran's I → 邻域 |
| 14 | 进化/调控 | `evolution/01–02`, `tf/` | KA/KS → miRNA 靶标 → motif-TF |
| 15 | 设计与实验 | `design/01–03` | sgRNA → qPCR/克隆引物 → qPCR 2^-ΔΔCt |
| 16 | 分析方案 | `plan/01–05` | 三档方案 → 数据体检 → 依赖体检 → 方案确认闸门 |
| 17 | 文献与写作 | `third_party/nature-skills` | 检索/下载/精读/润色/审稿回复/PPT |
| 18 | 绘图规范 | `utils/plot_theme.*`, `config/` | 共享调色板，PDF/TIFF/PNG 300 dpi |

## GWAS 模型对照

| 引擎 | 模型 | 默认 | 依赖 |
|---|---|---|---|
| `simple` | 逐 SNP OLS（GLM 家族，PCA 协变量） | — | 无 |
| `rmvp` | `GLM` / `MLM` / `FarmCPU` | FarmCPU | rMVP |
| `gapit` | `GLM` / `MLM` / `CMLM` / `SUPER` / `MLMM` / `FarmCPU` / `Blink` | MLM | GAPIT |

```bash
Rscript scripts/gwas/03_association.R ... --engine rmvp --model MLM
Rscript scripts/gwas/03_association.R ... --engine gapit --model CMLM
```

## 绘图

- 默认输出 **PDF / TIFF / PNG**，300 dpi；
- 共享调色板 `config/nature_palette.json`（12 色分类 / 5 色分组 / 7 色发散 / 6 色连续 + 语义色）；
- 另有 229 + 32 + 15 套离散配色与 133 套连续色图（`third_party/`）。

## v3.4–v3.12 新增脚本（节选）

| 模块 | 新增 |
|---|---|
| 转录组 | `00_fastq_counts.sh` · `08_tf_prioritize.py` · `09_dtu.py` · `10_ssgsea.R` · `11_batch_timecourse.R` |
| 代谢组 | `08_mgwas.R` · `09_annotate.py` · `10_sirius.sh` · `11_gemma_mgwas.sh` |
| GWAS/QTL | `06_twas.R`（--ld）· `07_mr.R`（--presso）· `08_finemap_susie.R` · `10_qtl_epistasis.R` · `11_bsa_ed_sl.py` · `12_fusion_weights.R` · `13_cim.R` · `12_kmer_gwas.py` · `13_burden_test.py` · `14_mtag.py` |
| 单细胞/空间 | `02_integration_annotation.py` · `03_cell_communication.py` · `04_scvi_cellchat.py` · `02_deconvolution.py` · `03_cell2location.py` |
| 基因组/表观 | `07_t2t_qc.sh` · `08_graph_genotype.sh` · `09_graph_visualize.sh` · `10_phg.sh` · `07_deepvariant.sh` · `08_phasing.sh` · `05_archr_signac.R` |
| 蛋白/表型 | `06_ptm_ppi.py` · `07_alphafold.py` · `09_dl_gs.py` · `10_temporal_gwas.py` · `11_multitrait_gs.R` |
| 设计/工程 | `05_base_prime_edit.py` · `06_edit_efficiency.py` · `export_workflow.py` · `benchmark_suite.py` · `hpc_submit.py` · `build_skill_import.py` |

## v3.13.0 新增

| 模块 | 新增 |
|---|---|
| GWAS | `15_kmeria.sh`（官方 KMERIA） |
| 单细胞 | `05_rsta_map.py`（RSTA marker 注释） |
| 泛基因组 | `11_wild_rice_pav.py`（野生/栽培 PAV）· `12_gratools.sh`（GraTools） |
| 表型/育种 | `12_impute_gs.py`（低密度填充基线） |

## v3.14.0 新增

| 模块 | 新增 |
|---|---|
| GWAS | `16_genobridge.sh`（GenoBridge） |
| QTL | `14_panvar.R`（panvaR） |
| 空间 | `04_cellart.py`（CellART） |
| 单细胞 | `06_rankmap.R`（RankMap） |
