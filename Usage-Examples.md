# 常用指令示例

安装后直接对 agent 说即可；也可以手动跑命令。

## 转录组

```
用 demo 数据跑一遍水稻转录组差异表达，出火山图和富集图。
```
```bash
python scripts/transcriptomics/01_qc_filter.py --counts counts.csv --metadata meta.csv
Rscript scripts/transcriptomics/02_deseq2.R --counts ... --metadata ... --contrast salt_vs_control
```

## 代谢组

```
按 control 对 salt 做 OPLS-DA，给 VIP 前 20 的代谢物和 KEGG 通路。
```
```bash
python scripts/metabolomics/01_preprocess.py --abundance met.csv --metadata meta.csv
Rscript scripts/metabolomics/02_oplsda.R ...
```

## GWAS

```
300 份材料、株高、两个环境，先做 MLM，再做多位点 QTN。
```
```bash
Rscript scripts/gwas/03_association.R ... --engine rmvp --model MLM
Rscript scripts/gwas/09_multilocus_qtn.R ... --method multi_env
```

## QTL / BSA

```
双亲 RIL 群体的耐盐 QTL，先用置换检验定 LOD 阈值。
```
```bash
Rscript scripts/qtl/01_qtl_mapping.R ...
python scripts/qtl/05_bsa_scan.py ...
```

## 单细胞

```
4 个样本的 scRNA-seq，先 QC 和整合，再看细胞类型比例差异。
```
```bash
python scripts/single_cell/01_scanpy_pipeline.py --input sample.h5ad
```

## 设计与实验

```
给 demo_gene.fa 设计 CRISPR sgRNA 和 qPCR 引物，输出到 results/design/。
```
```bash
python scripts/design/01_sgrna_design.py ...
python scripts/design/02_primer_design.py ...
python scripts/design/03_qpcr_analysis.py --demo
```

## 方案与依赖

```
我这批数据该怎么分析？先把方案和图形方案给我看，我确认后再跑。
```
```bash
python scripts/plan/01_make_plan.py --input data.json --outdir results/plan
python scripts/plan/05_run_plan.py --plan results/plan/plan.json --tier standard
```

## 注意

- 示例数据为程序生成的演示数据，仅用于流程验证；
- 脚本输出图默认 PDF/TIFF/PNG（300 dpi）；
- 相对路径以仓库根目录为基准。
