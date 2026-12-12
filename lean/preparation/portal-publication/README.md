# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Breakdown of forced three-dimensional Navier–Stokes solutions on the torus

## Original statement

    For every viscosity $\nu>0$, exhibit an admissible periodic initial velocity $u_0$ and external force $f$ for which there is no global smooth periodic solution on the three-dimensional torus.
    
    Write $u_0(x)$ for the initial velocity, $f(x,t)$ for the external force, $u(x,t)\in\mathbb{R}^3$ for the velocity and $p(x,t)\in\mathbb{R}$ for the pressure. For $x\in\mathbb{R}^3$ and $t\ge 0$, the equations and initial condition are
    
    $$
    \partial_t u+(u\cdot\nabla_x)u=\nu\Delta_x u-\nabla_x p+f,\qquad
    \nabla_x\cdot u=0,\qquad u(x,0)=u_0(x).
    $$
    
    Here $\Delta_x$ is the spatial Laplacian applied to each velocity component. A global smooth solution has $u,p\in C^\infty(\mathbb{R}^3\times[0,\infty))$, with smoothness up to $t=0$.
    
    In the periodic setting $u$ and $p$ are both one-periodic in each spatial coordinate for every $t\ge 0$. The equations use their lifts from the torus $\mathbb{R}^3/\mathbb{Z}^3$.
    
    This statement is alternative D of the four alternatives in the Clay problem.

## Source or original work

    Charles L. Fefferman, Existence and Smoothness of the Navier–Stokes Equation, Clay Mathematics Institute, official problem description, alternative D, page 2.

## Definitions and assumptions

    The viscosity $\nu$ is a positive real number.
    
    The initial velocity $u_0:\mathbb{R}^3\to\mathbb{R}^3$ is smooth, divergence-free and one-periodic in each spatial coordinate. One-periodicity means invariance under each shift $x\mapsto x+e_j$ for $j=1,2,3$, where $e_j$ is the corresponding coordinate unit vector.
    
    The force $f:\mathbb{R}^3\times[0,\infty)\to\mathbb{R}^3$ is smooth and one-periodic in each spatial coordinate for every $t\ge 0$. For every spatial multi-index $\alpha$ and nonnegative integers $m,K$, a constant $C_{\alpha,m,K}$ satisfies
    $$
    \lvert\partial_x^\alpha\partial_t^m f(x,t)\rvert\le C_{\alpha,m,K}(1+t)^{-K}
    \quad\text{for all }x\in\mathbb{R}^3,\ t\ge 0.
    $$

## Source attribution

Authors: Charles L. Fefferman

Location: Page 2, alternative D, equations 1–3 and 8–11, with the pressure erratum on PDF page 6.

OpenAI, Finite Time Blowup for Navier–Stokes, Corollary 10.6, proves this periodic alternative with zero initial velocity and a smooth force of compact time support.

Previous manuscript commit: `8f50932196411e9704d64e2dc4977762fbc70637`

## 中文题名

带外力的三维 Navier–Stokes 周期解失效

## 中文题面

对每个黏性系数 $\nu>0$，构造满足下述条件的周期初始速度 $u_0$ 和外力 $f$，使得三维环面上不存在全局光滑周期解。

记 $u_0(x)$ 为初始速度，$f(x,t)$ 为外力，$u(x,t)\in\mathbb{R}^3$ 为速度，$p(x,t)\in\mathbb{R}$ 为压力。对 $x\in\mathbb{R}^3$ 和 $t\ge 0$，方程与初始条件为

$$
\partial_t u+(u\cdot\nabla_x)u=\nu\Delta_x u-\nabla_x p+f,\qquad
\nabla_x\cdot u=0,\qquad u(x,0)=u_0(x).
$$

其中 $\Delta_x$ 对速度的各分量施加空间拉普拉斯算子。全局光滑解满足 $u,p\in C^\infty(\mathbb{R}^3\times[0,\infty))$，光滑性包括 $t=0$。

周期情形要求 $u$ 与 $p$ 在每个 $t\ge 0$ 都对各空间坐标以一为周期。方程以它们从三维环面 $\mathbb{R}^3/\mathbb{Z}^3$ 提升到全空间后的函数书写。

这是克雷原题四个选项中的分支 D。

## 中文假设

黏性系数 $\nu$ 为正实数。

初始速度 $u_0:\mathbb{R}^3\to\mathbb{R}^3$ 光滑、无散，且对每个空间坐标以一为周期。这里的周期性是指对每个平移 $x\mapsto x+e_j$ 保持不变，其中 $j=1,2,3$，$e_j$ 是相应的坐标单位向量。

外力 $f:\mathbb{R}^3\times[0,\infty)\to\mathbb{R}^3$ 光滑，且对每个 $t\ge 0$ 都在各空间坐标上以一为周期。对每个空间多重指标 $\alpha$ 及非负整数 $m,K$，存在常数 $C_{\alpha,m,K}$，使得
$$
\lvert\partial_x^\alpha\partial_t^m f(x,t)\rvert\le C_{\alpha,m,K}(1+t)^{-K}
\quad(x\in\mathbb{R}^3,\ t\ge 0)
$$

## 中文来源说明

Charles L. Fefferman，《Navier–Stokes 方程的存在性与光滑性》，克雷数学研究所正式题目说明，第 2 页分支 D。
