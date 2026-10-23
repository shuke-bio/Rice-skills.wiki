# 安装

## 三条路线

| 路线 | 适用 | 操作 |
|---|---|---|
| A. skills CLI | Codex / Claude Code / OpenClaw | `npx skills add shuke-bio/Rice-skills --skill rice-skills --yes --copy` |
| B. Git 克隆 | 需要改代码、跑脚本 | `git clone https://github.com/shuke-bio/Rice-skills.git` |
| C. 代理 / ZIP | WorkBuddy、DeepSeek Harness | 把仓库链接发给 agent，说“安装 rice 技能”；或下载 ZIP 解压到技能目录 |

## 运行环境

| 组件 | 版本 | 说明 |
|---|---|---|
| R | ≥ 4.3（实测 4.6） | 全部 `*.R` 脚本 |
| Python | ≥ 3.10（实测 3.14） | 全部 `*.py` 脚本 |
| conda | 最新 | 推荐 miniforge，一键装依赖 |
| 磁盘 | ≥ 8 GB | Bioconductor 包较大 |

```bash
conda env create -f environment.yml
conda activate rice-skills
python scripts/plan/02_check_data.py --demo
```

## WorkBuddy（Windows）

1. 从 workbuddy.cn 下载 Windows 版，安装并登录；
2. 把 `Rice-skills` 文件夹放入技能目录，或在对话中说“从 github.com/shuke-bio/Rice-skills 安装 rice 技能”；
3. 安装 R 4.4+ 与 Python 3.11+（勾选加入 PATH），再按上面创建 conda 环境；
4. 验证：`Rscript scripts/gwas/03_association.R ... --engine simple`。

## DeepSeek Harness（dsh）

1. 安装 Node.js 22.19+（或 24 LTS），终端运行 `npx @deepseek-ai/dsh web`；
2. 浏览器打开 `http://127.0.0.1:3080`；
3. 在 platform.deepseek.com 创建 API Key，设置 → Models 粘贴；
4. 选择工作区，安装本仓库为技能；
5. 注意：Key 存在 `~/.dsh/.credentials.yaml`，不要提交。

## 依赖体检与安装

```bash
# 只检测，不安装
python scripts/plan/04_check_deps.py --plan results/plan/plan.json --tier minimal

# 你同意后才安装，并自动复检
python scripts/plan/04_check_deps.py --plan results/plan/plan.json --tier minimal --install --yes
```

系统工具（PLINK / BLAST / TRF / Snakemake 等）不会被自动安装，只给安装指引。

## 常见安装问题

- **R 包编译失败**：安装 Rtools 并重启终端；
- **Bioconductor 包版本不匹配**：升级 `BiocManager`；
- **公司网络无法访问 CRAN/Bioc**：配置镜像或离线安装；
- **装了包仍提示缺失**：用 `--python` / `--rscript` 指定实际解释器。
