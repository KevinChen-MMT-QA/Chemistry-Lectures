# Chemistry Lecture — 高中化学讲义项目

基于 LaTeX 的高中化学完整讲义体系，覆盖高中全阶段 + 高考总复习 + A-Level 化学。
使用 Git + GitHub 维护源代码。

## 项目结构

```
chemistry-lecture/
│
├── README.md                     ← 本文件
├── .gitignore                    ← 忽略 LaTeX 编译产物、临时文件
│
├── common/                       ← 全局共享资源
│   ├── preamble.tex                 所有书共用的 LaTeX 宏包配置 + 自定义命令（只读，修改需确认）
│   └── images/                      跨书共用的图片素材（如元素周期表矢量图）
│
├── skills/                       ← AI 协作规则库（AI 在撰写讲义前必须先读）
│   ├── project-rules.md             项目规范（红线、目录约定、编译命令、Git 约定）
│   ├── latex-writing-guide.md       LaTeX 化学撰写指南（mhchem / chemfig / 自定义命令速查）
│   ├── templates/                   新建讲义时复制的模板
│   │   ├── main.template.tex            每本书的 main.tex 骨架
│   │   ├── cover.template.tex           封面模板
│   │   └── lecture.template.tex         每讲讲义骨架
│   └── chemistry-knowledge/          化学知识库（知识卡片，AI 撰写时查阅）
│       ├── inorganic.md                 无机化学
│       ├── organic.md                   有机化学
│       ├── reaction-principle.md        化学反应原理
│       ├── experiment.md                化学实验
│       └── calculation.md               化学计算
│
├── scratch/                      ← 蓝本 / 试验性文件（非正式讲义）
│   ├── README.md                     说明
│   ├── main.tex                      项目搭建前的旧版 main（参考用）
│   ├── lecture01.tex                 旧版讲义初稿
│   └── out/                          编译产物
│
├── textbooks/                    ← 教材 / 试题原始资料（PDF、扫描件，.gitignore 忽略，仅本地）
│
└── books/                        ← 12 本正式讲义（按 G 年级体系 + 国际课程命名）
```

### 12 本书目录

| 目录 | 含义 | 适用阶段 | 书名 |
|------|------|---------|------|
| `G10-Pre` | G10 前置衔接 | 新高一暑假 | 新高一暑假化学衔接讲义 |
| `G10-Fall` | G10 上学期 | 高一上 | 高一化学必修一讲义（上学期） |
| `G10-Winter` | G10 寒假 | 高一寒假 | 高一化学寒假提升讲义 |
| `G10-Spring` | G10 下学期 | 高一下 | 高一化学必修二讲义（下学期） |
| `G11-Pre` | G11 前置衔接 | 高二暑假 | 高二暑假化学衔接讲义 |
| `G11-Fall` | G11 上学期 | 高二上 | 高二化学选修模块讲义（上学期） |
| `G11-Winter` | G11 寒假 | 高二寒假 | 高二化学寒假提升讲义 |
| `G11-Spring` | G11 下学期 | 高一下 | 高二化学选修模块讲义（下学期） |
| `G12-Review1` | G12 一轮复习 | 高三 | 高三化学一轮总复习讲义 |
| `G12-Review2` | G12 二轮复习 | 高三 | 高三化学二轮总复习讲义 |
| `A-Level` | A-Level 课程 | 国际 | A-Level Chemistry 讲义 |
| `A2-Level` | A2 阶段（A-Level 第二年） | 国际 | A2 Chemistry 讲义 |

> G10 = 高一 / G11 = 高二 / G12 = 高三，与国际课程年级体系对齐。
> `G10-Pre` 表示 G10 正式开始前的暑期衔接阶段。

---

## 每本书内部结构（总分模式）

以 G10-Fall 为例：

```
books/G10-Fall/
│
├── main.tex                  ← 总入口（薄壳，只做配置 + \input）
├── cover.tex                 ← 封面
│
├── lectures/                 ← 各讲讲义正文
│   ├── lecture01.tex
│   ├── lecture02.tex
│   └── ...
│
├── images/                   ← 本书专属图片
│
├── exercises/                ← 习题册（预留）
├── appendix/                 ← 附录（公式表、答案等）
│
└── out/                      ← 编译输出（.gitignore 忽略）
```

### main.tex 骨架（实际文件已生成）

```latex
\documentclass{exam}

% 引入全局 preamble
\input{../../common/preamble.tex}

% 本书专属配置
\newcommand{\insertsubject}{《高一化学必修一讲义（上学期）》}
\newcommand{\bookauthor}{kevin0591chen}
\graphicspath{{images/}{../../common/images/}}

\begin{document}

\input{cover}
\printlecturetoc

\input{lectures/lecture01}
\input{lectures/lecture02}
% ...

\appendix
\input{appendix/formulas}
\input{appendix/answers}

\end{document}
```

### 核心设计原则

| 原则 | 说明 |
|------|------|
| **薄壳 main.tex** | main.tex 只做引入和配置，所有正文写在 lectures/ 下 |
| **全局 preamble** | 宏包配置集中在 `common/preamble.tex`，修改一处所有书生效 |
| **自动编号** | `\settitle{讲标题}` 自动加入讲目录并编号，不需要手动写"第X讲" |
| **图片隔离** | 本书图片放 `images/`，跨书共用放 `common/images/` |

---

## 编译命令

在项目根目录执行（推荐）：

```bash
# 编译单本书
latexmk -xelatex -outdir=books/G10-Fall/out books/G10-Fall/main.tex

# 强制重新编译
latexmk -xelatex -g -outdir=books/G10-Fall/out books/G10-Fall/main.tex

# 清理中间文件
latexmk -c -outdir=books/G10-Fall/out books/G10-Fall/main.tex
```

TeX Live 2026 已安装于 `C:\texlive\2026`。若终端提示找不到 `xelatex` / `latexmk` / `biber`，请重启终端或 IDE 使 PATH 生效（可执行文件在 `C:\texlive\2026\bin\windows`）。

> **注意**：各书 `main.tex` 用 `\input{../../common/preamble.tex}` 引用全局导言区，TeX 以**当前工作目录**为基准解析该相对路径。因此上面的命令必须在**书目录内**执行（或自行给 `latexmk` 加 `-cd` 参数），直接在项目根目录执行会报 `File '../../common/preamble.tex' not found`。

---

## 关于大变更

以下操作 **必须先与用户确认再执行**：

- 新增 / 删除书目录
- 修改 `common/preamble.tex`（全局宏包或命令）
- 调整目录结构
- 新增 / 删除顶层目录

---

## 变更记录

- **2026-12-08**：搭建本地 TeX Live 2026 环境；`common/preamble.tex` 加两处兼容补丁（解除 exam 与 fancyhdr 的 `\lhead` 等六个页眉页脚命令冲突、tocloft 与 subfigure 的 `lofdepth` / `lotdepth` 冲突）；`books/A2-Level` 首次完整编译通过（85 页，0 错误）
- **2026-12-03**：新增 `books/A2-Level`（A2 Chemistry 讲义骨架）；新增本地 `textbooks/` 教材资料目录；`scratch/` 与 `textbooks/` 已加入 `.gitignore`
- **2026-11-30** v1.0 正式搭建完成：
  - 11 本书目录（G10-Pre / G10-Fall / G10-Winter / G10-Spring / G11-Pre / G11-Fall / G11-Winter / G11-Spring / G12-Review1 / G12-Review2 / A-Level）
  - `common/preamble.tex` 全局共享宏包配置
  - `skills/` 全套（project-rules.md / latex-writing-guide.md / templates×3 / chemistry-knowledge×5）
  - `scratch/` 蓝本目录（旧版 main.tex / lecture01.tex 迁移至此）
  - `.gitignore` 已配置
