# 科研绘图科学符号、双语层级与防重叠排版参考

本手册用于 Step 2 规划与 Step 3 组装生图 Prompt / SVG `<text>` 编辑指令时按需加载。

---

## 一、科学符号、单位与上下标保真铁律

1. **Unicode 优先**：生图模型与 SVG 渲染通常不解析原始 LaTeX 代码，必须先将常见 LaTeX 片段转写为规范 Unicode（`inspect_report.json` 的 `latex_to_unicode_hints` 已自动提示）：

| 常见原始/LaTeX 写法 | 规范 Unicode 目标 | 说明 |
| :--- | :--- | :--- |
| `\Delta`, `\alpha`, `\beta`, `\gamma` | `Δ`, `α`, `β`, `γ` | 希腊字母区分大小写，禁止写成拼音或普通字母 |
| `\mu`, `\um`, `\uM`, `ug/mL` | `µ`, `µM`, `µg/mL` | 微号优先 `µ`(U+00B5) 或 `μ`(U+03BC)，严禁丢失变 `uM` |
| `^{\circ}C`, `^\circ C`, `oC` | `℃` 或 `°C` | 禁止写为普通数字 `0C` 或字母 `C` |
| `CO_2`, `H_2O`, `Fe_2O_3` | `CO₂`, `H₂O`, `Fe₂O₃` | 化学式使用下标字符或 SVG `<tspan dy="0.3em" font-size="75%">` |
| `m^2`, `cm^{-2}`, `^{-1}` | `m²`, `cm⁻²`, `⁻¹` | 幂次使用上标字符，负号使用 `⁻` 或 `-`，严禁坍塌成 `cm2` |
| `\pm`, `\times`, `\leq`, `\geq`, `\Omega` | `±`, `×`, `≤`, `≥`, `Ω` | 统计误差与物理量单位严禁退化为 `+/-` 或 `x` |

2. **科学限定语 0% 删减**：严禁为压缩长度删去 `p < 0.05`、`n = 6`、`(25 ℃, 24 h)`、`vs. Control`、`wt%` 等实验/统计限定条件。

---

## 二、等效宽度比 `width_ratio` 与原子词元防劈裂规则

`figure_tool.py inspect` 对每个标签按字符视觉等效宽度预计算：
- **字符权重**：CJK/全角字符 `1.0`；ASCII 大写与宽科学符号 `0.72`；ASCII 小写/数字/半角标点 `0.55`；空格 `0.3`。
- **膨胀比**：`width_ratio = equiv_width_target / max(equiv_width_source, 1.0)`。
- **原子词元禁止劈裂（Atomic Token Lock）**：换行时严禁在以下组合中间断行：
  - 数值 + 单位：`15.2 mg/mL`、`25 ℃`、`85%`、`100 µM`
  - 统计与样本标记：`p < 0.05`、`n = 6`、`R² = 0.99`
  - 化学式与带连字符术语：`α-Fe₂O₃`、`CO₂`、`UV-Vis`

---

## 三、三阶布局降级阶梯与双语主副行层级

依据 `pre_budget[*].layout_tier` 执行确定性布局控制：

| 阶梯 `layout_tier` | 触发条件 | 排版与空间策略 |
| :--- | :--- | :--- |
| **`normal`** | `width_ratio <= 1.2` 且非双语长文 | 原位等宽替换，保持原锚点、对齐方式与字号，0 移位。 |
| **`wrap`** | `1.2 < width_ratio <= 2.2` 或短双语 | 严格按 `atomic_wrapped_text` 在原子词元边界断行；微缩字号至原字号 **85%–90%**，行距略收紧，避免压线或侵入相邻柱/曲线。 |
| **`callout_bilingual`** | `width_ratio > 2.2` 或长双语标签 | **双行主副层级**：第一行放置主语言（默认中文或题目指定主语种，100% 主字号），第二行放置副语言（约主行 **80% 字号**，同色系略降对比度或保持清晰）；若原位置拥挤，向邻近空白区外移并添加细引导线（callout leader line）指向原目标锚点。 |

### 多子图消歧原则
当同一张图存在多处相同源文本（如 Panel A 与 Panel B 均含 `"Control"`）时，必须结合 `panel`、`location_hint` 与 `occurrence_index` 在生图 Prompt 或 SVG `<text>` 节点坐标中显式锁定修改范围，防止漏改或错改。

---

## 四、跨平台 CJK 与科学符号安全字体栈

1. **SVG / 矢量渲染推荐字体栈**：
   - 双语/中文优先：`Noto Sans CJK SC, WenQuanYi Micro Hei, Source Han Sans SC, Microsoft YaHei, SimHei, DejaVu Sans, sans-serif`
   - 纯英文/数学符号优先：`DejaVu Sans, Arial, Helvetica, STIXGeneral, sans-serif`
2. **缺失中文字体防御**：若 `inspect_report.json` 中 `env.cjk_fonts` 为空，优先走生图模型通道 `G`；若只能回退矢量渲染或 `Pillow_fallback`，须在 `result.json` 中诚实标注 `status: "partial"` 与字体受限说明，禁止静默产出豆腐块（□）并谎报 `"success"`。
