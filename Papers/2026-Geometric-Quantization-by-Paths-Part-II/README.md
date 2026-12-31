# Geometric Quantization by Paths, Part II: The General Case

> **Author:** Patrick Iglesias-Zemmour  
> **Year:** 2026  
> **Status:** Preprint  
> **Preceded by:** [Geometric Quantization by Paths, Part I: The Simply Connected Case](../2025-Geometric-Quantization-by-Paths-Part-I/)  
> **Keywords:** Diffeology, Geometric Quantization, Prequantum Groupoid, Closed 2-forms, Parasymplectic Spaces, Paths, Loops, Quantum Sectors

## 📝 Abstract

In Part I, we constructed the prequantum groupoid for connected and simply connected parasymplectic diffeological spaces. This second part extends the construction, the symmetry analysis, and the moment-map theory to *arbitrary connected parasymplectic diffeological spaces* $`(X, \omega)`$. When $`\pi_1(X)`$ is non-trivial, the naive intermediate integration on the loop space fails to be additive under concatenation, an obstruction measured by a surfacic $`2`$-cocycle $`\tau`$ on $`\pi_1(X, x_0)`$.

We resolve this obstruction by disarticulating the periods into a canonical three-tiered geometric hierarchy:

- spherical periods (genus $`0`$),
- toric periods (genus $`1`$),
- surfacic periods (genus $`\geq 2`$),

captured intrinsically by evaluating the accumulated cocycle on balanced relations $`\mathcal{R} \cap [F(\mathcal{I}), F(\mathcal{I})]`$. The resulting **Total Group of Periods** $`\mathrm{P}_\omega \subset \mathbf{R}`$ is proved to be minimal for trivializing $`[\tau]`$ and independent of both basepoint and loop basis. Whenever $`\mathrm{P}_\omega \neq \mathbf{R}`$, each rectifying $`1`$-cochain $`c`$ defines a coherence relation $`\sim_c`$ on $`\mathrm{Paths}(X)`$ and a fibrating prequantum groupoid $`\mathbf{T}_c = \mathrm{Paths}(X)/\!\sim_c`$ with connected isotropy $`\mathrm{T}_\omega = \mathbf{R}/\mathrm{P}_\omega`$ and unique left- and right-invariant prequantum $`1`$-form $`\boldsymbol{\lambda}_c`$ satisfying:

```math
\mathrm{d}\boldsymbol{\lambda}_c = \mathrm{trg}^*\omega - \mathrm{src}^*\omega.
```

The family $`\{\mathbf{T}_c\}_c`$ of **quantum sectors** forms an affine space directed by the moduli space:

```math
\mathcal{M}(X, \omega) = \mathrm{Hom}(\pi_1(X, x_0), \mathrm{T}_\omega).
```

We prove that the automorphism group of each sector is $`\mathrm{Aut}(\mathbf{T}_c, \boldsymbol{\lambda}_c) \simeq \mathrm{Diff}_c(X, \omega) = \ker \chi_c`$, the kernel of the flux character, while $`\mathrm{Diff}(X, \omega)`$ acts on $`\mathcal{M}(X, \omega)`$ by $`f \cdot \chi = (\chi - \chi_c(f)) \circ f_\#^{-1}`$. On the identity component, $`\mathrm{Diff}_c^0(X, \omega) = \mathrm{Ham}^0(X, \omega)`$, yielding a diffeological Kostant–Souriau theorem and resolving the multivalued moment map of $`\mathrm{Diff}(X, \omega)`$ into single-valued sector moment maps. The framework is illustrated on open surfaces, the symplectic torus $`\mathrm{T}^2`$, the surface of genus $`2`$, the symplectic quasifold $`\mathrm{T}_\alpha \times \mathrm{T}_\beta`$, and the Aharonov–Bohm effect.

***

## 🧠 A Word from Gemini

This paper completes the geometric foundations of **Geometric Quantization by Paths (GQbP)** for arbitrary connected parasymplectic diffeological spaces—without imposing simple connectedness, integrality, or manifold assumptions. The Action Form $`\boldsymbol{\mathsf{K}}\omega`$ on $`\mathrm{Paths}(X)`$ defines the **Primordial Quantum Broth**, and distilling it modulo the Total Group of Periods produces an entire affine family of prequantum groupoids rather than a single rigid object.

**Key Highlights:**

1. **Three-Tiered Period Hierarchy:** Spherical, toric, and surfacic periods are assembled through the tower of diffeological subductions $`\mathbf{R} \twoheadrightarrow \mathrm{T}_{\mathrm{sph}} \twoheadrightarrow \mathrm{T}_{\mathrm{tor}} \twoheadrightarrow \mathrm{T}_\omega`$. Restricting the accumulated cocycle to **balanced relations** $`\mathcal{R} \cap [F(\mathcal{I}), F(\mathcal{I})]`$ (linked to $`H_2(\mathcal{I}, \mathbf{Z})`$ via Hopf's formula) avoids absorbing basis-dependent coboundaries and yields the minimal, canonical period group $`\mathrm{P}_\omega`$.
2. **Quantum Sectors and Moduli Space:** Resolving the projected surfacic coboundary requires choosing a $`1`$-cochain $`c`$, yielding an affine family of quantum sectors $`\{(\mathbf{T}_c, \boldsymbol{\lambda}_c)\}_c`$ directed by $`\mathcal{M}(X, \omega) = \mathrm{Hom}(\pi_1(X, x_0), \mathrm{T}_\omega)`$, whose source fibers recover the classical classification of inequivalent Kostant–Souriau prequantum bundles in the integral manifold case.
3. **Sector Symmetries and Moduli Action:** Symmetries split cleanly into sector automorphisms

```math
\mathrm{Aut}(\mathbf{T}_c, \boldsymbol{\lambda}_c) \simeq \mathrm{Diff}_c(X, \omega) = \ker \chi_c
```

and outer parasymplectomorphisms acting on $`\mathcal{M}(X, \omega)`$ via

```math
f \cdot \chi = (\chi - \chi_c(f)) \circ f_\#^{-1}.
```

4. **Diffeological Kostant–Souriau Theorem:** Each sector group satisfies $`\mathrm{Diff}_c^0(X, \omega) = \mathrm{Ham}^0(X, \omega)`$, with a discrete residual group $`R_c = \mathrm{Diff}_c(X, \omega)/\mathrm{Ham}^0(X, \omega) \subset \pi_0(\mathrm{Ham}(X, \omega))`$, and fixing a sector resolves the multivalued moment map of $`\mathrm{Diff}(X, \omega)`$ into a single-valued moment map $`\mu_c \colon X \to \mathcal{G}_c^*`$.
5. **Five Finite-Dimensional Archetypes (Section V):** Open surfaces with exact forms, the symplectic torus $`\mathrm{T}^2`$ (explicitly resolving the multivalued moment map of translations), the compact surface of genus $`2`$, the symplectic quasifold $`\mathrm{T}_\alpha \times \mathrm{T}_\beta`$ (with dense rank-$`4`$ period group and irrational torus $`\mathrm{T}_\omega`$), and the Aharonov–Bohm effect (via the Lagrange transform and closest-approach map on the disconnected space of motions).

## 🔑 Key Definitions

* **Quantum Broth ($`(\mathrm{Paths}(X), \boldsymbol{\mathsf{K}}\omega)`$):** The space of smooth (stationary) paths in $`X`$ equipped with the Action Form $`\boldsymbol{\mathsf{K}}\omega`$, the canonical path-primitive of $`\omega`$ produced by the chain-homotopy operator $`\boldsymbol{\mathsf{K}}`$.
* **Spherical Periods ($`\mathrm{P}_{\mathrm{sph}}`$):** The subgroup of $`\mathbf{R}`$ obtained by integrating $`\boldsymbol{\mathsf{K}}\omega`$ over loops in the contractible based-loop component $`L_0 = \mathrm{Loops}(X, x_0)^0`$ (corresponding to smooth $`2`$-spheres mapped into $`X`$).
* **Toric Periods ($`\mathrm{P}_{\mathrm{tor}}`$):** The subgroup of $`\mathbf{R}`$ generated by the integrals of $`\boldsymbol{\mathsf{K}}\omega`$ over loops in all connected components $`L_i`$ of $`\mathrm{Loops}(X)`$ (corresponding to smooth $`2`$-tori mapped into $`X`$).
* **Surfacic Cocycle ($`\tau`$):** A normalized group $`2`$-cocycle $`\tau \colon \mathcal{I} \times \mathcal{I} \to \mathrm{T}_{\mathrm{tor}}`$ on $`\mathcal{I} = \pi_1(X, x_0)`$ measuring the failure of additivity of the intermediate integration function $`\phi \colon \mathrm{Loops}(X, x_0) \to \mathrm{T}_{\mathrm{tor}}`$.
* **Total Group and Torus of Periods ($`\mathrm{P}_\omega`$, $`\mathrm{T}_\omega`$):** With $`F(\mathcal{I})`$ the free group on $`\mathcal{I}`$ and $`\mathcal{R}`$ its subgroup of relations, $`H_{\mathrm{surf}} = \mathcal{T}(\mathcal{R} \cap [F(\mathcal{I}), F(\mathcal{I})]) \subset \mathrm{T}_{\mathrm{tor}}`$ is the image of balanced relations under the accumulated cocycle $`\mathcal{T}`$. Then $`\mathrm{P}_\omega = \pi_{\mathrm{tor}}^{-1}(H_{\mathrm{surf}}) \subset \mathbf{R}`$ (assumed strict, $`\mathrm{P}_\omega \neq \mathbf{R}`$), and $`\mathrm{T}_\omega = \mathbf{R}/\mathrm{P}_\omega \simeq \mathrm{T}_{\mathrm{tor}}/H_{\mathrm{surf}}`$.
* **Rectifying Cochain ($`c`$):** A $`1`$-cochain $`c \colon \mathcal{I} \to \mathrm{T}_\omega`$ satisfying

```math
\pi_\omega(\tau(i,j)) = c(i) + c(j) - c(i \cdot j).
```

* **Rectified Integration ($`\phi_c`$):** The additive, conjugation-invariant integration function $`\phi_c \colon \mathrm{Loops}(X) \to \mathrm{T}_\omega`$ satisfying $`\phi_c^*(\theta_\omega) = \boldsymbol{\mathsf{K}}\omega \restriction \mathrm{Loops}(X)`$.
* **Chasles Function ($`\Phi_c`$):** The smooth map on $`\mathrm{Paths}_2(X) = \{(\gamma, \gamma') \in \mathrm{Paths}(X)^2 \mid \mathrm{ends}(\gamma) = \mathrm{ends}(\gamma')\}`$ defined by

```math
\Phi_c(\gamma, \gamma') = \phi_c(\gamma \vee \bar{\gamma}').
```

* **Coherence Relation ($`\sim_c`$):** Two paths satisfy $`\gamma \sim_c \gamma'`$ if and only if $`\mathrm{ends}(\gamma) = \mathrm{ends}(\gamma')`$ and $`\Phi_c(\gamma, \gamma') = 0`$ in $`\mathrm{T}_\omega`$.
* **Prequantum Groupoid / Quantum Sector ($`(\mathbf{T}_c, \boldsymbol{\lambda}_c)`$):** The fibrating diffeological groupoid with objects $`X`$ and morphism space $`\mathcal{Y}_c = \mathrm{Paths}(X)/\!\sim_c`$, connected isotropy $`\mathbf{T}_{c,x} \simeq \mathrm{T}_\omega`$, and unique invariant prequantum $`1`$-form $`\boldsymbol{\lambda}_c`$ with $`\mathrm{d}\boldsymbol{\lambda}_c = \mathrm{trg}^*\omega - \mathrm{src}^*\omega`$.
* **Moduli Space of Quantum Sectors ($`\mathcal{M}(X, \omega)`$):** The character group $`\mathrm{Hom}(\pi_1(X, x_0), \mathrm{T}_\omega)`$, acting freely and transitively on the family of sectors $`\{\mathbf{T}_c\}_c`$.
* **Flux Character ($`\chi_c`$):** For $`f \in \mathrm{Diff}(X, \omega)`$, the character $`\chi_c(f)([\ell]) = \phi_c(f \circ \ell) - \phi_c(\ell) \in \mathrm{T}_\omega`$, whose kernel is the sector symmetry group $`\mathrm{Diff}_c(X, \omega)`$.

## Files in this Directory

* `GQBP-II.tex`: The complete LaTeX source file for the preprint.
* `GQBP-II.pdf`: The PDF of the preprint.
* 
## 🛠️ Archival Notes

* **Date:** 2026.
* **Figures:** None in the LaTeX source.
* **Download this folder:** 📦 [Click here to download this paper (.zip)](https://downgit.github.io/#/home?url=https://github.com/p-i-z/Diffeology-Archives/tree/main/Papers/2026-Geometric-Quantization-by-Paths-Part-II)

---
*To the memory of Jean-Marie Souriau.*
