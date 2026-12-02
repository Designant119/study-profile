数学/数列：补对数型递推变式

## 典型题：分式递推 + 不动点，凑等差

$a_{n+1}=\dfrac{1+a_n}{3-a_n},\ a_1=0$
(1) 求 $a_2,a_3$；(2) 是否存在 $\lambda$，使 $\left\{\dfrac{1}{a_n-\lambda}\right\}$ 为等差数列

**答**：$a_2=\frac13$，$a_3=\frac12$；存在，$\lambda=1$，公差 $-\frac12$

### (1) 直接代
$$a_2=\frac{1+0}{3-0}=\frac13,\qquad a_3=\frac{1+\frac13}{3-\frac13}=\frac12$$

### (2) 不动点法
把递推看成 $f(x)=\dfrac{1+x}{3-x}$，找"不动点"即 $x=f(x)$：
$$\lambda=\frac{1+\lambda}{3-\lambda}\Rightarrow\lambda^2-2\lambda+1=0\Rightarrow(\lambda-1)^2=0\Rightarrow\lambda=1$$

验证：
$$a_{n+1}-1=\frac{2(a_n-1)}{a_n-3}\ \Rightarrow\ \frac{1}{a_{n+1}-1}=\frac{a_n-3}{2(a_n-1)}=-\frac12+\frac{1}{a_n-1}$$
所以 $\left\{\frac{1}{a_n-1}\right\}$ 是公差 $-\frac12$、首项 $-1$ 的等差数列：$-1,-\frac32,-2,\dots$

顺手求通项：$\frac{1}{a_n-1}=-\frac{n+1}{2}\Rightarrow a_n=\frac{n-1}{n+1}$（代 $n=1,2,3$ 得 $0,\frac13,\frac12$ ✓）

### 坑
- 拿 $a_1,a_2,a_3$ 硬凑 $\lambda$，遇到 $a_1-\lambda=0$ 就崩
- 证完等差忘了验首项，方向错也不知道
- 这题的 $\lambda$ 是**重根**不动点，只有一个候选，别以为"没有别的可能"是胡说
