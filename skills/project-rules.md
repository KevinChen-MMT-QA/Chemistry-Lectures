# 项目规则 — Chemistry Lecture

本文件是 AI 协作时必须遵守的项目级规则。任何 AI 在处理本仓库的 LaTeX 文件前，应先读此文件。

---

## 1. 目录结构约定

```
chemistry-lecture/
├── common/
│   ├── preamble.tex          ← 全局宏包配置 + 自定义命令（只读！修改前先告知用户）
│   └── images/               ← 跨书共享的图片素材
├── skills/                   ← 本目录（规则、指南、模板、知识库）
├── scratch/                  ← 蓝本/试验性文件，非正式内容（.gitignore 忽略）
├── textbooks/                ← 教材 / 试题原始资料（PDF、扫描件，.gitignore 忽略，仅本地）
├── books/
│   ├── G10-Pre/              ← 新高一暑假（G10 前置衔接）
│   ├── G10-Fall/             ← 高一上学期
│   ├── G10-Winter/           ← 高一寒假
│   ├── G10-Spring/           ← 高一下学期
│   ├── G11-Pre/              ← 高二暑假
│   ├── G11-Fall/             ← 高二上学期
│   ├── G11-Winter/           ← 高二寒假
│   ├── G11-Spring/           ← 高二下学期
│   ├── G12-Review1/          ← 一轮总复习
│   ├── G12-Review2/          ← 二轮总复习
│   ├── A-Level/              ← A-Level 国际课程
│   └── A2-Level/             ← A2 阶段（A-Level 第二年）
```

### 每本书内部

```
books/G10-Fall/
├── main.tex                  ← 总入口（薄壳，只做 \input 和配置）
├── cover.tex                 ← 封面
├── lectures/
│   ├── lecture01.tex
│   ├── lecture02.tex
│   └── ...
├── images/                   ← 本书专属图片
├── exercises/                ← 习题册（预留）
├── appendix/                 ← 附录
└── out/                      ← 编译输出（.gitignore 忽略）
```

---

## 2. 核心约束（红线）

| # | 约束 | 原因 |
|---|------|------|
| 1 | **不得修改 `common/preamble.tex`**，除非用户明确要求 | 12 本书共用，改一处影响全部 |
| 2 | **不得新建或删除顶层书目录**，除非用户确认 | 目录结构是公开承诺 |
| 3 | **不得把编译产物（.aux/.log/.pdf/.out/.synctex.gz/.bbl/.blg/.run.xml）提交到 Git** | .gitignore 已覆盖 |
| 4 | **main.tex 只做薄壳**，所有正文写在 lectures/lectureXX.tex | 职责分离 |
| 5 | **图片一律放 images/ 目录**，路径写相对路径 `images/xxx.png` | 可移植 |
| 6 | **章节编号由 \settitle 自动管理**，不要手动写"第X讲" | 防止编号错乱 |

---

## 3. 编译命令

在项目根目录执行（推荐）：

```bash
# 编译单本书
latexmk -xelatex -outdir=books/G10-Fall/out books/G10-Fall/main.tex

# 强制重新编译（清理中间文件）
latexmk -xelatex -g -outdir=books/G10-Fall/out books/G10-Fall/main.tex

# 清理编译产物
latexmk -c -outdir=books/G10-Fall/out books/G10-Fall/main.tex
```

TeX Live 2026 已全局安装，直接可调用 `xelatex` / `latexmk`。

---

## 4. 文件命名

| 类型 | 格式 | 示例 |
|------|------|------|
| 章节文件 | `lecture` + 两位数字 | `lecture01.tex`、`lecture12.tex` |
| 习题文件 | `exercises` + 两位数字 | `exercises01.tex` |
| 图片 | 小写 + 连字符，语义化 | `benzene-ring.png`、`titration-setup.svg` |
| 附录 | 语义化 | `formulas.tex`、`periodic-table.tex` |

---

## 5. 图片路径约定

在每本书的 main.tex 中统一设置：

```latex
\graphicspath{{images/}{../../common/images/}}
```

- `images/` — 本书专属图片
- `../../common/images/` — 全局共享图片

插入时只写文件名：`\includegraphics[width=0.5\textwidth]{benzene-ring}`

---

## 6. Git 约定

```bash
# 推荐的 commit message 格式
git commit -m "G10-Fall: 补充第03讲反应热部分"
git commit -m "preamble: 新增自定义命令 \gas"
git commit -m "lecture01: 修复化学方程式配平错误"
```

按书目录名前缀，方便 `git log --grep=G10-Fall` 过滤。

---

## 7. 大变更必须确认

以下操作 **必须先与用户确认再执行**：
- 新增 / 删除书目录
- 修改 `common/preamble.tex`（全局宏包或命令）
- 调整目录结构
- 新增 / 删除顶层目录

