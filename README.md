# 郑州大学第二期 · 第 02 题｜科研数据图表生成与编辑 Skill

对应赛题：**科研数据图表生成与编辑 Skill**，题目 ID `challenge-1bd90d8a`（郑州大学分站赛 p2）。

本仓库提交的是**可被 Agent 实际加载的 Skill**，不是预制的正式案例答案。平台固定案例、对照实验与评分由组织方运行与生成，本仓库不包含、也不声称包含官方案例输出、隐藏测试或对照结果。

## 作品入口

- **`SKILL.md`** —— Skill 入口，含合法 YAML frontmatter（`name`、`description`），说明触发条件、运行时契约、方法流程、自查命令与已知限制。
- `scripts/chart_tool.py` —— 构建、导出、源数据复核、图元数值反查、版本校验、单元格更新的主工具。
- `scripts/validate_mapping.py` —— 校验 `mapping.json`（源单元格↔图元双向索引、单位、域名、几何期望值）。
- `scripts/validate_artifacts.py` —— 校验最终 SVG/PNG/PDF 产物与导出记录。
- `references/method.md` —— 冻结数据结构与双向追溯方法说明。
- `references/chart-patterns.md` —— 图型选择与面板组合判据。
- `references/style_presets.json` —— 样式预设（仅起点，任务要求优先）。
- `tests/test_chart_tool.py` —— 合成示例自测套件。

## 评测环境中的使用方式

平台把本 Skill 安装到 `/skills/weekly-skill`，入口为 `/app/submission/SKILL.md`；原始输入在 `/input`，工作目录 `/app/work`，成果目录 `/app/output`。直接按 `SKILL.md` 的「Runtime contract」与「Usage and method」顺序执行即可。

本地自测（Python 3.10+，仅标准库，无需联网或安装依赖）：

```bash
python -m unittest discover -s tests -v
python scripts/chart_tool.py --help
```

## 依赖与边界

- 校验器、构建器、源数据复核与更新器仅依赖 **Python 3.10+ 标准库**。
- PNG/PDF 导出需要环境中真实存在可用的渲染后端（CairoSVG / VlConvert / rsvg-convert / Inkscape）；未发现时命令非零退出、保留 SVG 与日志，且**不生成占位预览**。Skill 不执行网络请求、不安装包。
- 内置构建器是单面板、单 x / 单 y 标度的基线工具，不是统计包或通用图表编辑器；复杂多面板、箱线/小提琴统计、自动 OCR 数字化、期刊级字体/CMYK 认证均属明确的已知限制。
- 校验器只能发现结构、引用与容器层面的问题，不能证明科学正确性；源数据比对与渲染页人工检查仍为必需步骤。

## 主题与依据

- 赛题说明：<https://play.bohrium.com/challenge/challenge-1bd90d8a/guide>
- 分站页面：<https://play.bohrium.com/station/zzu/p2>
