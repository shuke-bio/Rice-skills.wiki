# Rice-skills Wiki

**开源的水稻核心组学 + 育种分析技能库** — 18 个分析模块、137 个 R/Python 脚本 + 26 个 shell 封装、541 个精选 agent 技能，MIT 许可。

- 仓库：[shuke-bio/Rice-skills](https://github.com/shuke-bio/Rice-skills)
- 最新版本：**v3.16.1**
- 适用：水稻研究者、育种团队、组学入门者；支持 WorkBuddy / DeepSeek Harness / Codex / Claude Code 等 agent


## 新增能力（v3.4–v3.12）

- **因果推断**：TWAS（支持 LD）、两样本 MR（+MR-PRESSO）、fine-mapping（SuSiE/ABF）、mGWAS、k-mer GWAS、rare-variant burden、QTL 上位性、FUSION 权重、CIM、MTAG 计划
- **单细胞/空间**：整合与注释、配体-受体通讯、scVI/CellChat、NNLS 反卷积、cell2location/COMMOT
- **基因组**：T2T QC、vg/PanGenie 图基因型、PHG、DeepVariant/定相、SV/CNV、iHS/CLR+Dsuite、Hi-C、scATAC
- **编辑设计**：碱基/先导编辑、编辑效率排序、全基因组脱靶
- **工程**：CI、基准套件、Nextflow/Snakemake 导出、HPC 提交、导入构建


## v3.13.0 文献驱动更新（2026-11）

- **KMERIA**：`gwas/15_kmeria.sh` 封装官方 k-mer GWAS（多倍体剂量、图定位）。
- **RSTA / RICE scGPT**：`single_cell/05_rsta_map.py` 用 119 细胞类型 marker 注释，另生成 scGPT 计划。
- **野生-栽培稻泛基因组**：`pangenome/11_wild_rice_pav.py` 比较 PAV/CNV 与组特异基因。
- **GraTools**：`pangenome/12_gratools.sh` 计算 core/dispensable 与亚种特异节点。
- **GS-Impute**：`phenomics/12_impute_gs.py` 提供 KNN 基线与外部填充计划。


## v3.14.0 新增（2026-11）

- **GenoBridge**：`gwas/16_genobridge.sh`，预测力门控 GWAS（Apache-2.0，Linux）。
- **panvaR**：`qtl/14_panvar.R`，GWAS 峰区 fine-mapping 与候选基因可视化（预印本，GPL-3.0）。
- **CellART**：`spatial/04_cellart.py`，Xenium 细胞分割 + 类型注释（MIT，GPU）。
- **RankMap**：`single_cell/06_rankmap.R`，秩特征 + 弹性网参考映射（GPL-3.0）。


## v3.15.0 期刊绘图更新（2026-12）

- 期刊规格：`NG`/`NC`（89/183 mm，5–7 pt）、`PBJ`/`NP`/`JIPB`/`TPJ`/`PCE`（80/169 mm，8 pt）、`PC`/`PP`（88/180 mm，8 pt）。
- `config/plot_presets.json`：8 套色板 + 11 类图型配色。
- `scripts/utils/palette_picker.py`：HTML 预览、弹窗逐色选择、参考图提取配色。
- R 端 `source(plot_theme.R)` 后自动应用期刊主题；Python 端 `setup_nature_style()` 支持 style/plot_type。
- 说明：主题解决尺寸/字体/线宽/配色底线；多面板、统计标注、图注仍需按数据调整。


## v3.15.1 配色目录接入（2026-12）

- `config/palette_catalog.json`：276 套分类色板（colors 229 / ltc 32 / ggpubfigs 15）+ 133 张连续色图。
- `palette_picker.py --list` 显示数量；`--preset <catalog-key>` 直接选用。
- R/Python 主题支持目录键；`RICE_PLOT_PRESET` / `RICE_PLOT_STYLE` 设置一次即可全局生效。
- 8 套内置色板是默认精选，276 套是可选库，不会自动随机使用。


## v3.15.2 600 dpi（2026-12）

- 默认 PDF/TIFF/PNG 输出从 300 dpi 提升到 600 dpi。
- R `ggsave` PNG 路径显式传 dpi；脚本内硬编码 300 已全部改为 600。
- 默认仍无需额外指令，所有分析脚本跑完自动出图。


## v3.16.0 新手一键安装（2026-12）

- 无 R/Python/conda：`install/bootstrap.sh`（macOS/Linux）或 `install/bootstrap.ps1`（Windows）。
- 私有 Miniforge 运行时，无需管理员，不改永久 PATH；自动创建 `rice-skills` 环境。
- `--check` 只检测；默认下载前确认；分析脚本不会静默安装。


## v3.16.1 复用现有 R/Python（2026-12）

- `bootstrap.sh --use-system` / `bootstrap.ps1 -UseSystem`：已有 R >= 4.3 + Python >= 3.10 时复用，不装 Miniforge。
- 创建 `.rice-venv`，用 `install/install_r_deps.R` 补 R 包。
- 默认仍有 conda 用 conda；没有则装私有 Miniforge，避免误改系统环境。

## 快速开始

```bash
# 方式 A：skills CLI
npx skills add shuke-bio/Rice-skills --skill rice-skills --yes --copy

# 方式 B：git clone
git clone https://github.com/shuke-bio/Rice-skills.git
cd Rice-skills
conda env create -f environment.yml && conda activate rice-skills

# 方式 C：把仓库链接发给你的 agent，说“安装 rice 技能”
```

装好后先跑一个自检：

```bash
Rscript scripts/gwas/09_multilocus_qtn.R --demo
python scripts/design/03_qpcr_analysis.py --demo
```

## 工作流（推荐）

1. **说需求**：告诉我数据类型、设计、样本量、目标；
2. **出方案**：生成分析步骤 + 图形方案（PDF/TIFF/PNG，300 dpi）；
3. **你确认**：确认后写入 `approval.json`；
4. **体检依赖**：缺 R/Python 包会先列清单，经你同意再安装；
5. **执行**：先 `--demo` 验证环境，再上真实数据。

详见 [[Decision-Layer]]。

## 导航

- [[Installation]] — 三种安装方式、Windows 环境、依赖体检
- [[Modules]] — 18 个模块与脚本清单
- [[Decision-Layer]] — 分析/图形方案确认、依赖闸门
- [[Usage-Examples]] — 常用指令示例
- [[FAQ]] — 常见问题
- [[Contributing]] — 反馈与贡献

## 引用与许可

**DOI（概念，所有版本通用）**：[10.5281/zenodo.23586529](https://doi.org/10.5281/zenodo.23586529)

- 代码：MIT（见仓库 `LICENSE`）
- 第三方技能与配色：许可见 `third_party/NOTICE.md`
- 引用格式见 `CITATION.cff`
- 示例数据为程序生成的演示数据，仅用于流程验证，不作生物学结论
