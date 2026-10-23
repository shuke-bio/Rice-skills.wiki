# 模块与脚本

**18 个分析模块 · 91 个 R/Python 脚本**（全部位于 `scripts/`）。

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
