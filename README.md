# NUC Thesis Format Skill

**Codex Skill：面向中北大学软件学院 2026 届毕业设计说明书与外文翻译材料的论文写作约束与 DOCX 格式自动初检工具。**

[![Codex Skill](https://img.shields.io/badge/Codex-Skill-1f232b?style=flat-square)](SKILL.md)
[![DOCX Auto-Check](https://img.shields.io/badge/Script-DOCX%20Auto--Check-059669?style=flat-square)](#docx-自动初检)
[![Target: NUC 2026 Thesis](https://img.shields.io/badge/Scope-NUC%202026%20Thesis%20%26%20Translation-3b82f6?style=flat-square)](#核心格式约束速查表)

> 本 Skill 将学校官方模板与格式规范转化为可执行写作约束（缺项保留 `【待补：字段名】`，绝不编造信息），不替代 Word/WPS 中的最终人工复核。权威指令见 [`SKILL.md`](SKILL.md) 与 [`references/format-rules.md`](references/format-rules.md)。

---

## 快速安装与调用

将仓库克隆到 Codex Skills 目录：

```powershell
git clone https://github.com/YOIMIYA66/nuc-thesis-format.git "$env:USERPROFILE\.codex\skills\nuc-thesis-format"
```

在 Codex 中直接调用：

```text
使用 nuc-thesis-format skill，帮我检查这份毕业设计说明书格式。
使用 nuc-thesis-format skill，按学校格式帮我写中文摘要和英文摘要。
使用 nuc-thesis-format skill，帮我把外文翻译材料整理成 Word。
```

---

## DOCX 自动初检

```powershell
# 检查毕业设计说明书
python "$env:USERPROFILE\.codex\skills\nuc-thesis-format\scripts\check_docx_format.py" --kind thesis path/to/thesis.docx

# 检查外文翻译材料
python "$env:USERPROFILE\.codex\skills\nuc-thesis-format\scripts\check_docx_format.py" --kind translation path/to/translation.docx
```

| 核检方式 | 覆盖范围 |
| :--- | :--- |
| **脚本自动初检**（[`check_docx_format.py`](scripts/check_docx_format.py)） | 页边距、页眉文本与起始位置、装订结构顺序、中英文摘要与关键词分隔符、参考文献数量与常见三级编号问题 |
| **需 Word / WPS 人工复核** | 官方模板最终视觉呈现、正文实际页数（≥ 30 页）、分页与自动目录、页码域渲染、三线表跨页续表、打印效果、维普重复率（≤ 30%）与 AIGC 率（≤ 50%） |

---

## 核心格式约束速查表

已按 [`assets/format-summary.png`](assets/format-summary.png)（《中北大学论文及外文翻译格式要求汇总》）逐项核对：

| 规范模块 | 核心要求 |
| :--- | :--- |
| **页面与页眉页脚** | 页边距上 `30 mm` / 下 `25 mm` / 左 `30 mm` / 右 `20 mm`，页脚下边距 `18 mm`；**从目录起**加页眉 `中北大学2026届毕业设计说明书`（小四黑体、单倍行距、下方单横线），封面与中英文摘要无页眉页码 |
| **装订顺序** | `1. 封面` → `2. 中文摘要` → `3. 英文摘要` → `4. 目录` → `5. 正文` → `6. 参考文献` → `7. 致谢`（按需插入符号表、附录或优秀摘要） |
| **正文与三级标题** | 正文小四宋体、`1.5` 倍行距、段前段后 `0` 行、不少于 `30` 页；一级小三黑体加粗（段前后 `0.5` 行、每章另起一页），二级小四黑体加粗，三级小四黑体不加粗 |
| **编号层级** | 章节仅用三级 `1` / `1.1` / `1.1.1`；三级以下使用 `（1）`、`①`，禁止 `一、二、三` 或 `1）` |
| **中英文摘要** | 中文题目小三黑体居中、`摘  要` 小四黑体居中、关键词 `3–5` 个用中文逗号隔开末尾无标点；英文采用 `Times New Roman`，关键词标识 `Keyword` 用英文逗号隔开末尾无标点 |
| **目录与页码** | 标题 `目   录`（四号黑体居中，中间空 3 格），从引言/绪论开始为第 1 章；目录页码右下角罗马数字（`第 Ⅰ 页  共 Ⅰ 页`），正文阿拉伯数字（`第 1 页  共 30 页`） |
| **图表、公式与文献** | 图题在下、表题在上，按章编号（`图1.1` / `表2.3` / `式(4.3)`，编号与题名空 1 格）；三线表跨页加 `续表X.X 表题`；参考文献 `≥ 20` 篇（含英文 `≥ 5` 篇），按引用顺序 `[1]` 标注 |
| **外文翻译材料** | 装订顺序为封面 → 英文原文 → 中文翻译（`≥ 3000` 字或 `≥ 4` 页）；独立外文翻译封面模板；页眉统一为 `英文文献及中文翻译`；除封面外右下角加页码（`第 1 页  共 4 页`） |

---

## 仓库结构与官方模板

<details>
<summary><strong>展开查看目录结构与内置官方模板清单</strong></summary>

```text
nuc-thesis-format/
├── SKILL.md                    # Codex 核心指令、强制验收项与禁止事项
├── agents/openai.yaml          # Skill 展示名称与默认提示
├── references/format-rules.md  # 完整逐条格式规则清单
├── scripts/check_docx_format.py# DOCX 自动化初检脚本
└── assets/
    ├── format-summary.png      # 中北大学论文及外文翻译格式汇总参考图
    └── official-templates/     # 9 份学校官方 .doc 模板（生成 Word 时优先复制为起点）
```

> 查重率（维普 ≤ 30%）与 AIGC 率（≤ 50%）要求以学院当年最新通知为准。

</details>
