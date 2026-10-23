# 反馈与贡献

## 反馈

- 优先开 [GitHub Issue](https://github.com/shuke-bio/Rice-skills/issues)（公开可检索，答案也能帮到别人）；
- 报错时请附：命令、完整报错、R/Python 版本、系统；
- 需求请说明：数据类型、设计、样本量、目标，便于判断能否落地。

## 贡献

1. Fork 仓库并新建分支；
2. 脚本遵循现有约定：`--demo` 自检、`run_info.txt` 记录参数、图默认 PDF/TIFF/PNG；
3. 新增方法请附：适用前提、失败模式、可复现的 demo；
4. 第三方代码/配色请确认许可，并在 `third_party/NOTICE.md` 溯源；
5. 提交 PR 前跑：

```bash
python scripts/plan/03_validate_cards.py
python scripts/plan/01_make_plan.py --demo
```

## 许可

- 主体：MIT；
- 第三方技能库/配色：见 `third_party/NOTICE.md`；
- 引用：`CITATION.cff`。
