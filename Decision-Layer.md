# 决策层：先方案，后执行

> 硬性规则：**用户未确认「分析步骤 + 图形方案」前，不执行任何分析脚本。**

## 1. 生成方案

```bash
python scripts/plan/01_make_plan.py --input data.json --outdir results/plan
```

输入 10 个字段：

```json
{
  "assay": "bulk_rna",
  "goal": "differential_expression",
  "design": "treatment_control",
  "n_per_group": 3,
  "replicates": true,
  "factors": ["treatment"],
  "batch": false,
  "reference": "IRGSP-1.0",
  "phenotype": "none",
  "environments": 1
}
```

输出三档：**最小可行 / 标准 / 进阶**，每档包含：

- 分析步骤（映射到真实脚本）；
- 预期产出；
- **图形方案**（图名、类型、85/170 mm、300 dpi、PDF/TIFF/PNG、生成脚本）；
- 风险与边界、方法依据（仅 A1–A3 白名单期刊）。

另会给出**阻断项**，例如：

- 每组 n=1 或没有重复 → 不能做推断统计，P 值不可解释；
- 批次与分组完全混杂 → 效应不可分离；
- GWAS 未校正群体结构 → 假阳性。

## 2. 展示并确认

```bash
# 只打印确认单，不执行
python scripts/plan/05_run_plan.py --plan results/plan/plan.json --tier minimal

# 用户确认后
python scripts/plan/05_run_plan.py --plan results/plan/plan.json --tier minimal --approve
```

`approval.json` 记录方案哈希 + 档位；方案被修改或档位不一致时拒绝执行。

## 3. 依赖体检

```bash
python scripts/plan/04_check_deps.py --plan results/plan/plan.json --tier minimal
```

默认只检测；`--install --yes` 才安装，装完复检。系统工具不自动安装。

## 4. 执行

```bash
python scripts/plan/05_run_plan.py --plan results/plan/plan.json --tier minimal --execute
```

- 无 `approval.json` → 拒绝；
- 有阻断项 → 拒绝；
- 依赖缺失 → 停止并指向 `deps_report.md`；
- 只运行支持 `--demo` 的脚本，其余跳过并提示需真实参数。

## 5. 数据体检

```bash
python scripts/plan/02_check_data.py --matrix counts.csv --metadata meta.csv
```

检查：缺失率、文库大小、零方差、PCA 离群、分组样本量、批次×分组混杂、多组学重叠。

## 场景卡

`docs/decision/` 下有 10 张中文场景卡与 10 张英文版（`en/`）：

转录组、GWAS、多组学、单细胞/空间、代谢组、QTL/BSA、GS、泛基因组、表观组、蛋白组。
