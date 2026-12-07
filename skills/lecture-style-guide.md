# 讲义风格总览

本文件整合自既有讲义（16 讲、约 5000 行）和 samples 初稿，是所有讲义必须遵守的**行文风格**和**编排规则**。

---

## 一、文件骨架（讲义文件的开头和结尾）

```latex
\newpage

% \settitle{高一秋季提高课第X讲：标题}

\settitle{标题}

\setcounter{section}{0}
```

- 第一行就是 `\newpage`，**无** `\chapter`。
- 注释行保留（写作备忘），下一行是生效的 `\settitle`，**只写纯标题**（讲次由 `\settitle` 内部计数器自动生成）。
- `\setcounter{section}{0}` 单独成段。
- 文件末尾**不加** `\end{document}`，也不加 `\newpage` 收尾。

### 讲义尾部结构（2026-12-05 修订）

每讲末尾固定四块，标题与内容的归属如下：

| 块 | 标题写在哪 | 内容写在哪 |
|---|---|---|
| 本讲小结 | `\section*{本讲小结：…}` 留在讲义 | 讲义文件内 |
| 课后作业 | `\section*{课后作业}` 留在讲义（正文暂时置空） | `exercises/lectureNN_ex.tex`，整块用 `\iffalse … \fi` 停用 |
| 课后作业答案 | `exercises/answers/lectureNN_ans.tex` 内 | 同一文件，整体包在 `\ifprintanswers … \fi` |
| 附录：本讲术语表 | `appendix/lectureNN_app.tex` 内 | 同一文件，开头自带 `\newpage` |

讲义文件末尾只写：

```latex
\section*{课后作业}

% 旧版作业与答案已移至 exercises/，暂时置空，待习题重新编排
\input{exercises/lectureNN_ex}

\input{exercises/answers/lectureNN_ans}

\input{appendix/lectureNN_app}
```

- 答案开关使用 exam 类的原生 `\printanswers`：在 `main.tex` 的 `\begin{document}` 之后加一行即显示答案，默认不写。**注意**它同时会显示正文中所有 `\fillin` 的答案（用户已确认接受）。

---

## 二、讲标题系统（\settitle）

`\settitle{纯标题}` 会自动生成：
- 中文讲次计数器（`高一秋季提高课第\chinese{lecturecounter}讲：标题`）
- 写入自定义 `lec` 目录（讲目录）
- PDF 书签
- `\chaptermark` 用于页眉

**传参不要带讲次**，例如：
```latex
\settitle{物质的构成、分类与转化}          ← ✅
\settitle{第一讲：物质的构成、分类与转化}   ← ❌
```

---

## 三、章节层级判定

| 层级 | 判定条件 | 示例 |
|------|----------|------|
| `\section` | 一个完整知识块 | `物质的构成`、`物质的分类`、`分散系和胶体` |
| `\subsection` | 知识块内**≥3 个并列**小专题 | `酸`、`碱`、`氧化物`；`物质的分散系`、`Fe(OH)3胶体的制备`、`胶体的性质` |
| `\textbf{[小标题]}` | 段落级标签 | `[氯气的物理性质]`、`[实验现象]`、`[制备原理]` |
| `\section*` / `\subsection*` | 不进目录的内容 | `课后作业`、`课后作业答案` |

铁律：**不建 subsubsection**（全库 0 处），更细层次一律用 `\textbf{[小标题]}`。

---

## 四、段落小标题写法

```latex
\textbf{[氯气的物理性质]}
\textbf{[考法一：特定组分相同的物质]}
\textbf{[概念辨析]}
\textbf{[制备原理]}
\textbf{[易错辨析]}
\textbf{[小结]}
```

- 半角方括号包裹，方括号**外**不加标点，方括号**后**紧跟正文或空行。
- 不加粗点号、不加编号（`一、` 只在 `\subsection*` 层出现）。

**禁用的小标题类型（用户明确否决）**：
- `\textbf{[一句话关系]}`、`\textbf{[记忆提示]}`、`\textbf{[口诀]}` 等"抒情式总结/励志收尾"一律不写（2026-12-03 起）
- 讲义以知识点、例题、作业收束即可，不要在术语表或小结后追加任何总结性口号

**术语表标题固定写法**：`\section*{附录：本讲术语表}`——**不加**「（Glossary）」或任何英文副标题。

---

## 五、例题块（mdframed）

### 标准形态

```latex
\begin{mdframed}
\textbf{[例1]} 完成下列计算：

（1）1 mol $\ce{H2SO4}$溶于水，可以解离出 \fillin[][2cm] mol \ce{H+}。

（2）1 mol $\ce{N2}$含有 \fillin[][2cm] mol N原子。

\end{mdframed}
```

铁律：
- **裸** `\begin{mdframed}`，**不带任何可选参数**。全库 211 处，无一处写 `[frametitle=...]`。
- `\textbf{[例N]}` 与题干正文**同一行**。
- 例题块内不写「解」，不写答案。
- 题干末尾用**全角冒号**：`完成下列计算：`。
- 题干与第一小问之间：空行（段间距）。

### 紧跟小标题的收紧

```latex
\vspace{-3mm}

\begin{mdframed}
\textbf{[例2]} 次磷酸$\ce{H3PO2}$是一种精细化工产品……
```

### 块内多题（不加分隔线）

```latex
\begin{mdframed}

\textbf{[例3]} 判断下列说法是否正确：

（1）可用半透膜除去淀粉溶液中混有的NaCl。

（2）"纳米铜"是一种颗粒直径为纳米级的铜材料，属于胶体。

\vspace{1mm}

\noindent\textbf{[例4]} 某课外活动小组进行$\ce{Fe(OH)3}$胶体的制备实验……

（1）将饱和$\ce{FeCl3}$溶液分别滴入下列物质中，能形成胶体的是 \fillin[][2cm]。

A. 冷水\quad B. 沸水\quad C. NaOH浓溶液 \quad D. NaCl浓溶液

\end{mdframed}
```

第二道题起用 `\noindent\textbf{[例N]}` 取消首行缩进。

---

## 六、itemize 分点

```latex
\begin{itemize}
\setlength{\itemsep}{-3pt}
\item 强酸与弱酸：HCl，$\ce{HNO3}$，$\ce{H2SO4}$，\fillin[][6cm]，并称\textbf{高中化学六大强酸}。
\item 含氧酸与无氧酸：酸根离子含氧的酸有$\ce{H2SO4}$，$\ce{HClO}$等。
\item \textbf{判断一种酸是几元酸}：（1）判断"可给出的"$\ce{H+}$的个数；（2）根据酸和足量 \fillin[强碱][2cm] 反应得到的盐判断。
\end{itemize}
```

铁律：
- **必写** `\setlength{\itemsep}{-3pt}` 紧跟 `\begin{itemize}`。
- 每条末尾用**全角句号**「。」。
- 条内嵌编号用全角括号 `（1）（2）（3）`，**不嵌套第二层 itemize**。
- `itemize` 前后视上下文加 `\vspace{-2mm}` 或 `\vspace{-3mm}`。

---

## 七、tasks 选项环境

```latex
\vspace{-2mm}
\begin{tasks}[label={\Alph*.}, after-item-skip=-1pt](4) 
    \task \textcircled{1}\textcircled{3}\textcircled{5}
    \task \textcircled{2}\textcircled{3}\textcircled{5}
    \task \textcircled{2}\textcircled{4}\textcircled{5}
    \task \textcircled{2}\textcircled{3}\textcircled{6}
\end{tasks}
\vspace{-5mm}
```

| 项 | 规范 |
|---|---|
| 参数 | 原样写 `[label={\Alph*.}, after-item-skip=-1pt](N)` |
| 列数 | 短选项（≤6 字）用 `(4)`；中等用 `(2)`；长句/带公式用 `(1)` |
| 前后距 | 前 `\vspace{-2mm}`，后 `\vspace{-5mm}` |
| 选项末尾 | 不加标点 |

---

## 八、\fillin 挖空

### 语法

```latex
\fillin[][2cm]          % 留空，下划线 2cm
\fillin[强碱][2cm]      % 带答案显示"强碱"
\fillin[][16cm]         % 整句作答
```

**两对方括号都不能省**。只写 `\fillin[2cm]` 会把 `2cm` 当答案。

### 宽度对照

| 宽度 | 用于 |
|---|---|
| `1cm` | 单字/单符号/单选 |
| `2cm` | **默认**，名词、化学式、短数值 |
| `3cm` | 短短语、3–5 字结论 |
| `4cm` | 一句话、一条性质 |
| `6cm` | 化学方程式、电离方程式 |
| `8cm` | 长方程式、现象描述 |

选择原则：**按答案字数估，2cm ≈ 2 个汉字/1 个化学式**。

### 带答案的占比

全库约 15% 的 `\fillin` 带答案。填答案的情形：
1. 教师已讲过、后续复用的定义
2. 极基础、不需学生想的概念
3. 用来引出下文的过渡性答案
4. 例题中作为「给定条件」出现的量

**不要为了"答案完整"把空全填上。**

---

## 九、表格（根治写法：vrule + hrule）

**背景**：exam 文档类重写了 tabular 的竖线绘制机制，传统 `|` 和 `\hline` 在嵌套 tabular + `\fillin` 组合下会导致竖线断裂。必须用 array 宏包的底层命令绕过。

### 根治写法

```latex
\usepackage{array}                     % 已在 common/preamble.tex 全局加载

\vspace{-3mm}

\begin{center}
\renewcommand{\arraystretch}{1.3}
\begin{tabular}{!{\vrule width 0.6pt}c!{\vrule width 0.6pt}c!{\vrule width 0.6pt}l!{\vrule width 0.6pt}}
\noalign{\hrule height 0.6pt}
\textbf{名称} & \textbf{含义} & \textbf{典型物质} \\
\noalign{\hrule height 0.6pt}
分子          & \begin{tabular}[c]{@{}l@{}}...\end{tabular} & \begin{tabular}[c]{@{}l@{}}...\end{tabular} \\
\noalign{\hrule height 0.6pt}
原子          & \begin{tabular}[c]{@{}l@{}}...\end{tabular} & \begin{tabular}[c]{@{}l@{}}...\end{tabular} \\
\noalign{\hrule height 0.6pt}
离子          & \begin{tabular}[c]{@{}l@{}}...\end{tabular} & \begin{tabular}[c]{@{}l@{}}...\end{tabular} \\
\noalign{\hrule height 0.6pt}
\end{tabular}
\end{center}
```

### 核心规则

| 传统写法（❌ 会断） | 根治写法（✅ 必通） |
|---|---|
| `|c|c|l|` | `!{\vrule width 0.6pt}c!{\vrule width 0.6pt}c!{\vrule width 0.6pt}l!{\vrule width 0.6pt}` |
| `\hline` | `\noalign{\hrule height 0.6pt}` |

### 多列表格示例（4 列）

```latex
\begin{tabular}{!{\vrule width 0.6pt}p{0.19\textwidth}!{\vrule width 0.6pt}p{0.26\textwidth}!{\vrule width 0.6pt}p{0.19\textwidth}!{\vrule width 0.6pt}p{0.26\textwidth}!{\vrule width 0.6pt}}
```

### 同一列格式必须统一

嵌套 tabular 和纯文字**不能混写**在同一列的不同行中，否则 exam + XeLaTeX 下竖线对齐偏差会导致断裂。

### 带递变规律的数据表：按变量拆成两张（2026-12-05）

范本见第一讲「晶格能」：**固定一个变量、只变另一个变量**，每张表前用一句无标注的引导句点明变的是什么，表内数据按该变量排列。

- 晶格能：先「固定离子电荷、改变离子半径时，晶格能的变化如下表」，再「半径相近、改变离子电荷时……」。
- 第一电子亲合能：先「同一周期从左到右，核电荷增大……依次变负」，再「同一族自上而下……（O、F 反常）」——第二张表横向按周期排，O/F 的反常一眼可见。
- 水合焓：先「固定离子电荷、改变离子半径」，再「同一周期内半径相近、改变离子电荷」。

禁止把两个变量混在同一张表里，也不要让规律写在表上方却与表内行列无法对应。

---

## 十、图片

```latex
\begin{center}
    \vspace{-2mm}
    \includegraphics[width=0.65\textwidth]{lecture01_fig2.jpg}
    \vspace{-7mm}
\end{center}
```

- 必带 `center` 环境。
- 文件名固定 `lectureNN_figXX.png`（两位数讲次 + `fig` + 两位数序号）。
- `width` 常用 0.23–0.9，流程图/装置图 0.4–0.75。
- 前后 `\vspace` 按图周围空白调整。

### 图片文件管理

| 项 | 规则 |
|---|---|
| 存放目录 | `books/A2-Level/images/`（`graphicspath` 已含该目录，引用时只写文件名，不写路径） |
| 命名 | `lectureNN_figXX.png`，`NN` 为两位讲次，`XX` 为该讲内从 `01` 起的两位序号 |
| 编号 | 每讲独立从 `01` 开始，按正文出现顺序递增，不跳号、不跨讲复用；新增前先查该讲已有最大序号 |
| 格式 | PNG；示意图长边不低于 1000 px，保证打印清晰 |
| 原始文件 | 不保留原始文件名与副本，统一改名后删除来源文件 |
| 引用示例 | `\includegraphics[width=0.50\textwidth]{lecture02_fig01.png}` |

### 环绕图

```latex
\begin{window}[0,r,{\includegraphics[width=0.18\textwidth]{lecture01_fig7.png}},{}]
\indent 丁达尔效应：检验胶体，将盛有$\ce{Fe(OH)3}$胶体的烧杯置于暗处……
\end{window}
```

`window[0,r,{图},{}]`：首参 0、图为 `r`（右侧）/`l`（左侧）；环境内每段开头 `\indent`。

---

## 十一、间距规范（2026-12-03 修订：不再一味用负间距）

原则：**负 `\vspace` 只用于「同类元素之间」**（图与图、题目内部小问、itemize 与紧跟的正文）。凡是**换了语义层级**的地方（正文→小标题、小标题→表格、表格→正文）一律留正间距，宁可略松，不可挤成一坨。

| 场景 | 用法 |
|---|---|
| 正文段落 → `\textbf{[标签]}` 小标题 | **不加** `\vspace`（禁止负值，靠 LaTeX 段距） |
| `\textbf{[标签]}` → 表格 / 图片 / TikZ | `\vspace{1mm}`（正） |
| 表格 / 图片 → 后续正文或下一个标签 | `\vspace{-1mm}` ~ `\vspace{1mm}` |
| 段落 → itemize | `\vspace{-2mm}` |
| itemize → 后续正文 | `\vspace{-2mm}` ~ `\vspace{-3mm}` |
| 例题 mdframed 内部小问之间 | `\vspace{1mm}`（正） |
| 例题 mdframed → 下一段正文 | `\vspace{-1mm}` 或不加 |
| 需学生长答 | `\vspace{1.5cm}` / `\vspace{2.5cm}`（正） |

**禁止**：
- 正文或标签行之前使用 `\vspace{-2mm}` 及更负的值（这是 2026-12-03 用户指出的过窄问题根源）
- `\vspace*`、`\smallskip`、`\medskip`、`\bigskip`

**自检方法**：写完一讲后，逐页检查「标签紧贴上文」「表格紧贴标签」两类位置；表格前后至少各留 1mm 肉眼可见的空白。

**分页规则（红线）**：
- **节与节之间禁止换页**：不许在 `\section{...}` 前写 `\newpage`，正文自然流动
- 仅三处允许 `\newpage`：本讲开始的第一行、`exercises/answers/lectureNN_ans.tex` 开头（答案前）、`appendix/lectureNN_app.tex` 开头（术语表前）
- `\section*{本讲小结}` **不另起页**，紧接上文；`\section*{课后作业}` 也不另起页，用 `\vspace{6mm}` 与小结拉开距离（避免出现只有小结的半空白页）

**公式上下间距（2026-12-05 修订：视觉居中，间隙约为 11pt）**：
- 全局统一在 `common/preamble.tex` 用 `\AtBeginDocument` 设定，**正文里一律不再手写** `\vspace` 调公式间距：

```latex
\AtBeginDocument{%
  \setlength{\abovedisplayskip}{-3.8pt plus 1pt minus 1pt}%
  \setlength{\belowdisplayskip}{8.3pt plus 1pt minus 1pt}%
  \setlength{\abovedisplayshortskip}{-3.8pt plus 1pt}%
  \setlength{\belowdisplayshortskip}{8.3pt plus 1pt minus 1pt}%
}
```

- **为什么上下取值不同**：`$$...$$` 的上下 glue 名义对称，但视觉留白并不对称——上方比设定值天然多约 14.5pt（前一行汉字的下伸 + 公式盒上沿），下方只多约 2.5pt。上下取同一数值时公式必然「靠下」；取上方 −3.8pt、下方 8.3pt，实测上下间隙各约 11pt，既居中又紧凑。
- 校验方法：300 dpi 渲染后用行墨迹直方图量空白带高度，上下两带应相差不超过 1pt。

**已知可接受瑕疵（用户 2026-12-03 明确接受，不必强行修复）**：取消节间换页后，个别位置会出现「小标题留在页末、其后的表格/插图被推到下一页」。教学讲义中属常见现象，**不要**用 `minipage`、`samepage` 或 `\nopagebreak` 去强行绑住（`\nopagebreak` 对 `center + tabular` 实测无效）。

---

## 十二、化学代码约定

### 化学式（100% 用 \ce{}）

```latex
$\ce{H2SO4}$              % 不用 $H_2SO_4$
$\ce{SO4^{2-}}$           % 硫酸根
$\ce{NH3}\cdot\ce{H2O}$   % 一水合氨
$\ce{_{\rm A}^{\rm Z}X}$  % 原子符号
```

### 气体/沉淀（空格 + ^ / v）

```latex
$\ce{N2 ^}$      % 上箭头
$\ce{CaCO3 v}$   % 下箭头
```

### 条件箭头（\eq / \eqt）

```latex
$\ce{2Na + Cl2 \eq{点燃} 2NaCl}$
$\ce{2NaHCO3 \eq{\Heat} Na2CO3 + CO2 ^ + H2O}$
$\ce{N2 + 3H2 \eqt{催化剂}{高温高压} 2NH3}$
```

`\eq{\Heat}` = 等号上标 △（加热）

### 行桥（chemmacros）

```latex
$$
    \chemsetup[redox]{explicit-sign = true}
    \chemsetup[redox]{roman=false}
    \ce{\OX{r1,Zn} + \OX{o1,H}2SO4 = \OX{o2,Zn}SO4 + \OX{r2,H}2 ^}
    \redox(r1,o2)[black,-stealth]{\small 升价，失电子，被氧化，作还原剂}
    \redox(o1,r2)[black,-stealth][-1]{\small 降价，得电子，被还原，作氧化剂}
$$
```

详细片段见 `chem-snippets.md`。

---

## 十三、文字符号习惯

| 用途 | 写法 | 反例 |
|---|---|---|
| 选择题作答位 | `（\quad）` | `(  )`、`(\quad)` |
| 带圈序号 | `\textcircled{1}` | ① |
| 括号 | 正文全角「（）」 | 中文里用 `()` |
| 引号 | "分子""原子" 弯引号 | "分子" |
| 数字与单位 | `22.4 L`、`0.5 mol` | `22.4L` |
| 摄氏度 | `0℃`、`34.5 ℃` | `0°C` |
| 强调 | `\textbf{关键词}：` | `{\bf }` |
| 化学式 | `\ce{H2SO4}` | `$H_2SO_4$` |
| 选项分隔 | `A. 冷水\quad B. 沸水` | `A、冷水；B、沸水` |
| 公式 | `$$...$$` | `\[ \]`、`equation` |

---

## 十四、宏包黑/白名单

| 宏包 | 状态 | 备注 |
|------|------|------|
| **arydshln** | ❌ 禁用 | 与 exam 类 + tabular + \fillin 组合导致竖线断裂 |
| **picinpar** | ❌ 禁用 | `window` 环境在 XeLaTeX + exam 类下触发 Missing character（U+0000~U+001F），渲染 BMP 像素数据当字符。用 `minipage` 两栏替代 |
| **booktabs** | ✅ 可用 | 但传统 `\hline` 不受影响，vrule 方案也能与它共存 |
| **exam** | ✅ 核心 | 提供 \fillin、questions、\question |
| **ctex + xeCJK + fontspec** | ✅ 核心 | 中文支持 |
| **mhchem** | ✅ 核心 | \ce{} 化学式 |
| **chemmacros** | ✅ 常用 | \OX、\redox 线桥 |
| **chemfig** | ✅ 预留 | 有机结构式 |
| **extarrows** | ✅ 常用 | \eq、\eqt、\Heat 自定义命令依赖 |
| **tasks** | ✅ 核心 | 选项环境 |
| **mdframed** | ✅ 核心 | 例题块 |
| **tikz** | ✅ 常用 | 绘图 |

---

### 环绕图写法（替代 picinpar window）

picinpar 的 `window` 环境有 bug，必须用 `minipage` 两栏布局替代：

```latex
\noindent
\begin{minipage}{0.78\textwidth}
这里是正文内容，可以有多段、可以有 \fillin。
\end{minipage}\hfill
\begin{minipage}{0.18\textwidth}
    \includegraphics[width=\textwidth]{lectureNN_figX.png}
\end{minipage}
```

**要点**：
- 左栏 0.78 + 右栏 0.18 = 0.96，留 0.04 间距给 `\hfill`
- `\noindent` 取消首行缩进
- 图片用 `width=\textwidth` 自适应右栏宽度
- **禁止** 跨页（minipage 不能分页，长内容请拆分）

---

## 十五、交付前自检清单

- [ ] 首行 `\newpage`，`\settitle{纯标题}`（不含讲次），`\setcounter{section}{0}`
- [ ] 例题块为裸 `\begin{mdframed}`，无参数、无 frame
- [ ] `\textbf{[例N]}` / `\textbf{[练N]}` 与题干同行
- [ ] 每个 `itemize` 都有 `\setlength{\itemsep}{-3pt}`
- [ ] `tasks` 参数原样，长选项用 `(1)`
- [ ] `\fillin` 均为 `\fillin[答案或空][宽度]` 双括号
- [ ] 表格用 vrule + hrule 根治写法（非 |c| + \hline）
- [ ] 同一列单元格格式统一（不混嵌套 tabular 和纯文字）
- [ ] 化学式 100% 用 `\ce{}`，气体/沉淀用 `^`/`v`
- [ ] 图片文件名为 `lectureNN_figX`
- [ ] 无 `arydshln` / `picinpar` 宏包
- [ ] 无 `\end{document}`、无重复定义 common/preamble 已有宏
- [ ] 图片文件名与扩展名匹配（实际 PNG 不能标 .jpg）
- [ ] 环绕图用 `minipage` 两栏，**禁止** `picinpar` 的 `window` 环境
- [ ] subsection/s 标题中的化学式用 `\texorpdfstring{$\ce{...}$}{纯文本}` 避免 hyperref 警告
