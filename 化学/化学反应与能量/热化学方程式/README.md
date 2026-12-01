# 热化学方程式

- 学科：化学 / 章节：化学反应与能量（选必一）
- 状态：Lv1
- 更新：2026-12-01

## 我会怎么错

$\Delta H$ 的正负号丢；忘标状态；计量数翻倍了 $\Delta H$ 没跟着翻；单位乱写。

## 一条式子的标准长相

$$\mathrm{N_2(g)+3H_2(g)\rightleftharpoons 2NH_3(g)}\quad \Delta H=-92.4\ \mathrm{kJ\cdot mol^{-1}}$$

四件套必须齐：**物质、状态、计量数、$\Delta H$（带正负和单位）**。

## 四条规矩

**① 状态不能省**

$\mathrm{(g)}$ 气、$\mathrm{(l)}$ 液、$\mathrm{(s)}$ 固、$\mathrm{(aq)}$ 水溶液。同一反应，$\mathrm{H_2O(g)}$ 和 $\mathrm{H_2O(l)}$ 的 $\Delta H$ 不一样（差着汽化热）。

例：$\mathrm{H_2(g)+\frac12 O_2(g)=H_2O(l)}\ \Delta H=-285.8\ \mathrm{kJ\cdot mol^{-1}}$；若生成 $\mathrm{H_2O(g)}$ 则是 $-241.8$。

**② 正负号的意义**

- 放热：$\Delta H<0$（体系能量下降）
- 吸热：$\Delta H>0$
- $\Delta H$ 是"体系"的，不是环境的，符号别反

**③ 计量数可以分数，$\Delta H$ 跟着等比例变**

$$\mathrm{H_2(g)+\frac12O_2(g)=H_2O(l)}\quad \Delta H=-285.8\ \mathrm{kJ\cdot mol^{-1}}$$

$$\mathrm{2H_2(g)+O_2(g)=2H_2O(l)}\quad \Delta H=-571.6\ \mathrm{kJ\cdot mol^{-1}}$$

式子乘 2，$\Delta H$ 也乘 2。

**④ 逆反应，$\Delta H$ 反号**

$$\mathrm{H_2O(l)=H_2(g)+\frac12O_2(g)}\quad \Delta H=+285.8\ \mathrm{kJ\cdot mol^{-1}}$$

## 单位怎么读

$\mathrm{kJ\cdot mol^{-1}}$ 里的 "mol" 指的是"按方程式里那些计量数反应一次"，不是"每摩尔某一种物质"。

所以 $\mathrm{2H_2+O_2=2H_2O}$ 写 $-571.6\ \mathrm{kJ\cdot mol^{-1}}$，读作"按这个方程式反应 1 次放热 571.6 kJ"。

## 为什么放热 ${\Delta H}<0$（焓变的定义）

$$\Delta H=H_{\text{生成物}}-H_{\text{反应物}}$$

就是"后面的减前面的"，跟算身高变化一个道理。

- 放热：体系把热量丢给环境，生成物焓更低 → $H_{\text{生成}}-H_{\text{反应}}<0$
- 吸热：体系从环境拿热量，生成物焓更高 → 结果为正

**注意**：这是定义。很多资料写成"反应物减生成物"，那是给"放出的热量"算正数的写法，别和 $\\Delta H$ 的定义混。

**反应热什么时候等于焓变**：等压条件，且不做非体积功（高中默认成立）。

## 键能视角：热从哪来

$$\Delta H=\Sigma E_{\text{反应物键能}}-\Sigma E_{\text{生成物键能}}$$

断旧键要吸能，成新键会放能：

- 断的多、成的少（生成的键更强）→ 净放热，$\\Delta H<0$
- 断的少、成的多 → 净吸热，$\\Delta H>0$

## 温度压强

不注明时默认 $25^\circ\mathrm{C}$、$101\ \mathrm{kPa}$；若在别的条件，必须写在式子上。

## 典型题

已知：
$$\mathrm{C(s)+O_2(g)=CO_2(g)}\quad \Delta H=-393.5\ \mathrm{kJ\cdot mol^{-1}}$$
$$\mathrm{CO(g)+\frac12O_2(g)=CO_2(g)}\quad \Delta H=-283.0\ \mathrm{kJ\cdot mol^{-1}}$$

求 $\mathrm{C(s)+\frac12O_2(g)=CO(g)}$ 的 $\Delta H$。

用盖斯定律：式① − 式②：

$$\Delta H=(-393.5)-(-283.0)=-110.5\ \mathrm{kJ\cdot mol^{-1}}$$

## 自测

- 给一个反应，能写出带状态、带 $\Delta H$ 的完整式子
- 式子乘 2 后，$\Delta H$ 知道要跟着变
- 逆反应的 $\Delta H$ 知道要反号

## 相关

- [返回章节](../README.md)

## 典型题：增加反应物的量，ΔH 会变吗

[2023·山东东营胜利一中月考] 已知
① $H^+(aq)+OH^-(aq)=H_2O(l)\ \Delta H_1$
② $N_2(g)+3H_2(g)\rightleftharpoons 2NH_3(g)\ \Delta H_2$
其他条件不变时，增加反应物的量，判断正确的是（A）

- 答案：**A 都不变**
- 为什么：$\Delta H$ 是"每摩尔反应"的焓变，不是这次实际放的热量。多投料只是反应次数变多，单价不变
  - ① 生成的水从 $1\ \mathrm{mol}$ 变 $2\ \mathrm{mol}$，放热总量翻倍，但"每生成 $1\ \mathrm{mol}$ 水放 $57.3\ \mathrm{kJ}$"不变
  - ② 可逆反应的 $\Delta H_2$ 是"完全转化"的理论值，多投 $N_2$ 只让平衡右移、实际放热变多，方程式对应的 $\Delta H_2$ 不变
- 坑：把"放热总量"和"$\Delta H$"混成一个东西，一看"反应物多了放热多"就选 B/D
- 能改 $\Delta H$ 的只有四种：温度压强、物质状态、计量数、正逆方向。这题一个都没动

