# LaTeX 编译工作流

本文件定义了 AI 在本项目中执行 LaTeX 编译时的**标准流程**。
每次用户下达编译指令时，AI 必须严格按照以下步骤执行。

---

## 1. 编译指令识别

用户可能的说法：
- "编译一下" / "编一下" / "compile"
- "编译 G10-Fall"
- "重新编译" / "clean build"
- "检查编译错误"

AI 需要从上下文推断目标 tex 文件。若不明确，主动询问。

---

## 2. 编译执行

### 基本命令（推荐）

```bash
latexmk -xelatex -outdir=<输出目录> <main.tex 路径>
```

### 参数说明

| 参数 | 含义 | 何时使用 |
|------|------|---------|
| `-xelatex` | 使用 XeLaTeX 引擎 | **永远**（中文排版必须） |
| `-outdir=DIR` | 输出目录 | 每本书的 `out/` 目录 |
| `-interaction=nonstopmode` | 遇错误不停止 | 默认使用 |
| `-halt-on-error` | 遇致命错误立即停止 | 调试时使用 |
| `-g` | 强制重新编译（忽略缓存） | 用户说"重新编译"或清理构建时 |
| `-c` | 清理中间文件（保留 PDF） | 编译成功后 |

### 本项目编译路径约定

```bash
# 正式书籍
latexmk -xelatex -outdir=books/G10-Pre/out books/G10-Pre/main.tex

# 蓝本 scratch
latexmk -xelatex -outdir=scratch/out scratch/main.tex
```

---

## 3. 结果判定与处理

### 流程图

```
编译执行
   │
   ├── exit_code = 0
   │     ├── YES → 成功 → 清理中间文件 → 打开 PDF → 输出报告
   │     └── NO  → 有错误 → 解析 log → 分类 → 给建议 → 等用户确认
   │
   └── exit_code ≠ 0
         └── 有错误 → 解析 log → 分类 → 给建议 → 等用户确认
```

### 错误/警告分类

| 级别 | 关键词 | 处理方式 |
|------|--------|---------|
| 🔴 **Error**（致命） | `! LaTeX Error`、`Undefined control sequence`、`Emergency stop` | 必须修复，阻止编译产物生成 |
| 🟡 **Warning**（警告） | `LaTeX Warning`、`Overfull`、`Underfull` | 建议修复，但不阻塞 |
| 🔵 **Info**（提示） | `Output written`、宏包加载信息 | 忽略 |
| ⚪ **Known**（已知良性） | 下方"已知忽略列表"中的条目 | 标注即可，不修 |

### 已知忽略列表（项目固定，与 preamble.tex 设计绑定）

以下警告是 TeX Live 2026 + xeCJK + SimSun 组合的固有行为，**不修、不讨论、不阻塞**。
AI 在报告中用 ⚪ 标签标注即可。

| 警告文本 | 原因 | 为何不修 |
|---------|------|---------|
| `Package xeCJK Warning: Redefining CJKfamily \CJKrmdefault (SimSun)` | xeCJK 先于 SimSun 初始化默认字体 | 字体设置正确，只是 xeCJK 内部日志多打了一行 |
| `LaTeX Font Warning: Font shape TU/SimSun/m/it undefined` | SimSun 无原生斜体，靠 AutoFakeSlant 合成 | AutoFakeSlant 已生效，只是 fontspec 要通知一下 |
| `xdvipdfmx:warning: Object @page.1 already defined` | hyperref 与 geometry 同时设页面尺寸 | 无害，PDF 正常显示 |
| `Label(s) may have changed. Rerun` | latexmk 多轮编译已自动解决 | 正常流程的一部分 |

### 已解决的历史问题（不再发生，但记录备查）

| 问题 | 根因 | 修复 | 日期 |
|------|------|------|------|
| tabular 竖线在 exam 文档类中断裂 | `arydshln` 重写 tabular 竖线绘制机制，与 exam 类冲突 | 从 preamble 移除 `\usepackage{arydshln}` | 2026-11-30 |
| xeCJK Redefining CJKfamily 警告 | 字体设置顺序 | fontspec+xeCJK 提前到 ctex 之前，加 AutoFakeSlant | 2026-11-30 |
| tabular 竖线行间隙处断裂（原子/离子行之间） | **同一列单元格格式不一致**——有的是纯文字，有的是嵌套 tabular，exam + XeLaTeX 下竖线对齐偏差 | **保证同一列所有行使用相同格式**：要么全嵌套 tabular，要么全纯文字 | 2026-11-30 |
| `\section*{...}` 渲染成「编号 + *」 | preamble 中 `\renewcommand{\section}[1]{...}` 只有一个必选参数，把星号当成了标题内容 | 改为 `\renewcommand{\section}{\@ifstar{\oldsection*}{\lecturesection}}`（含 `\makeatletter`） | 2026-12-03 |
| 数学环境内嵌中文触发 `Missing character: U+0001` | 长公式中 `\dHat(\text{金属})` 与 `\rm IE_1`、`\EA_1` 混排，xeCJK 与 \rm 交互产生控制字符 | 公式内不用中文，改 `\dHat(\mathrm{M})`，中文解释移到公式下方的正文 | 2026-12-03 |

### tabular 编写规范（红线 + 根治方案）

> 这是项目级的写法约定，所有讲义表格**必须遵守**。
> 背景：exam 文档类重写了 tabular 的竖线绘制机制，传统 `|` 和 `\hline` 在嵌套 tabular + `\fillin` 组合下会导致竖线断裂。

**根治方案**：用 `array` 宏包的底层命令画边框：

```latex
% ❌ 禁止写法（exam 类下会断竖线）
\begin{tabular}{|c|c|l|}
\hline
...
\end{tabular}

% ✅ 必须写法（根治所有竖线断裂问题）
\usepackage{array}                     % 必须先加载
\begin{tabular}{!{\vrule width 0.6pt}c!{\vrule width 0.6pt}c!{\vrule width 0.6pt}l!{\vrule width 0.6pt}}
\noalign{\hrule height 0.6pt}          % 顶横线
内容行...
\noalign{\hrule height 0.6pt}          % 分隔横线
\noalign{\hrule height 0.6pt}          % 底横线
\end{tabular}
```

详细规则：
1. **列格式**：用 `!{\vrule width 0.6pt}` 在每列之间插入竖线，替代 `|`
2. **横线**：用 `\noalign{\hrule height 0.6pt}` 替代 `\hline`
3. **宽度统一**：竖线和横线建议都用 `0.6pt`，保持视觉一致
4. **array 宏包**：必须先加载，在 common/preamble.tex 中已全局加载
5. **同一列格式统一**：嵌套 tabular 写法一致（不再因为格式不同触发行高对齐偏差）
6. **多列表格**：每加一列，列格式多写一个 `!{\vrule width 0.6pt}`，如 `!{\vrule width 0.6pt}l!{\vrule width 0.6pt}c!{\vrule width 0.6pt}c!{\vrule width 0.6pt}l!{\vrule width 0.6pt}`

### 宏包黑白名单

| 宏包 | 状态 | 说明 |
|------|------|------|
| `arydshln` | ❌ **禁用** | 与 exam 类冲突，tabular 竖线断裂。如需虚线表格，用 `dashline` 环境或 TikZ 手绘 |
| `booktabs` | ⚠️ **可用但注意** | 只提供 `\toprule/\midrule/\bottomrule`，与传统 `\hline` 混用美观但不冲突 |

### log 解析方法

编译完成后，AI 从以下来源提取信息：
1. `latexmk` 命令的 stdout 尾部（通常包含错误摘要）
2. 如 stdout 不够，读取 `<outdir>/<name>.log`
3. 用正则匹配关键模式：
   - 错误：`! .*Error.*`、`Undefined control sequence`、`Missing $ inserted`
   - 警告：`LaTeX Warning:.*`、`Overfull \\hbox`、`Underfull \\hbox`

### 输出格式（给用户的报告）

```
📋 编译报告：<文件路径>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🔴 错误（2）
  [1] lecture01.tex:15 — Undefined control sequence \fillin
      建议：检查 preamble.tex 是否加载了 exam 宏包
  [2] images/fig1.png — File not found
      建议：将图片放到 images/ 目录下

🟡 警告（1）
  [1] lecture02.tex:88 — Overfull \hbox (12pt too wide)
      建议：考虑用 \small 缩小该段，或调整表格列宽

🔵 提示（忽略）
  Label(s) may have changed — 正常，下次编译会解决
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
编译结果：❌ 失败（有致命错误）
```

---

## 4. 修复流程

```
AI 给出建议
   │
   ├── 用户说 "修" / "改" / "fix" → AI 执行修复
   │
   ├── 用户说 "先不管" / "忽略" → 标记为已知问题，下次编译继续检查
   │
   └── 用户说 "试试改 XXX" → AI 按用户方案修改
```

**AI 在修复前必须先 Read 目标文件的最新内容，然后用 Edit 修改。**

### 常见错误速查（供 AI 快速定位）

| 错误信息 | 可能原因 | 修复方向 |
|---------|---------|---------|
| `Undefined control sequence \fillin` | 缺少 `exam` 文档类 | 检查 `\documentclass{exam}` |
| `Package mhchem Error` | mhchem 版本冲突 | 确保 `\usepackage[version=4]{mhchem}` |
| `! LaTeX Error: File ... not found` | 图片/tex 文件路径错 | 检查 `\graphicspath` 或 `\input` 路径 |
| `Overfull \hbox` | 内容超出版心 | 用 `\small`、调整表格、或 `\sloppy` |
| `Underfull \hbox` | 内容太稀疏 | 调整间距或容忍 |
| `XeTeX fontspec warning` | 字体找不到 | 检查系统是否有该字体，或换字体 |
| `Emergency stop` | 语法严重错误 | 查看出错行附近的括号/环境配对 |

---

## 5. 编译成功后：清理 + 打开

### 清理中间文件

```bash
# latexmk 自带清理（保留 PDF）
latexmk -c -outdir=<输出目录> <main.tex 路径>
```

或手动删除（等价效果）：

```bash
Remove-Item "out/*.aux","out/*.log","out/*.out","out/*.synctex.gz","out/*.fls","out/*.fdb_latexmk","out/*.run.xml","out/*.bbl","out/*.blg","out/*.bcf" -ErrorAction SilentlyContinue
```

**保留的文件**：
- ✅ `.pdf` — 最终产物
- ✅ `.dv` / `.xdv` — 如果有（XeLaTeX 中间产物，latexmk -c 会清理）

### 打开 PDF 预览

清理完成后，用系统默认 PDF 阅读器打开：

```bash
Start-Process "<PDF 完整路径>"
```

或用 OpenPreview 工具（如果是 HTTP 服务器预览）。

---

## 6. 完整示例

**用户输入**："编译 scratch 看看"

**AI 执行**：
```
1. latexmk -xelatex -outdir=scratch/out scratch/main.tex
   → exit_code = 0（成功）

2. latexmk -c -outdir=scratch/out scratch/main.tex
   → 清理中间文件

3. Start-Process "scratch/out/main.pdf"
   → 打开 PDF

4. 输出报告：
   ✅ 编译成功
   📄 scratch/out/main.pdf
   🧹 已清理 7 个中间文件
   👁 已打开预览
```

---

## 7. 禁止事项

| 禁止 | 原因 |
|------|------|
| 编译失败时跳过错误直接打开 PDF | 错误的 PDF 可能误导用户 |
| 不清理中间文件 | out/ 会堆满垃圾，影响 Git |
| 编译成功但不打开 PDF | 用户想看结果 |
| 在用户未确认的情况下修改 tex 文件 | 尊重用户的控制权 |
| 手动改 common/preamble.tex 的内容 | 全局影响，必须用户确认 |
