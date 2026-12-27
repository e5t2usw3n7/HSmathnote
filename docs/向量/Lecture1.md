# 向量与三角形

??? abstract "本讲导读"
    向量与三角形的综合问题在高考中常以中档题或压轴小题形式出现。本讲系统整理向量背景下的**三角形面积公式**与**四心（重心、垂心、外心、内心）**的几何性质、向量充要条件及轨迹结论。

    **统一符号约定**：在 \(\triangle ABC\) 中，记对边长为 \(a = BC\)、\(b = AC\)、\(c = AB\)，面积为 \(S\)，外接圆半径为 \(R\)，内切圆半径为 \(r\)；\(Q\) 表示平面内任意参考点，\(\lambda \in \mathbb{R}\)。

---

## 一、三角形面积的向量公式

![三角形面积的向量公式](img/area_formula.svg)

### 1. 原点情形（\(\triangle OAB\)）

设 \(O\) 为坐标原点，\(A\)、\(B\) 为平面内两定点（\(O, A, B\) 不共线），向量 \(\overrightarrow{OA}\)、\(\overrightarrow{OB}\) 的夹角为 \(\theta\)，则 \(\triangle OAB\) 的面积为：

- **叉积与夹角形式**：

    \[
    S_{\triangle OAB} = \frac{1}{2} |\overrightarrow{OA}||\overrightarrow{OB}| \sin\theta = \frac{1}{2} |\overrightarrow{OA} \times \overrightarrow{OB}|
    \]

- **数量积形式**：

    \[
    S_{\triangle OAB} = \frac{1}{2} \sqrt{|\overrightarrow{OA}|^2 |\overrightarrow{OB}|^2 - (\overrightarrow{OA} \cdot \overrightarrow{OB})^2} \tag{1}
    \]

- **坐标形式**：若 \(\overrightarrow{OA} = (x_1, y_1)\)，\(\overrightarrow{OB} = (x_2, y_2)\)，则：

    \[
    S_{\triangle OAB} = \frac{1}{2} |x_1 y_2 - x_2 y_1| \tag{2}
    \]

### 2. 一般情形（三点均不在原点）

对任意 \(\triangle ABC\)，设 \(A(x_A, y_A)\)、\(B(x_B, y_B)\)、\(C(x_C, y_C)\)，取共起点向量 \(\overrightarrow{AB} = (x_B - x_A, y_B - y_A)\)、\(\overrightarrow{AC} = (x_C - x_A, y_C - y_A)\)，将 (1)(2) 中的 \(\overrightarrow{OA}, \overrightarrow{OB}\) 替换为 \(\overrightarrow{AB}, \overrightarrow{AC}\) 即可：

\[
S_{\triangle ABC} = \frac{1}{2} |\overrightarrow{AB} \times \overrightarrow{AC}| = \frac{1}{2} \sqrt{|\overrightarrow{AB}|^2 |\overrightarrow{AC}|^2 - (\overrightarrow{AB} \cdot \overrightarrow{AC})^2} \tag{3}
\]

\[
S_{\triangle ABC} = \frac{1}{2} \left| (x_B - x_A)(y_C - y_A) - (x_C - x_A)(y_B - y_A) \right| \tag{4}
\]

??? tip "证明（公式 (1)(2) 推导）"
    由 \(\sin\theta = \sqrt{1 - \cos^2\theta}\) 及 \(\cos\theta = \dfrac{\overrightarrow{OA}\cdot\overrightarrow{OB}}{|\overrightarrow{OA}||\overrightarrow{OB}|}\) 可得：

    \[
    S_{\triangle OAB} = \frac{1}{2}|\overrightarrow{OA}||\overrightarrow{OB}|\sqrt{1 - \frac{(\overrightarrow{OA}\cdot\overrightarrow{OB})^2}{|\overrightarrow{OA}|^2|\overrightarrow{OB}|^2}} = \frac{1}{2}\sqrt{|\overrightarrow{OA}|^2|\overrightarrow{OB}|^2 - (\overrightarrow{OA}\cdot\overrightarrow{OB})^2}
    \]

    代入坐标 \(\overrightarrow{OA}=(x_1,y_1)\)、\(\overrightarrow{OB}=(x_2,y_2)\) 展开化简：

    \[
    (x_1^2 + y_1^2)(x_2^2 + y_2^2) - (x_1x_2 + y_1y_2)^2 = x_1^2y_2^2 - 2x_1x_2y_1y_2 + x_2^2y_1^2 = (x_1y_2 - x_2y_1)^2
    \]

    开方即得 (2) 式。一般情形只需将原点平移至顶点 \(A\) 即可。

---

## 二、三角形四心与向量

!!! note "前置工具：奔驰定理"
    若点 \(P\) 为 \(\triangle ABC\) 所在平面内一点（通常讨论形内情形，形外取有向面积），则：

    \[
    S_{\triangle PBC} \cdot \overrightarrow{PA} + S_{\triangle PAC} \cdot \overrightarrow{PB} + S_{\triangle PAB} \cdot \overrightarrow{PC} = \vec{0}
    \]

    下述四心的“向量和为零”形式均为奔驰定理的直接推论。

### 1. 重心（中线交点）

![重心](img/centroid.svg)

如图，\(D, E, F\) 分别为边 \(BC, AC, AB\) 的中点，三条中线 \(AD, BE, CF\) 交于重心 \(G\)。

**几何与坐标性质**

- **线段比例**：重心将每条中线分为 \(2:1\)（从顶点到对边中点）：

    \[
    \frac{AG}{GD} = \frac{BG}{GE} = \frac{CG}{GF} = 2
    \]

- **坐标公式**：若 \(A(x_1, y_1)\)、\(B(x_2, y_2)\)、\(C(x_3, y_3)\)，则：

    \[
    G\left(\frac{x_1 + x_2 + x_3}{3}, \frac{y_1 + y_2 + y_3}{3}\right)
    \]

- **面积等分**：\(S_{\triangle ABG} = S_{\triangle BCG} = S_{\triangle CAG} = \dfrac{1}{3} S_{\triangle ABC}\)。
- **★ 距离平方和最小**：平面内使 \(TA^2 + TB^2 + TC^2\) 取得最小值的点 \(T\) 即为重心 \(G\)。

**核心向量结论**

- **充要条件**：

    \[
    \overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} = \vec{0} \iff \overrightarrow{QG} = \frac{1}{3}\left(\overrightarrow{QA} + \overrightarrow{QB} + \overrightarrow{QC}\right) \tag{5}
    \]

- **轨迹结论（常用）**：若 \(\overrightarrow{AP} = \lambda\left(\overrightarrow{AB} + \overrightarrow{AC}\right)\)，则直线 \(AP\) 过重心 \(G\)。
- **★ 轨迹结论（正弦形式）**：若

    \[
    \overrightarrow{AP} = \lambda\left(\frac{\overrightarrow{AB}}{|\overrightarrow{AB}|\sin B} + \frac{\overrightarrow{AC}}{|\overrightarrow{AC}|\sin C}\right)
    \]

    则直线 \(AP\) 过重心 \(G\)（\(\lambda > 0\) 时射线 \(AP\) 过 \(G\)）。

??? tip "证明"
    **1. 距离平方和最小**：对平面内任意点 \(T\)，利用 \(\overrightarrow{TA} = \overrightarrow{TG} + \overrightarrow{GA}\)（另两点同理）展开：

    \[
    TA^2 + TB^2 + TC^2 = 3TG^2 + \left(GA^2 + GB^2 + GC^2\right) + 2\overrightarrow{TG}\cdot\underbrace{\left(\overrightarrow{GA}+\overrightarrow{GB}+\overrightarrow{GC}\right)}_{\vec{0}}
    \]

    故当且仅当 \(T = G\) 时，\(TA^2 + TB^2 + TC^2\) 取得最小值。

    **2. 正弦形式轨迹**：由直角三角形关系知，\(|\overrightarrow{AB}|\sin B = |\overrightarrow{AC}|\sin C = h_A\)（顶点 \(A\) 到直线 \(BC\) 的距离）。因此：

    \[
    \overrightarrow{AP} = \frac{\lambda}{h_A}\left(\overrightarrow{AB} + \overrightarrow{AC}\right) = \frac{2\lambda}{h_A}\overrightarrow{AD}
    \]

    其中 \(D\) 为 \(BC\) 中点，故 \(A, P, D\) 三点共线，直线 \(AP\) 过重心 \(G\)。

??? example "典型例题"
    已知 \(\overrightarrow{AB} = m\overrightarrow{AM}\)，\(\overrightarrow{AC} = n\overrightarrow{AN}\)，点 \(M, N\) 分别在边 \(AB, AC\) 上（不含端点），且直线 \(MN\) 过 \(\triangle ABC\) 的重心 \(G\)，求证：\(m + n = 3\)。

    **证明**：由重心向量公式得：

    \[
    \overrightarrow{AG} = \frac{1}{3}\overrightarrow{AB} + \frac{1}{3}\overrightarrow{AC} = \frac{m}{3}\overrightarrow{AM} + \frac{n}{3}\overrightarrow{AN}
    \]

    因为 \(M, G, N\) 三点共线，由共线定理推论（系数和为 \(1\)）得：

    \[
    \frac{m}{3} + \frac{n}{3} = 1 \implies m + n = 3
    \]

---

### 2. 垂心（高线交点）

![垂心](img/orthocenter.svg)

如图，\(D, E, F\) 分别为顶点 \(A, B, C\) 到对边 \(BC, AC, AB\) 所在直线的垂足，三条高线 \(AD, BE, CF\) 交于垂心 \(H\)。

**几何性质**

- **互为垂心**：\(\triangle AHC\) 的垂心为 \(B\)（\(\triangle BHC\) 的垂心为 \(A\)，\(\triangle AHB\) 的垂心为 \(C\)）。
- **线段乘积相等**：在锐角三角形中，

    \[
    AH \cdot HD = BH \cdot HE = CH \cdot HF \tag{6}
    \]

    （可由四点共圆与相交弦定理，或由 \(\triangle AHE \sim \triangle BHD\) 等相似三角形证得。）

**核心向量结论**

- **数量积充要条件**：

    \[
    \overrightarrow{HA} \cdot \overrightarrow{HB} = \overrightarrow{HB} \cdot \overrightarrow{HC} = \overrightarrow{HC} \cdot \overrightarrow{HA} \tag{7}
    \]

- **★ 奔驰定理形式**（非直角三角形，\(A, B, C \neq \frac{\pi}{2}\)）：

    \[
    \tan A \cdot \overrightarrow{HA} + \tan B \cdot \overrightarrow{HB} + \tan C \cdot \overrightarrow{HC} = \vec{0} \tag{8}
    \]

- **轨迹结论（余弦形式）**：当 \(B, C \neq \frac{\pi}{2}\) 时，若

    \[
    \overrightarrow{AP} = \lambda\left(\frac{\overrightarrow{AB}}{|\overrightarrow{AB}|\cos B} + \frac{\overrightarrow{AC}}{|\overrightarrow{AC}|\cos C}\right) \tag{9}
    \]

    则 \(AP \perp BC\)，即直线 \(AP\) 过垂心 \(H\)。

??? tip "证明"
    **1. 奔驰定理形式 (8)**：在锐角三角形中，由 \(S_{\triangle HBC} = \frac{1}{2}BC \cdot HD\) 及 \(HD = BD\cot C = DC\cot B\)，可得面积比：

    \[
    S_{\triangle HBC} : S_{\triangle HCA} : S_{\triangle HAB} = \tan A : \tan B : \tan C
    \]

    代入奔驰定理即得 \(\tan A \cdot \overrightarrow{HA} + \tan B \cdot \overrightarrow{HB} + \tan C \cdot \overrightarrow{HC} = \vec{0}\)（钝角情形取有向面积同理，此时钝角的正切为负，符号恰好吻合）。

    **2. 高线轨迹 (9)**：注意到向量夹角 \(\langle \overrightarrow{AB}, \overrightarrow{BC} \rangle = \pi - B\)，\(\langle \overrightarrow{AC}, \overrightarrow{BC} \rangle = C\)，计算数量积：

    \[
    \overrightarrow{AP} \cdot \overrightarrow{BC} = \lambda\left(\frac{\overrightarrow{AB}\cdot\overrightarrow{BC}}{|\overrightarrow{AB}|\cos B} + \frac{\overrightarrow{AC}\cdot\overrightarrow{BC}}{|\overrightarrow{AC}|\cos C}\right)
    \]

    \[
    = \lambda\left(\frac{-|\overrightarrow{AB}||\overrightarrow{BC}|\cos B}{|\overrightarrow{AB}|\cos B} + \frac{|\overrightarrow{AC}||\overrightarrow{BC}|\cos C}{|\overrightarrow{AC}|\cos C}\right) = \lambda |\overrightarrow{BC}|(-1 + 1) = 0
    \]

    因此 \(\overrightarrow{AP} \perp \overrightarrow{BC}\)，故直线 \(AP\) 必过垂心 \(H\)（对 \(B, C \neq \frac{\pi}{2}\) 的钝角三角形同样成立）。

---

### 3. 外心（中垂线交点）

![外心](img/circumcenter.svg)

如图，\(M_1, M_2, M_3\) 分别为边 \(BC, AC, AB\) 的中点，三条中垂线交于外心 \(O\)（即外接圆圆心）。

**几何性质**

- **圆心角与圆周角**：锐角三角形中，\(\angle BOC = 2\angle BAC\)（其余两角同理）；若 \(\angle A\) 为钝角，则 \(\angle BOC = 360^\circ - 2\angle A\)。
- **欧拉线（Euler Line）**：外心 \(O\)、重心 \(G\)、垂心 \(H\) 三点共线，且 \(HG = 2GO\)，向量形式为：

    \[
    \overrightarrow{OH} = 3\overrightarrow{OG} = \overrightarrow{OA} + \overrightarrow{OB} + \overrightarrow{OC} \tag{10}
    \]

**核心向量结论**

- **模长充要条件**：

    \[
    |\overrightarrow{OA}| = |\overrightarrow{OB}| = |\overrightarrow{OC}| = R \tag{11}
    \]

- **★ 奔驰定理形式**（任意三角形均成立）：

    \[
    \sin 2A \cdot \overrightarrow{OA} + \sin 2B \cdot \overrightarrow{OB} + \sin 2C \cdot \overrightarrow{OC} = \vec{0} \tag{12}
    \]

- **轨迹结论（中垂线）**：设 \(Q\) 为平面内任意参考点，当 \(B, C \neq \frac{\pi}{2}\) 时，若

    \[
    \overrightarrow{QP} = \frac{\overrightarrow{QB} + \overrightarrow{QC}}{2} + \lambda\left(\frac{\overrightarrow{AB}}{|\overrightarrow{AB}|\cos B} + \frac{\overrightarrow{AC}}{|\overrightarrow{AC}|\cos C}\right) \tag{13}
    \]

    则点 \(P\) 的轨迹是边 \(BC\) 的垂直平分线，必过外心 \(O\)。

??? tip "证明"
    **1. 奔驰定理形式 (12)**：在锐角三角形中，\(S_{\triangle OBC} = \frac{1}{2}R^2\sin 2A\)（同理可得另两项），代入奔驰定理：

    \[
    \frac{1}{2}R^2\sin 2A \cdot \overrightarrow{OA} + \frac{1}{2}R^2\sin 2B \cdot \overrightarrow{OB} + \frac{1}{2}R^2\sin 2C \cdot \overrightarrow{OC} = \vec{0}
    \]

    约去 \(\frac{1}{2}R^2\) 即得证。当某角为直角（如 \(A = \frac{\pi}{2}\)）时，\(\sin 2A = 0\)、\(\sin 2B = \sin 2C > 0\)，化为 \(\overrightarrow{OB} + \overrightarrow{OC} = \vec{0}\)，恰为斜边中点；钝角情形同理（有向面积符号与 \(\sin 2A < 0\) 一致）。

    **2. 欧拉线 (10)**：构造点 \(H'\) 使 \(\overrightarrow{OH'} = \overrightarrow{OA} + \overrightarrow{OB} + \overrightarrow{OC}\)，则：

    \[
    \overrightarrow{AH'} \cdot \overrightarrow{BC} = (\overrightarrow{OB} + \overrightarrow{OC})\cdot(\overrightarrow{OC} - \overrightarrow{OB}) = |\overrightarrow{OC}|^2 - |\overrightarrow{OB}|^2 = R^2 - R^2 = 0
    \]

    同理 \(BH' \perp AC\)、\(CH' \perp AB\)，故 \(H' = H\)。结合 (5) 式得 \(\overrightarrow{OH} = 3\overrightarrow{OG}\)，即 \(O, G, H\) 共线且 \(HG = 2GO\)。

    **3. 中垂线轨迹 (13)**：因为 \(\overrightarrow{QM_1} = \dfrac{\overrightarrow{QB} + \overrightarrow{QC}}{2}\)，故：

    \[
    \overrightarrow{M_1 P} = \overrightarrow{QP} - \overrightarrow{QM_1} = \lambda\left(\frac{\overrightarrow{AB}}{|\overrightarrow{AB}|\cos B} + \frac{\overrightarrow{AC}}{|\overrightarrow{AC}|\cos C}\right)
    \]

    由垂心部分 (9) 已证 \(\overrightarrow{M_1 P} \cdot \overrightarrow{BC} = 0\)，所以 \(P\) 在边 \(BC\) 的垂直平分线上，轨迹必过外心 \(O\)。

---

### 4. 内心（内角平分线交点）

![内心](img/incenter.svg)

如图，三条内角平分线交于内心 \(I\)（内切圆圆心）；\(D\) 为 \(\angle A\) 的内角平分线与边 \(BC\) 的交点，\(T\) 为内切圆在边 \(BC\) 上的切点（\(IT \perp BC\)，\(|IT| = r\)）。

**几何性质**

- **内切圆半径公式**：

    \[
    r = \frac{2S}{a + b + c} \tag{14}
    \]

- **角平分线长公式**（斯特瓦尔特定理推论）：

    \[
    AD^2 = AB \cdot AC - BD \cdot DC \tag{15}
    \]

- **★ 张角定理**（对边 \(BC\) 上任意一点 \(D\)，记 \(\alpha = \angle BAD\)、\(\beta = \angle CAD\)）：

    \[
    \frac{\sin\alpha}{AC} + \frac{\sin\beta}{AB} = \frac{\sin(\alpha + \beta)}{AD} \tag{16}
    \]

    **推论**：当 \(AD\) 为 \(\angle A\) 的内角平分线（即 \(\alpha = \beta = \frac{A}{2}\)）时，有：

    \[
    \frac{1}{AC} + \frac{1}{AB} = \frac{2\cos\frac{A}{2}}{AD} \tag{17}
    \]

**核心向量结论**

- **★ 奔驰定理形式**：

    \[
    a \cdot \overrightarrow{IA} + b \cdot \overrightarrow{IB} + c \cdot \overrightarrow{IC} = \vec{0} \iff \overrightarrow{QI} = \frac{a\overrightarrow{QA} + b\overrightarrow{QB} + c\overrightarrow{QC}}{a + b + c} \tag{18}
    \]

- **轨迹结论（内角平分线）**：若

    \[
    \overrightarrow{AP} = \lambda\left(\frac{\overrightarrow{AB}}{|\overrightarrow{AB}|} + \frac{\overrightarrow{AC}}{|\overrightarrow{AC}|}\right) \tag{19}
    \]

    则直线 \(AP\) 为 \(\angle A\) 的内角平分线所在直线，必过内心 \(I\)（\(\lambda > 0\) 时点 \(P\) 在 \(\angle A\) 内角平分线射线上）。

??? tip "证明"
    **1. 张角定理 (16) 与推论 (17)**：由面积关系 \(S_{\triangle ABD} + S_{\triangle ACD} = S_{\triangle ABC}\) 得：

    \[
    \frac{1}{2}AB \cdot AD \cdot \sin\alpha + \frac{1}{2}AC \cdot AD \cdot \sin\beta = \frac{1}{2}AB \cdot AC \cdot \sin(\alpha + \beta)
    \]

    两边同除以 \(\frac{1}{2}AB \cdot AC \cdot AD\) 即得 (16)。

    当 \(\alpha = \beta = \frac{A}{2}\) 时，代入 \(\sin A = 2\sin\frac{A}{2}\cos\frac{A}{2}\)，约去 \(\sin\frac{A}{2} > 0\) 即得 (17)。

    **2. 奔驰定理形式 (18)**：因为内心到三边距离均为 \(r\)，故 \(S_{\triangle IBC} : S_{\triangle ICA} : S_{\triangle IAB} = \frac{1}{2}ar : \frac{1}{2}br : \frac{1}{2}cr = a : b : c\)，代入奔驰定理即得证。

    **3. 角平分线轨迹 (19)**：\(\dfrac{\overrightarrow{AB}}{|\overrightarrow{AB}|}\) 与 \(\dfrac{\overrightarrow{AC}}{|\overrightarrow{AC}|}\) 分别为 \(\overrightarrow{AB}\)、\(\overrightarrow{AC}\) 方向上的单位向量，二者相加构成的向量沿菱形对角线方向，恰平分 \(\angle BAC\)。

---

## 三、四心向量结论速查表

| 四心 | 几何定义 | 核心向量充要条件 | 过该心的常见轨迹向量 |
| :--- | :--- | :--- | :--- |
| **重心 \(G\)** | 三条中线交点 | \(\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC} = \vec{0}\) | \(\overrightarrow{AP} = \lambda(\overrightarrow{AB} + \overrightarrow{AC})\) |
| **垂心 \(H\)** | 三条高线交点 | \(\overrightarrow{HA}\cdot\overrightarrow{HB} = \overrightarrow{HB}\cdot\overrightarrow{HC} = \overrightarrow{HC}\cdot\overrightarrow{HA}\)；<br>\(\tan A\overrightarrow{HA} + \tan B\overrightarrow{HB} + \tan C\overrightarrow{HC} = \vec{0}\)（\(A,B,C \neq \frac{\pi}{2}\)） | \(\overrightarrow{AP} = \lambda\left(\frac{\overrightarrow{AB}}{\lvert\overrightarrow{AB}\rvert\cos B} + \frac{\overrightarrow{AC}}{\lvert\overrightarrow{AC}\rvert\cos C}\right)\)（\(B,C \neq \frac{\pi}{2}\)） |
| **外心 \(O\)** | 三条中垂线交点 | \(\lvert\overrightarrow{OA}\rvert = \lvert\overrightarrow{OB}\rvert = \lvert\overrightarrow{OC}\rvert\)；<br>\(\sin 2A\overrightarrow{OA} + \sin 2B\overrightarrow{OB} + \sin 2C\overrightarrow{OC} = \vec{0}\) | \(\overrightarrow{QP} = \frac{\overrightarrow{QB}+\overrightarrow{QC}}{2} + \lambda\left(\frac{\overrightarrow{AB}}{\lvert\overrightarrow{AB}\rvert\cos B} + \frac{\overrightarrow{AC}}{\lvert\overrightarrow{AC}\rvert\cos C}\right)\)（\(B,C \neq \frac{\pi}{2}\)） |
| **内心 \(I\)** | 三条内角平分线交点 | \(a\overrightarrow{IA} + b\overrightarrow{IB} + c\overrightarrow{IC} = \vec{0}\) | \(\overrightarrow{AP} = \lambda\left(\frac{\overrightarrow{AB}}{\lvert\overrightarrow{AB}\rvert} + \frac{\overrightarrow{AC}}{\lvert\overrightarrow{AC}\rvert}\right)\) |
