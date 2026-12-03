# 简谐运动

- 学科：物理 / 章节：机械振动
- 状态：持续
- 更新：2026-12-02

## 我会怎么错

- 位移从最大位移处开始量，不是从平衡位置
- 以为弹簧振子的周期跟振幅有关，$A$ 大 $T$ 就大
- 以为单摆周期跟摆球质量有关
- 算 $x=\frac A2$ 的速度，直接写 $\frac12A\omega$
- 竖直悬挂的弹簧，以为重力让 $T$ 也变了

## 正确怎么走

一句话判据：**回复力能不能写成 $F=-kx$，且 $k$ 是常量**。能，才是简谐运动。

公式链一条推到底，别分段背：

$$F=-kx\ \Rightarrow\ ma=-kx\ \Rightarrow\ a=-\frac{k}{m}x$$

$a$ 与 $x$ 成正比、方向相反，这是圆周运动投影的特征，于是

$$\omega^2=\frac{k}{m}\ \Rightarrow\ \omega=\sqrt{\frac{k}{m}}\ \Rightarrow\ T=\frac{2\pi}{\omega}=2\pi\sqrt{\frac{m}{k}}$$

运动学三式配套写：

$$x=A\sin(\omega t+\varphi),\quad v=A\omega\cos(\omega t+\varphi),\quad a=-\omega^2x$$

极值：$v_{\max}=A\omega$，$a_{\max}=\omega^2A$。

能量：

$$E=\frac12kA^2=\frac12mv^2+\frac12kx^2$$

任意位置速度：$v=\omega\sqrt{A^2-x^2}$，所以 $x=\frac A2$ 时 $v=\frac{\sqrt3}{2}A\omega$，不是一半。

单摆（$\theta<5^\circ$）：

$$T=2\pi\sqrt{\frac{l}{g}}$$

与摆球质量、振幅都无关，只跟摆长和 $g$ 有关。

对称性：关于平衡位置对称的两点速率相等、用时相等；平衡位置到 $\frac A2$ 用 $\frac{T}{12}$，$\frac A2$ 到 $A$ 用 $\frac{T}{6}$。

受迫振动频率等于驱动力频率；驱动频率等于固有频率时振幅最大，叫共振。

竖直弹簧振子：重力只把平衡位置下移 $x_0=\frac{mg}{k}$，$k$ 不变，所以 $T=2\pi\sqrt{\frac mk}$ 不变。

## 典型题

弹簧振子 $A=4\ \mathrm{cm}$，$T=0.4\ \mathrm{s}$，从平衡位置开始计时。

1. 走到 $x=2\ \mathrm{cm}$ 用多久？答 $\frac{T}{12}=\frac{0.4}{12}\approx0.033\ \mathrm{s}$
2. 此时速度多大？$\omega=\frac{2\pi}{T}=5\pi\ \mathrm{rad/s}$，$v=\frac{\sqrt3}{2}A\omega$，不要写 $\frac12A\omega$


### 补：同样是走 A/2，时间一样吗

弹簧振子周期 $T$、振幅 $A$。$t_1$＝从平衡位置到 $x=\frac A2$ 的最短时间，$t_2$＝从最大位移处到 $x=\frac A2$ 的最短时间（选 B，$t_1<t_2$）

- 平衡位置起：$x=A\sin\omega t$，$\sin\omega t=\frac12\Rightarrow \omega t_1=\frac\pi6\Rightarrow t_1=\frac{T}{12}$
- 最大位移起：$x=A\cos\omega t$，$\cos\omega t=\frac12\Rightarrow \omega t_2=\frac\pi3\Rightarrow t_2=\frac{T}{6}$
- $t_2=2t_1$，因为靠近平衡位置速度快、靠近端点速度趋零
- 坑：以为"都走 $\frac A2$ 距离，时间该相等"，把简谐运动当匀速


### 补：对称 + 分段计时，反求 A 和 T

弹簧振子，$O$ 为平衡位置，$a$、$b$ 关于 $O$ 对称，$ab=20\ \mathrm{cm}$，$bc=4.1\ \mathrm{cm}$。经 $a$ 向右 2 s 到 $b$，又 1 s 到 $c$ 且速度为零。

- 破题眼：$a,b$ 对称 → $a\to O$ 与 $O\to b$ 等时，各 1 s；而 $b\to c$ 也 1 s
- $c$ 速度为零 → $c$ 是端点。$O\to b$ 用 1 s、$b\to c$ 用 1 s，说明 $b$ 卡在相位 45° 处：$\frac{\sqrt2}{2}A=10$ → $A=10\sqrt2\approx14.1\ \mathrm{cm}$
- 45° 用 1 s → $\omega=\frac\pi4$ → $T=8\ \mathrm{s}$，$f=0.125\ \mathrm{Hz}$
- 17 s $=2T+1$：两个整周期回原地，再走 1 s 从 $a$ 到 $O$ → **位移 0**
- 路程：$2\times4A=80\sqrt2\approx113.1$，再加 $10$ → **约 $123\ \mathrm{cm}$**
- 坑：位移要带方向、路程才是累计长度；17 s 不能直接当"走了 3A"


### 补：B、C 为端点，从 B 起计时的表达式判断题

小球以 $O$ 为平衡位置在 $B$、$C$ 间振动，$BC=20\ \mathrm{cm}$，从 $B$ 开始计时，$t=0.5\ \mathrm{s}$ 首次到 $C$，$x=A\sin(\frac{2\pi}{T}t+\varphi_0)$（选 C）

- 振幅：$B,C$ 是两端，间距 20 → $A=10\ \mathrm{cm}$（B 错，把端点间距当振幅）
- 周期：$B\to C$ 是半个周期，$\frac T2=0.5$ → $T=1\ \mathrm{s}$（A 错，把半周期当周期）
- 初相：$t=0$ 在 $B$，$B$ 在正方向 → $x_0=+A$ → $\varphi_0=\frac\pi2$（C 对）
- $t=0.125\ \mathrm{s}=\frac T8$：$\theta=\frac\pi4+\frac\pi2=\frac{3\pi}4$，$x=10\cdot\frac{\sqrt2}2\approx7.07\ \mathrm{cm}$，不是 5 cm
- 反过来：$x=5\ \mathrm{cm}$ 需 $\theta=\frac{5\pi}6$，$t=\frac16\ \mathrm{s}$


### 补：只给三个时刻位移，多选振幅与周期

$t=0$ 时 $x=-0.1\ \mathrm{m}$，$t=\frac43\ \mathrm{s}$ 与 $t=4\ \mathrm{s}$ 时 $x=0.1\ \mathrm{m}$（多选，答 A、C）

- 振幅两种可能：$A=0.1$（$\pm0.1$ 是端点）或 $A=0.2$（$\pm0.1=\pm\frac A2$）
- $A=0.1$：$-A\to +A$ 是半周期，$\frac T2=\frac43\Rightarrow T=\frac83$；$t=4-\frac43=\frac83$ 恰好一个周期 → **A 对**
- $A=0.2$：$t=0$ 相位 $-\frac\pi6$，$t=\frac43$ 相位 $\frac{5\pi}6$，差 $\pi$ 也是半周期 → $T=\frac83$；$t=4$ 再转 $\frac32$ 圈落回 $\frac{5\pi}6$ → **C 对**
- $T=8$ 时 $t=\frac43$ 的 $\omega t=\frac\pi3$：$A=0.1$ 得 $-0.05$，$A=0.2$ 得 $0$，都对不上 $0.1$，B、D 排除
- 坑：默认 $A=0.1$，忘了它可能只是 $\frac A2$

## 自测

- 合上书，从 $F=-kx$ 一路推到 $T=2\pi\sqrt{m/k}$，中间不许跳
- 说出 $x=\frac A2$ 处 $v$ 为什么不是 $\frac12A\omega$
- 画出 $x$、$v$、$a$ 三条图，标清谁比谁超前 $\frac\pi2$

## 相关

- [返回章节](../README.md)
- [公式现推链条](../../公式记忆/公式现推链条/)

## 典型题：游船竖直浮动，舒服登船时间

振幅 $20\,\text{cm}$，周期 $6.0\,\text{s}$，最高点甲板与地面平齐，高度差不超过 $10\,\text{cm}$ 可登船，求一周期内可登船时间（选 B，2s）

- 翻译：最高点 $x=+20$ 时差为 0，船沉 10 cm 差就是 10 cm → 舒服区间 $+10\le x\le +20$，即 $\frac A2$ 到 $A$
- 时间：$A\to\frac A2$ 用 $\frac T6=1\,\text{s}$，一周期上下各一次 → $2\times1\,\text{s}=2\,\text{s}$
- 等价比值：占整个周期的三分之一，$\frac{6}{3}=2\,\text{s}$
- 坑：把"高度差不超过 10"读成 $10\sim30$，区间画错

## 典型题：整周期后同相 + 可能/一定

$T=12\,\text{s}$，$A=1.2\,\text{m}$，36 s 后向右偏 0.6 m，判断说法（选 C）

- $36=3T$ → 36 s 后与 $t=0$ 同相，故 $t=0$ 时 $x=+0.6=\frac A2$
- A 错：$t=0$ 不在平衡位置；B 错：$3T$ 路程 $=12A=14.4\,\text{m}\\neq7.2$
- 再走 $4\,\text{s}=\frac T3$：朝 $A$ 走到 $\frac{5\pi}{6}$ 仍在 $+\frac A2$；朝平衡走到 $\frac{3\pi}{2}$ 到 $-A$
- 未给速度方向 → 只能说"可能"到向左 1.2 m，选 C 不选 D
- 口诀："可能"= 方向未知，"一定"= 方向已知

### 代入 $x=A\sin(\omega t+\varphi)$ 的三步模板（以树梢题为例）

1. **定 $\omega$**：$\omega=\frac{2\pi}{T}=\frac{2\pi}{12}=\frac{\pi}{6}$
2. **定 $\varphi$**：用某时刻的位移代，$1.2\sin\varphi=0.6\Rightarrow\sin\varphi=\frac12\Rightarrow\varphi=\frac\pi6$ 或 $\frac{5\pi}{6}$
3. **代目标 $t$**：$\omega t=\frac{\pi}{6}\times4=\frac{2\pi}{3}$，两种 $\varphi$ 各算一遍
   - $\frac\pi6+\frac{2\pi}{3}=\frac{5\pi}{6}$ → $x=+0.6$
   - $\frac{5\pi}{6}+\frac{2\pi}{3}=\frac{3\pi}{2}$ → $x=-1.2$
4. **分辨 $\varphi$**：看 $v=A\omega\cos\varphi$ 的正负。没给速度方向，两个都留 → "可能"

> 要点：三角方程一解出两个角，物理上就是两个起始方向，不能只取一个。

### $A$、$\omega$、$\varphi$ 各自的来源

| 参数 | 谁定的 | 公式 | 变了会怎样 |
|---|---|---|---|
| $A$ | 初始条件 | $E=\frac12kA^2$ | 拉大一倍，振幅大一倍 |
| $\omega$ | 系统本身 | $\omega=\sqrt{k/m}$ | 与振幅无关，改振幅不改周期 |
| $\varphi$ | 初始条件 | 由 $x_0,v_0$ 共同定 | 决定起步位置与方向 |

- 一句话：$\omega$ 是系统的身份证，$A$ 和 $\varphi$ 是这一次运动的出发信息
- 圆上转圈只是数学写法，$\omega$ 的真正出处是 $k$ 和 $m$（单摆是 $g$ 和 $l$）
