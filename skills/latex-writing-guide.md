# LaTeX 化学撰写指南

基于本项目已加载的宏包链（`mhchem` v4 + `chemfig` + `chemmacros` + `tikz` + 自定义命令），
整理常用写法，避免每次都查文档。

所有命令在 `common/preamble.tex` 中已全局加载，直接使用即可。

---

## 1. 基础：正文与填充

```latex
% exam 文档类的填空题（带下划线空位）
\fillin[答案][2cm]       % 带可选答案的填空，2cm 宽
\fillin[][4cm]           % 空白空位

% 高亮提示框（mdframed）
\begin{mdframed}[linewidth=1pt, frametitle=注意事项]
这里写需要强调的内容...
\end{mdframed}
```

---

## 2. 化学方程式（mhchem）

`mhchem` v4 语法：`\ce{...}` 包裹化学内容。

```latex
% 普通方程式
\ce{2 H2 + O2 -> 2 H2O}

% 条件标注（等号上/下）
\ce{MnO2 + 4 HCl(浓) ->[\Delta] MnCl2 + Cl2 ^ + 2 H2O}
\ce{2 CH3CH2OH + O2 ->[Cu][\Delta] 2 CH3CHO + 2 H2O}

% 可逆反应
\ce{N2 + 3 H2 <=> 2 NH3}

% 离子方程式
\ce{Fe^3+ + 3 OH- -> Fe(OH)3 v}

% 气体 ^  /  沉淀 v
\ce{CaCO3 ->[\Delta] CaO + CO2 ^}
\ce{AgNO3 + NaCl -> AgCl v + NaNO3}

% 分式下标和上标
\ce{SO4^{2-}}        % 硫酸根
\ce{NH4+}            % 铵根
\ce{^{35}Cl}          % 同位素
\ce{^{14}_6 C}        % 带质量数和质子数
```

### 本项目自定义命令（比 mhchem 更简洁）

| 命令 | 用途 | 示例 |
|------|------|------|
| `\eq{条件}` | 等号上写条件 | `\ce{H2 + Cl2 \eq{点燃} 2 HCl}` |
| `\eqt{上}{下}` | 等号上下都有条件 | `\ce{CO + H2O \eqt{催化剂}{\Delta} CO2 + H2}` |
| `\under{物质}{条件}` | 条件写在等号下 | `\ce{CH4 + 2 O2 ->[\under{}{点燃}] CO2 + 2 H2O}` |
| `\valence{元素}{价态}` | 标化合价 | `\valence{Fe}{+3}` 或 `\ce{\valence{Fe}{+3}2O3}` |
| `\Heat` | 加热符号（Δ） | 直接用，或配合 `\ce{... ->[\Heat] ...}` |

---

## 3. 有机化学（chemfig）

```latex
% 最简单的键线式
\chemfig{H-C(-[2]H)(-[6]H)-C(=[1]O)-[7]OH}   % 乙酸

% 苯环
\chemfig{**6(------)}                          % 简单苯环
\chemfig{**6(---(-[4]OH)------)}              % 苯酚

% 更直观的写法（推荐）
\chemfig{[:30]--[:-30]--[:30]--[:-30]--[:30]--[:-30]}   % 环己烷

% 反应式（chemfig + mhchem 混用）
\schemestart
  \chemfig{CH_3CH_2OH}
  \arrow{->[浓H_2SO_4][170°C]}
  \chemfig{CH_2=CH_2}
  \arrow{+}
  \chemfig{H_2O}
\schemestop
```

### chemfig 语法要点

| 符号 | 含义 |
|------|------|
| `-` | 单键 |
| `=` | 双键 |
| `#` | 三键 |
| `*` | 环 |
| `[n]` | 键角参数（2/4/6/8 对应不同方向） |
| `[:angle]` | 精确角度控制 |

---

## 4. 化学平衡 / 热力学公式

```latex
% 平衡常数
\[
K_c = \frac{[\ce{NH3}]^2}{[\ce{N2}][\ce{H2}]^3}
\]

% 焓变（盖斯定律）
\[
\Delta H = \sum \Delta H_\text{生成物} - \sum \Delta H_\text{反应物}
\]

% 标准平衡常数表达式
\[
K^\ominus = \prod_{i} \left( \frac{c_i}{c^\ominus} \right)^{\nu_i}
\]
```

---

## 5. 元素周期表（用 tikz 绘制片段）

```latex
\begin{center}
\begin{tabular}{c c c c c c c c}
H &  &  &  &  &  &  & He \\
Li & Be &  & B & C & N & O & F \\
Na & Mg &  & Al & Si & P & S & Cl \\
K & Ca &...&  &  &  &  & Ar \\
\end{tabular}
\end{center}
```

如需完整周期表矢量图，使用 `common/images/periodic-table.pdf`。

---

## 6. 电极反应式

```latex
% 原电池（锌铜原电池）
\begin{align}
\text{负极(Zn)} &: \ce{Zn - 2 e- -> Zn^2+} \\
\text{正极(Cu)} &: \ce{2 H+ + 2 e- -> H2 ^} \\
\text{总反应}   &: \ce{Zn + 2 H+ -> Zn^2+ + H2 ^}
\end{align}

% 电解饱和食盐水
\begin{align}
\text{阳极} &: \ce{2 Cl- - 2 e- -> Cl2 ^} \\
\text{阴极} &: \ce{2 H2O + 2 e- -> H2 ^ + 2 OH-} \\
\end{align}
```

---

## 7. 配平与反应条件标注

```latex
% 氧化还原配平示例
\ce{2 Fe + 3 Cl2 ->[\text{点燃}] 2 FeCl3}
\ce{4 Fe(OH)2 + O2 + 2 H2O -> 4 Fe(OH)3}

% 催化剂 / 加热 / 加压
\ce{N2 + 3 H2 <=>[\text{高温高压}][\text{催化剂}] 2 NH3}
```

---

## 8. 常见错误避坑

| 错误 | 正确 |
|------|------|
| `\ce{H2SO4}` 外面套 `$...$` | `\ce{}` 本身是数学模式，不需要再套 |
| 直接写 `$\Delta$` 作为加热符号 | 用 `\Heat` 或 `\ce{... ->[\Heat] ...}` |
| 手动写"第X讲" | 用 `\settitle{标题}` 自动编号 |
| 图片路径写绝对路径 | 写 `images/xxx.png`（graphicspath 已配置） |
| 在 lectures/*.tex 中写 \documentclass | lecture 文件是被 \input 的，不需要文档类 |

