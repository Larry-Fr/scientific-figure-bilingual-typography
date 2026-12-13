---
name: scientific-figure-text-bilingual-layout
description: 科研绘图文字修正与中英双语排版 Skill。适用于根据错字修正表、科学符号/单位规范及中英双语对照表，调用生图模型或矢量/局部编辑更新科研图稿文字标签、防止长标签拥挤遮挡、保留非目标图形与科学限定语，并生成符合 output_contract 的 result.json 与 label_checks。触发词：文字修正、标签替换、中英双语排版、科学符号、科研绘图排版、figure text correction、bilingual label layout。
---

# 科研绘图｜文字修正与中英双语排版

## 硬约束（三段式）

- **01 交付要求**：严格按输入 `output_contract` 与 `FORMAT.md` 在 `/app/output/` 产出更新后图片（对应目标语言版本）、逐条 `label_checks` 与 `/app/output/result.json`（含 `case_id`、`status` 及核心字段，标量 `0`/`False` 不判空）。
- **02 事实边界（严禁越界）**：
  1. 仅按给定对照表修正文字与科学符号，**严禁自行翻译术语、严禁因提示词为中文而把要求英文（`en`）的图稿改译为中文**；
  2. **严禁删减任何科学限定语**（`p < 0.05`、`n = 6`、温度/浓度/对照条件）；
  3. **严禁在纯文本容器内编造“目视查看 PNG 检查重叠/效果”等假视觉操作**；
  4. 除目标标签外，保持原有曲线、图形、配色与指示线不变；**严禁把磁盘已有合法图片路径清空为 `null`/`[]`**。
- **03 异常处理与预算**：`audit` 返回 `1` 时仅针对 `[ERROR]` 定向修复，**上限 2 轮**；受阻或超限则按 `partial` / `needs_review` 诚实写明 `uncertainty` 落盘，总流程严控在 **≤ 32 次请求 / ≤ 630 秒**。

---

## 四步执行流水线

### Step 1：前置探底与工具路由（`inspect`）
运行探底命令（若脚本位于 `/skills/weekly-skill/scripts/figure_tool.py` 则使用该路径）：
```bash
python -B scripts/figure_tool.py inspect --input /input --work /app/work --output /app/output
```
读取 `/app/work/inspect_report.json`，获取 `case_id`、`target_language`、`output_contract`、`label_tasks`、`pre_budget`、`env` 与 `recommended_channel`。**合并自身上下文挂载的生图/修图 MCP 或内置 Tool**：若 `agent_tool_override_hint=true` 且上下文可用生图/修图工具，无条件升级为通道 `G`。

### Step 2：排版锁定与参考加载
读取 `FORMAT.md`（契约与路径规则）及 `references/typography-and-symbols.md`（科学符号与排版阶梯）。依据 `pre_budget` 锁定每个标签的 `atomic_wrapped_text`（禁止劈裂 `数值+单位`/`p<0.05`/化学式）、`latex_to_unicode_hints` 转写结果与 `layout_tier`（`normal` / `wrap` / `callout_bilingual`）。

### Step 3：四通道批处理更新与台账落盘
| 路由 | 触发条件 | 核心执行方式与降级出口 |
| :--- | :--- | :--- |
| **G（受控批处理生图）** | 有生图工具且输入为位图或题面强制生图 | 按图单批调用生图工具，Prompt 锁定语言、`atomic_wrapped_text`、`layout_directive` 及非目标区保真；失败重试 ≤ 1 次否则转 `P`/`D`。 |
| **V（矢量无损编辑）** | 可编辑 `.svg`（`svg_editable_text_count > 0`）且未强制位图生图 | 精准替换 `<text>`/`<tspan>`（用 `panel`/`occurrence_index` 消歧）并按 `pre_budget` 换行缩字号，用探测引擎导出目标图；转曲/无引擎可转 `G` 或留 `.svg` 标 `partial`。 |
| **P（Pillow 局部回退）** | 位图且完全无生图工具，但有 `PIL` 与匹配字体 | 局部采样底色遮罩重绘，在 `result.json` 声明 `renderer: "Pillow_fallback"`；缺字体转 `D`。 |
| **D（诚实降级）** | 无可用工具链、原图损坏或对照表冲突 | 不造假画空图；落盘完整 `label_checks`、`status: "needs_review"` 与 `uncertainty`。 |

完成图形生成后，按 `FORMAT.md` 第六节执行一轮 AI 科学语义自核，再写出 `/app/output/result.json`。

### Step 4：确定性硬审计与定向修复（`audit`）
```bash
python -B scripts/figure_tool.py audit --input /input --output /app/output --work /app/work
```
- 退出码 `0`：通过（允许 `[WARN]` 软提醒），直接交付。
- 退出码 `1`：仅针对 `[ERROR]` 定向修复（最多 **2 轮**）；2 轮后仍无法全清时保留磁盘已有合法图片路径并诚实标注 `partial` 或 `needs_review` 结束。
