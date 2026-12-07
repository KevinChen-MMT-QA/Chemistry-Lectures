# 化学片段库

可直接复制的化学专用代码。均取自既有讲义并验证可编译。

---

## 1. 化学式与方程式

### 1.1 基本

```latex
$\ce{H2SO4}$              % H₂SO₄
$\ce{SO4^{2-}}$           % 硫酸根
$\ce{Fe^{3+}}$            % 铁离子
$\ce{NH3}\cdot\ce{H2O}$   % 一水合氨
$\ce{Na2CO3}\cdot\ce{10H2O}$
$\ce{_{\rm A}^{\rm Z}X}$  % 原子符号，质量数 A、质子数 Z
$\ce{_1^1H}$ $\ce{_1^2H}$ $\ce{_1^3H}$   % 氕氘氚
```

### 1.2 气体与沉淀

```latex
$\ce{O2 ^}$      % 气体上箭头
$\ce{CaCO3 v}$   % 沉淀下箭头
$$\ce{2KNO3 + 3C + S = K2S + N2 ^ + 3CO2 ^}$$
$$\ce{SO2 + 2H2S = 3S v + 2H2O}$$
```

**空格 + `^` / `v`**，不写 `\uparrow`。

### 1.3 条件箭头（\eq / \eqt / \Heat）

| 需求 | 写法 | 渲染 |
|---|---|---|
| 点燃 | `\eq{点燃}` | = 上加「点燃」 |
| 加热 | `\eq{\Heat}` | = 上加 △ |
| 高温 | `\eq{高温}` | = 上加「高温」 |
| 通电 | `\eq{通电}` | = 上加「通电」 |
| 催化剂 | `\eq{催化剂}` | = 上加「催化剂」 |
| 双条件 | `\eqt{催化剂}{高温高压}` | = 上下各一 |

```latex
$\ce{2Na + Cl2 \eq{点燃} 2NaCl}$
$\ce{2NaHCO3 \eq{\Heat} Na2CO3 + CO2 ^ + H2O}$
$\ce{N2 + 3H2 \eqt{催化剂}{高温高压} 2NH3}$
```

自定义命令定义：
```latex
\newcommand{\eq}[1]{{\xlongequal{\text{#1}}}}
\newcommand{\eqt}[2]{{\xlongequal[\text{#2}]{\text{#1}}}}
\newcommand{\Heat}{$\bigtriangleup$}
```

### 1.4 可逆与电离

```latex
$\ce{Cl2 + H2O <=> HCl + HClO}$      % 可逆
$\ce{HCl = H+ + Cl-}$                 % 强电解质
$\ce{CH3COOH <=> CH3COO- + H+}$       % 弱电解质
$\ce{NaHSO4 = Na+ + H+ + SO4^{2-}}$   % 水中
$\ce{NaHSO4 = Na+ + HSO4-}$           % 熔融
```

### 1.5 化合价标注

```latex
$\displaystyle\ce{\overset{+2}{\rm S_2}O3^{2-} + 2H+ = \overset{+4}{\rm S}O2 ^ + \overset{0}{\rm S} v + H2O}$
```

---

## 2. redox 线桥（chemmacros）

### 2.1 双线桥（带文字说明）

```latex
$$
    \chemsetup[redox]{explicit-sign = true}
    \chemsetup[redox]{roman=false}
    \ce{
        \OX{r1,Zn} + \OX{o1,H}2SO4 = \OX{o2,Zn}SO4 + \OX{r2,H}2 ^
    }
    \redox(r1,o2)[black,-stealth]{\small 升价，失电子，被氧化，作还原剂}
    \redox(o1,r2)[black,-stealth][-1]{\small 降价，得电子，被还原，作氧化剂}
    \vspace{3mm}
$$
```

要点：
- `\OX{标签,元素}` 标记变价原子；`r`=还原剂侧、`o`=氧化剂侧。
- `\redox(起点,终点)[颜色,箭头样式]{说明文字}`。
- `[-1]` 表示弧线走另一侧（避免重叠）。
- **必须**在 `$$...$$` 内、`\ce{}` 之后写 `\redox`。
- 每个含线桥的公式都要先 `\chemsetup[redox]{explicit-sign = true}` 与 `roman=false`。

### 2.2 单线桥（只标电子数）

```latex
$$
    \chemsetup[redox]{explicit-sign = true}
    \chemsetup[redox]{roman=false}
    \ce{\OX{r,Zn} + \OX{o,H}2SO4 = ZnSO4 + H2 ^}
    \redox(r,o)[black,-stealth]{\small $2\rm e^-$}
$$
```

### 2.3 留白让学生自己画桥

```latex
\begin{mdframed}
\textbf{[例1]} 用双线桥法标注下列反应电子的转移方向：

\vspace{2mm}

$$\ce{MnO2 + 4HCl \eq{\Heat} MnCl2 + Cl2 ^ + 2H2O}$$

\vspace{4mm}

$$\ce{2Na2O2 + 2H2O = 4NaOH + O2 ^}$$

\vspace{6mm}
\end{mdframed}
```

### 2.4 配平填空题（系数用 \fillin）

```latex
\noindent\fillin[][1cm] $\ce{KMnO4 + }$\fillin[][1cm] $\ce{H2C2O4 + }$\fillin[][1cm] $\ce{H2SO4 \eq}$\fillin[][1cm] $\ce{MnSO4 +}$\fillin[][1cm] $\ce{K2SO4 +}$\fillin[][1cm]$\ce{CO2 +}$\fillin[][1cm] $\ce{H2O}$
```

要点：每段化学式**单独**包 `\ce{}`，`\fillin` 放在两个 `\ce{}` 之间。

---

## 3. 价类二维图 / 转化关系图

```latex
\textbf{[氯元素的价类二维图]}

\begin{center}
    \includegraphics[width=0.47\textwidth]{lecture07_fig10.png}
    \vspace{-4mm}
\end{center}
```

优先用截图，自绘仅在用户要求重画时使用。

---

## 4. 常考片段

### 4.1 「三分四离」（氯水微粒）

```latex
新制氯水：显酸性、呈黄绿色，其中含有的微粒可以总结为"三分四离"：\fillin[][5cm]。
```

答案锚点：三分 = $\ce{Cl2}$、$\ce{H2O}$、$\ce{HClO}$；四离 = $\ce{H+}$、$\ce{Cl-}$、$\ce{ClO-}$、$\ce{OH-}$。

### 4.2 钠与水「浮熔游响红」

```latex
\begin{itemize}
    \setlength{\itemsep}{-3pt}
    \item 浮：钠浮在水面上。说明 \fillin[钠的密度比水小][4cm]。
    \item 熔：钠熔化成光亮的小球。说明 \fillin[钠与水反应放出热量，钠的熔点低][6cm]。
    \item 游：小球在水面上迅速游动。说明 \fillin[反应生成气体][4cm]。
    \item 响：发生"嘶嘶"的响声。说明 \fillin[反应剧烈][4cm]。
    \item 红：加入酚酞的溶液颜色变红。说明 \fillin[反应生成碱性物质][4cm]。
\end{itemize}
```

### 4.3 六大强酸 / 四大强碱

```latex
\item 强酸与弱酸：HCl，$\ce{HNO3}$，$\ce{H2SO4}$，\fillin[][6cm]，并称\textbf{高中化学六大强酸}。
\item 强碱与弱碱：\fillin[][6cm]，并称\textbf{高中化学四大强碱}。
```

### 4.4 氧化还原「四步曲」

```latex
双线桥法与单线桥法，分析氧化还原反应四步曲：\textbf{找变价元素、标价态升降、定两剂两产物、算转移电荷}。
```

### 4.5 配平六步法

```latex
六步法：\textbf{确定两剂两产物、标价看升降、升降价相等、变价原子守恒、电荷守恒、查氧补水}。
```

---

## 5. 常用数据

```latex
\noindent 注：可能用到的相对原子质量：H 1\quad C 12\quad O 16\quad Na 23\quad S 32\quad Cl 35.5\quad Ca 40\quad Fe 56\quad Cu 64\quad Ba 137

$N_{\rm A} \approx 6.02\times 10^{23}\ \rm{mol}^{-1}$

标准状况（0℃，101 kPa）下，$V_{\rm m} \approx 22.4\ \rm L\cdot mol^{-1}$
```

---

## 6. 易错点清单

**物质的量**
- 摩尔只用于微观粒子，不用于宏观物体
- 22.4 L/mol 仅限标准状况且为气态（水、乙醇、SO₃、CCl₄ 在标况不是气）

**电解质**
- $\ce{CO2}$、$\ce{SO2}$、$\ce{NH3}$ 水溶液导电但自身不电离 → 非电解质
- $\ce{BaSO4}$、$\ce{AgCl}$ 难溶但熔融导电 → 是强电解质

**氧化还原**
- 氧化性/还原性强弱取决于得失电子**难易**，不是个数
- 浓盐酸制氯气：4 mol HCl 只有 2 mol 被氧化

**离子反应**
- 强酸酸式根（$\ce{HSO4-}$）水溶液中拆；弱酸酸式根（$\ce{HCO3-}$）不拆
- 「少量」「过量」决定产物

**元素化合物**
- $\ce{SO2}$ 漂白可逆（加热复原），$\ce{Cl2}$/$\ce{Na2O2}$ 漂白不可逆
- 钠在空气中加热生成 $\ce{Na2O2}$，常温生成 $\ce{Na2O}$

**元素周期律**
- 金属性/非金属性看最高价氧化物对应水化物的酸碱性强弱，不能看氢化物酸性
