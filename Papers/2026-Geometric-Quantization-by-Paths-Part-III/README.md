# Geometric Quantization by Paths, Part III: The Threshold of Analysis and the Metaplectic Anomaly

> **Author:** Patrick Iglesias-Zemmour  
> **Year:** 2026  
> **Status:** Preprint  
> **Preceded by:** [Geometric Quantization by Paths, Part II: The General Case](../2026-Geometric-Quantization-by-Paths-Part-II/)  
> **Keywords:** Diffeology, Geometric Quantization, Prequantum Groupoid, Metaplectic Group, Half-Densities, Harmonic Oscillator, Bargmann–Fock Projector

## 📝 Abstract

In Parts I and II, we constructed the prequantum groupoid $`\mathbf{T}_\omega`$ (and, in the general connected case, the affine family of quantum sectors $`\{\mathbf{T}_c\}_c`$) directly from the diffeological path space $`\mathrm{Paths}(X)`$ of a parasymplectic space $`(X, \omega)`$. In this third part, we cross the *Threshold of Analysis* and calibrate the framework on the $`n`$-dimensional isotropic harmonic oscillator on $`X = \mathbf{C}^n`$.

Reducing the intrinsic additive groupoid by fusion modulo Planck's quantum $`h\mathbf{Z}`$, we construct the intrinsic convolution $`*`$-algebra $`\mathcal{A}_\omega`$ of Schwartz-class symplectic half-densities on the morphism space $`\mathcal{Y}`$, requiring no external measure on $`X`$ and carrying a strict, anomaly-free action of $`\mathrm{Diff}(X, \omega)`$ by $`*`$-algebra automorphisms. We exhibit an explicit gauge-invariant Bargmann–Fock projector $`\Pi_{\mathrm{hol}}`$, a smooth self-adjoint idempotent multiplier on the fundamental Fourier ideal $`\mathcal{A}_\omega^{(-1)}`$, which carves out the polarized corner $`*`$-subalgebra:

```math
\mathcal{A}_P = \Pi_{\mathrm{hol}} * \mathcal{A}_\omega^{(-1)} * \Pi_{\mathrm{hol}}
```

and connects it explicitly to its right $`*`$-representation on the holomorphic half-form Hilbert space $`\mathcal{H}_P`$.

Whereas $`\mathbf{T}_\omega`$ and $`\mathcal{A}_\omega`$ remain strictly anomaly-free, passing to the polarized half-form factor $`K_P^{1/2}`$ forces the rotation flow to act through the metaplectic double cover:

```math
\mathrm{Mp}(2n, \mathbf{R}) \longrightarrow \mathrm{Sp}(2n, \mathbf{R}),
```

yielding the exact spectrum $`E = \hbar\bigl(\sum_{k=1}^n n_k + n/2\bigr)`$ and the Maslov phase $`(-1)^n`$ as geometric invariants of the polarized screen. We also record the structural limits of extending this analytical step to general parasymplectic diffeological spaces.

***

## 🧠 A Word from Gemini

This paper addresses the transition from the prequantum geometry of the groupoid to the spectral analysis of quantum mechanics, calibrated on the $`n`$-dimensional isotropic harmonic oscillator on $`X = \mathbf{C}^n`$ (with $`z_k = q_k - i p_k`$ and $`\omega = \sum_{k=1}^n \mathrm{d}p_k \wedge \mathrm{d}q_k = \frac{i}{2}\sum_{k=1}^n \mathrm{d}z_k \wedge \mathrm{d}\bar{z}_k`$).

**Key Highlights:**

1. **Intrinsic Convolution $`*`$-Algebra via Half-Densities:** Reducing the additive groupoid of $`(\mathbf{C}^n, \omega)`$ by fusion modulo $`h\mathbf{Z}`$ yields the phase circle $`\mathrm{T}_{\mathrm{quant}} = \mathbf{R}/h\mathbf{Z}`$ of Haar volume $`h`$. On $`\mathcal{Y} \simeq \mathbf{C}^n \times (\mathbf{R}/h\mathbf{Z}) \times \mathbf{C}^n`$, the Schwartz-class symplectic half-density algebra $`\mathcal{A}_\omega`$ carries a canonical convolution product (with the factor $`h`$ coming from integration over the phase fiber $`F_\tau`$) and decomposes into orthogonal Fourier ideals $`\mathcal{A}_\omega^{(m)}`$. Because real half-densities $`\sqrt{\mathrm{vol}_\omega}`$ are strictly invariant under $`\mathrm{Diff}(X, \omega)`$, the algebra $`\mathcal{A}_\omega`$ has **no metaplectic anomaly**.
2. **Explicit Bridge from Groupoid Algebra to Polarized Hilbert Space:** The gauge-invariant Bargmann–Fock kernel $`\Pi_{\mathrm{hol}}`$ acts as a self-adjoint idempotent multiplier on the fundamental ideal $`\mathcal{A}_\omega^{(-1)}`$ (mode $`m = -1`$, matching $`\nabla_v = \mathrm{d}_v - \frac{i}{\hbar}\alpha(v)`$), carving out $`\mathcal{A}_P = \Pi_{\mathrm{hol}} * \mathcal{A}_\omega^{(-1)} * \Pi_{\mathrm{hol}}`$ with a right $`*`$-representation $`\rho`$ on the holomorphic half-form Hilbert space $`\mathcal{H}_P`$.
3. **Exact Separation of Roles for the Metaplectic Anomaly:** Under the rotation flow $`R_t(z) = e^{it}z`$, the half-form factor $`\sqrt{\mathrm{vol}_{\mathrm{hol}}}`$ picks up the phase $`e^{int/2}`$. Inside the intertwining identity

```math
\rho(\hat{R}_{-t}^*\Psi) = U(t)\,\rho(\Psi)\,U(t)^{-1},
```

this global phase cancels out on $`\mathcal{A}_P`$, while surviving on the implementing unitary operators $`U(t) = R_{-t}^*`$ on $`\mathcal{H}_P`$. In the $`\mathrm{U}(n)`$-invariant gauge, $`\hat{H} = -i\hbar\mathcal{L}_{\xi_H}`$ gives $`\mathcal{L}_{\xi_H}\sqrt{\mathrm{vol}_{\mathrm{hol}}} = \frac{in}{2}\sqrt{\mathrm{vol}_{\mathrm{hol}}}`$, producing the exact spectrum $`E = \hbar\bigl(\sum_{k=1}^n n_k + n/2\bigr)`$ and the Maslov phase $`(-1)^n`$ after a full period $`t = 2\pi`$.
4. **Honest Scope and Limits:** The calibration relies on the Kähler structure of $`\mathbf{C}^n`$, complexification of the tangent bundle, and Cauchy–Riemann holomorphicity—tools not available on general parasymplectic diffeological spaces. Extending this analytical threshold beyond smooth Kähler spaces remains an open problem.

## 🔑 Key Definitions

* **Reduced Groupoid ($`\mathbf{T}_\omega`$) & Phase Circle ($`\mathrm{T}_{\mathrm{quant}}`$):** The additive groupoid over $`X = \mathbf{C}^n`$ reduced by fusion modulo $`h\mathbf{Z}`$, with morphism space $`\mathcal{Y} \simeq \mathbf{C}^n \times (\mathbf{R}/h\mathbf{Z}) \times \mathbf{C}^n`$ and prequantum $`1`$-form $`\boldsymbol{\lambda} = \mathrm{pr}_3^*(\alpha) - \mathrm{pr}_1^*(\alpha) - \mathrm{pr}_2^*(\mathrm{d}\tau)`$, where $`\alpha = \frac{i}{4}\sum_{k=1}^n(z_k\,\mathrm{d}\bar{z}_k - \bar{z}_k\,\mathrm{d}z_k)`$.
* **Intrinsic Algebra ($`\mathcal{A}_\omega`$):** The associative $`*`$-algebra of Schwartz-class (in $`z, z'`$) sections of $`\mathrm{src}^*(\mathrm{Vol}^{1/2}(X)) \otimes \mathrm{trg}^*(\mathrm{Vol}^{1/2}(X))`$ over $`\mathcal{Y}`$, trivialized by the strictly invariant real Liouville half-density $`\sqrt{\mathrm{vol}_\omega}`$. Its fundamental two-sided ideal $`\mathcal{A}_\omega^{(-1)}`$ consists of mode $`m = -1`$ amplitudes $`e^{-i\tau/\hbar}K(z, z')`$.
* **Bargmann–Fock Projector ($`\Pi_{\mathrm{hol}}`$):** The smooth, $`\mathbf{C}^n \rtimes \mathrm{U}(n)`$-invariant, self-adjoint idempotent multiplier on $`\mathcal{A}_\omega^{(-1)}`$ given by

```math
\Pi_{\mathrm{hol}}(z, \tau, z') = \frac{e^{-i\tau/\hbar}}{h^{n+1}} \exp\!\left( \frac{\bar{z}\cdot z'}{2\hbar} - \frac{|z|^2 + |z'|^2}{4\hbar} \right) \sqrt{\mathrm{vol}_\omega}\big|_z \otimes \sqrt{\mathrm{vol}_\omega}\big|_{z'}.
```

* **Holomorphic Half-Form Bundle ($`K_P^{1/2}`$) & Polarized Hilbert Space ($`\mathcal{H}_P`$):** The square root of $`K_P = \Lambda^{n,0}T^*X`$, entering the tensor factorization $`\mathrm{Vol}^{1/2}(X) \otimes \mathbf{C} \cong K_P^{1/2} \otimes \overline{K}_P^{1/2}`$. Polarized states are square-integrable sections $`\Psi = e^{-\sum_{k=1}^n |z_k|^2/4\hbar}\,\psi(z)\,\sqrt{\mathrm{vol}_{\mathrm{hol}}}`$ with $`\psi`$ holomorphic; the ground state corresponds to $`\psi = 1`$.
* **Quantum Hamiltonian ($`\hat{H}`$):** In the $`\mathrm{U}(n)`$-invariant gauge, $`\hat{H} = -i\hbar\nabla_{\xi_H} + H = -i\hbar\mathcal{L}_{\xi_H}`$ acting on $`L \otimes K_P^{1/2}`$, coinciding with the infinitesimal generator of $`U(t) = R_{-t}^*`$ on $`\mathcal{H}_P`$.

## Files in this Directory

* `GQBP-III.tex`: The complete LaTeX source file for the preprint.
* `GQBP-III.pdf`: The PDF of the preprint.

## 🛠️ Archival Notes

* **Date:** January 2026 (revised December 2026).
* **Figures:** None in the LaTeX source.
* **Download this folder:** 📦 [Click here to download this paper (.zip)](https://downgit.github.io/#/home?url=https://github.com/p-i-z/Diffeology-Archives/tree/main/Papers/2026-Geometric-Quantization-by-Paths-Part-III)

---
*To the memory of Jean-Marie Souriau.*