# 常见问题

## 安装与依赖

**Q：`Rscript` 找不到？**
A：确认 R 已安装并加入 PATH；Windows 可用完整路径，或用 `--rscript` 指定。

**Q：装了 R 包仍提示缺失？**
A：可能装到了另一个 R。用 `--rscript "C:/Program Files/R/R-4.6.0/bin/Rscript.exe"`。

**Q：Bioconductor 包安装失败？**
A：先装 `BiocManager`，必要时升级 R；Windows 还需 Rtools。

**Q：conda 创建环境很慢？**
A：正常，Bioconductor 包较大；可配国内镜像。

## 运行与结果

**Q：脚本报 "fewer than 10 SNPs after QC"？**
A：放宽 `--maf` / `--missing`，或检查基因型与 SNP 信息表是否对应。

**Q：差异基因很多但富集为空？**
A：检查批次是否混杂；确认背景基因集用的是检测到的基因。

**Q：GWAS 的 QQ 图整体膨胀？**
A：群体结构未校正；加 PCA 协变量或换 MLM。

**Q：qPCR 和 RNA-seq 对不上？**
A：确认内参基因、样本配对与时间点；r 低不一定错，可能真实不一致。

**Q：图只有 PDF 没有 PNG/TIFF？**
A：旧版本脚本可能硬编码；当前默认 PDF/TIFF/PNG，必要时升级到最新版。

## 方案与确认

**Q：为什么必须先确认方案？**
A：避免跑了几小时才发现设计或图表方向不对；无重复等设计问题应提前暴露。

**Q：方案确认后改了数据怎么办？**
A：`approval.json` 记录方案哈希；改动后需重新生成并确认。

**Q：提示 "依赖未就绪"？**
A：看 `results/plan/deps/deps_report.md`，确认后 `--install --yes` 安装，再 `--execute`。

## 数据与许可

**Q：示例数据能用于发表吗？**
A：不能。它们是程序生成的演示数据，仅用于流程验证。

**Q：能商用吗？**
A：主体 MIT；第三方组件许可见 `third_party/NOTICE.md`，个别方法仅学术许可。

**Q：如何引用？**
A：见仓库 `CITATION.cff`。
