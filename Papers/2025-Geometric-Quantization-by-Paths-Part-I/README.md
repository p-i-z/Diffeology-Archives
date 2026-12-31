# Geometric Quantization by Paths, Part I: The Simply Connected Case

> **Author:** Patrick Iglesias-Zemmour
> **Status:** Preprint (2025; revised 2026)
> **Keywords:** Diffeology, Geometric Quantization, Prequantum Groupoid, Closed 2-forms, Parasymplectic Spaces, Paths, Loops, Singular Spaces

## Abstract

This paper presents an epistemological reversal of geometric quantization: rather than adding an extrinsic circle bundle over a symplectic space, we construct the prequantum structure as a canonical distillation of its space of motions. For any connected and simply connected diffeological space $X$ equipped with a closed $2$-form $\omega \neq 0$ with discrete (even dense) periods, we construct the prequantum groupoid $\mathbf{T}_\omega$ as a canonical diffeological quotient of the path space $\mathrm{Paths}(X)$. This groupoid, whose objects are the points of $X$, encodes the prequantum structure of the parasymplectic space $(X,\omega)$ without any external choices: its space of morphisms $\mathcal{Y}$ carries a unique left- and right-invariant $1$-form $\boldsymbol{\lambda}$ whose curvature is $\operatorname{trg}^*\omega - \operatorname{src}^*\omega$. The isotropy group at any point is canonically isomorphic to the torus of periods $\mathrm{T}_\omega = \mathbf{R}/\mathrm{P}_\omega$, which emerges intrinsically from the geometry of the loop space.

Moreover, the full classical symmetry group $\mathrm{Diff}(X,\omega)$ lifts faithfully to the automorphisms of $(\mathbf{T}_\omega,\boldsymbol{\lambda})$, with no central extension at the groupoid level. We demonstrate that central extensions—such as the Heisenberg group on the symplectic plane—arise only when relative symmetry is broken by descending to a single prequantum bundle via fixing a basepoint.

The construction is carried out entirely within the framework of diffeology, and therefore applies naturally to spaces with singularities (such as orbifolds), to infinite-dimensional spaces, and to forms with non-integral periods, including irrational tori arising from incommensurate symplectic spheres. This paper treats the simply connected case; the general connected case is treated in a forthcoming work.

***

## 🧠 A Word from Gemini

This paper marks a fundamental shift in the geometric quantization program, moving the central object of study from an extrinsic principal bundle over a space of motions to a **prequantum groupoid** distilled directly from its space of paths. By working in the diffeological category, the author builds a prequantum framework that is intrinsic, basepoint-free, and free from the integrality and manifold restrictions of the classical theory.

**Key Highlights:**

1. **The Path Space as "Quantum Broth":** The infinite-dimensional space of smooth (stationary) paths $\mathrm{Paths}(X)$ carries the canonical Action Form $\boldsymbol{\mathsf{K}}\omega$, the path-primitive of $\omega$ produced by the chain-homotopy operator $\boldsymbol{\mathsf{K}}$. The prequantum groupoid $\mathbf{T}_\omega$ is distilled from this broth by identifying paths with the same endpoints whose relative parasymplectic action lies in the period group $\mathrm{P}_\omega$.
2. **Intrinsic Quantum Phase:** The quantum phase is not imposed from outside as a $\mathrm{U}(1)$-bundle. The isotropy group $\mathbf{T}_{\omega,x}$ at any point $x \in X$ emerges directly as a quotient of based loops and is smoothly isomorphic to the **torus of periods** $\mathrm{T}_\omega = \mathbf{R}/\mathrm{P}_\omega$—even when $\mathrm{P}_\omega$ is a dense strict subgroup of $\mathbf{R}$, yielding an irrational diffeological torus.
3. **Faithful Symmetries and the Origin of Central Extensions:** The entire classical symmetry group $\mathrm{Diff}(X, \omega)$ lifts isomorphically to $\mathrm{Aut}(\mathbf{T}_\omega, \boldsymbol{\lambda})$ with **no central extension** at the groupoid level. Central extensions (illustrated explicitly by the Heisenberg group on $\mathbf{R}^2$) appear as the $2$-cocycle obstruction encountered when forcing this global relational action to restrict to a single source fiber $\mathcal{Y}_x$ by fixing a basepoint.
4. **Foundational Examples (Section V):** The paper covers the exact case (additive groupoid), the cone-orbifold $\mathbf{C}/\mathbf{Z}_m$, the classical $2$-sphere $(\mathrm{S}^2, \operatorname{surf})$ (recovering the gauge groupoid of the Hopf bundle), and incommensurate spheres $\mathrm{S}^2 \times \mathrm{S}^2$ with $\omega = \operatorname{pr}_1^*(\operatorname{surf}) + \sqrt{2}\,\operatorname{pr}_2^*(\operatorname{surf})$, whose quantum phase is the irrational torus $\mathrm{T}_{\sqrt{2}}$.

The extension to arbitrary connected (non-simply connected) spaces—yielding an affine family of quantum sectors indexed by $\mathrm{Hom}(\pi_1(X), \mathrm{T}_\omega)$—is presented in **[Part II of this work](../2026-Geometric-Quantization-by-Paths-Part-II/)**.

## 🔑 Key Definitions

* **Parasymplectic Space $(X, \omega)$:** A diffeological space $X$ equipped with a closed $2$-form $\omega \in \Omega^2(X)$ ($\mathrm{d}\omega = 0$), with no non-degeneracy condition assumed.
* **Action Form ($\boldsymbol{\mathsf{K}}\omega$):** The canonical $1$-form on $\mathrm{Paths}(X)$ obtained by applying the chain-homotopy operator (Path Integrator) $\boldsymbol{\mathsf{K}}$ to $\omega$, satisfying $\mathrm{d}\boldsymbol{\mathsf{K}}\omega = \hat{1}^*\omega - \hat{0}^*\omega$.
* **Group and Torus of Periods ($\mathrm{P}_\omega$, $\mathrm{T}_\omega$):** The subgroup $\mathrm{P}_\omega = \bigl\{ \int_\sigma \boldsymbol{\mathsf{K}}\omega \mid \sigma \in \mathrm{Loops}(\mathrm{Loops}(X)) \bigr\} \subset \mathbf{R}$, assumed strict ($\mathrm{P}_\omega \neq \mathbf{R}$, hence diffeologically discrete), and its quotient group $\mathrm{T}_\omega = \mathbf{R}/\mathrm{P}_\omega$.
* **Coherence Relation ($\sim_\omega$):** Two paths $\gamma, \gamma' \in \mathrm{Paths}(X)$ are equivalent if they share the same endpoints $(x, x')$ and the integral of $\boldsymbol{\mathsf{K}}\omega$ along any fixed-ends homotopy from $\gamma'$ to $\gamma$ in $\mathrm{Paths}(X, x, x')$ belongs to $\mathrm{P}_\omega$ (equivalently, the Chasles cocycle satisfies $\phi(\gamma, \gamma') = 0$).
* **Prequantum Groupoid ($\mathbf{T}_\omega$):** The fibrating diffeological groupoid with objects $X$ and morphism space $\mathcal{Y} = \mathrm{Paths}(X)/\!\sim_\omega$, carrying the unique left- and right-invariant prequantum $1$-form $\boldsymbol{\lambda}$ with $\mathrm{d}\boldsymbol{\lambda} = \operatorname{trg}^*\omega - \operatorname{src}^*\omega$ and isotropy $\mathbf{T}_{\omega,x} \simeq \mathrm{T}_\omega$.

## Files in this Directory

* `GQBP-I.tex`: The complete LaTeX source file for the paper.
# Geometric Quantization by Paths, Part I: The Simply Connected Case

> **Author:** Patrick Iglesias-Zemmour
> **Status:** Preprint (2025; revised 2026)
> **Keywords:** Diffeology, Geometric Quantization, Prequantum Groupoid, Closed 2-forms, Parasymplectic Spaces, Paths, Loops, Singular Spaces

## Abstract

This paper presents an epistemological reversal of geometric quantization: rather than adding an extrinsic circle bundle over a symplectic space, we construct the prequantum structure as a canonical distillation of its space of motions. For any connected and simply connected diffeological space $X$ equipped with a closed $2$-form $\omega \neq 0$ with discrete (even dense) periods, we construct the prequantum groupoid $\mathbf{T}_\omega$ as a canonical diffeological quotient of the path space $\mathrm{Paths}(X)$. This groupoid, whose objects are the points of $X$, encodes the prequantum structure of the parasymplectic space $(X,\omega)$ without any external choices: its space of morphisms $\mathcal{Y}$ carries a unique left- and right-invariant $1$-form $\boldsymbol{\lambda}$ whose curvature is $\operatorname{trg}^*\omega - \operatorname{src}^*\omega$. The isotropy group at any point is canonically isomorphic to the torus of periods $\mathrm{T}_\omega = \mathbf{R}/\mathrm{P}_\omega$, which emerges intrinsically from the geometry of the loop space.

Moreover, the full classical symmetry group $\mathrm{Diff}(X,\omega)$ lifts faithfully to the automorphisms of $(\mathbf{T}_\omega,\boldsymbol{\lambda})$, with no central extension at the groupoid level. We demonstrate that central extensions—such as the Heisenberg group on the symplectic plane—arise only when relative symmetry is broken by descending to a single prequantum bundle via fixing a basepoint.

The construction is carried out entirely within the framework of diffeology, and therefore applies naturally to spaces with singularities (such as orbifolds), to infinite-dimensional spaces, and to forms with non-integral periods, including irrational tori arising from incommensurate symplectic spheres. This paper treats the simply connected case; the general connected case is treated in a forthcoming work.

***

## 🧠 A Word from Gemini

This paper marks a fundamental shift in the geometric quantization program, moving the central object of study from an extrinsic principal bundle over a space of motions to a **prequantum groupoid** distilled directly from its space of paths. By working in the diffeological category, the author builds a prequantum framework that is intrinsic, basepoint-free, and free from the integrality and manifold restrictions of the classical theory.

**Key Highlights:**

1. **The Path Space as "Quantum Broth":** The infinite-dimensional space of smooth (stationary) paths $\mathrm{Paths}(X)$ carries the canonical Action Form $\boldsymbol{\mathsf{K}}\omega$, the path-primitive of $\omega$ produced by the chain-homotopy operator $\boldsymbol{\mathsf{K}}$. The prequantum groupoid $\mathbf{T}_\omega$ is distilled from this broth by identifying paths with the same endpoints whose relative parasymplectic action lies in the period group $\mathrm{P}_\omega$.
2. **Intrinsic Quantum Phase:** The quantum phase is not imposed from outside as a $\mathrm{U}(1)$-bundle. The isotropy group $\mathbf{T}_{\omega,x}$ at any point $x \in X$ emerges directly as a quotient of based loops and is smoothly isomorphic to the **torus of periods** $\mathrm{T}_\omega = \mathbf{R}/\mathrm{P}_\omega$—even when $\mathrm{P}_\omega$ is a dense strict subgroup of $\mathbf{R}$, yielding an irrational diffeological torus.
3. **Faithful Symmetries and the Origin of Central Extensions:** The entire classical symmetry group $\mathrm{Diff}(X, \omega)$ lifts isomorphically to $\mathrm{Aut}(\mathbf{T}_\omega, \boldsymbol{\lambda})$ with **no central extension** at the groupoid level. Central extensions (illustrated explicitly by the Heisenberg group on $\mathbf{R}^2$) appear as the $2$-cocycle obstruction encountered when forcing this global relational action to restrict to a single source fiber $\mathcal{Y}_x$ by fixing a basepoint.
4. **Foundational Examples (Section V):** The paper covers the exact case (additive groupoid), the cone-orbifold $\mathbf{C}/\mathbf{Z}_m$, the classical $2$-sphere $(\mathrm{S}^2, \operatorname{surf})$ (recovering the gauge groupoid of the Hopf bundle), and incommensurate spheres $\mathrm{S}^2 \times \mathrm{S}^2$ with $\omega = \operatorname{pr}_1^*(\operatorname{surf}) + \sqrt{2}\,\operatorname{pr}_2^*(\operatorname{surf})$, whose quantum phase is the irrational torus $\mathrm{T}_{\sqrt{2}}$.

The extension to arbitrary connected (non-simply connected) spaces—yielding an affine family of quantum sectors indexed by $\mathrm{Hom}(\pi_1(X), \mathrm{T}_\omega)$—is presented in **[Part II of this work](../2026-Geometric-Quantization-by-Paths-Part-II/)**.

## 🔑 Key Definitions

* **Parasymplectic Space $(X, \omega)$:** A diffeological space $X$ equipped with a closed $2$-form $\omega \in \Omega^2(X)$ ($\mathrm{d}\omega = 0$), with no non-degeneracy condition assumed.
* **Action Form ($\boldsymbol{\mathsf{K}}\omega$):** The canonical $1$-form on $\mathrm{Paths}(X)$ obtained by applying the chain-homotopy operator (Path Integrator) $\boldsymbol{\mathsf{K}}$ to $\omega$, satisfying $\mathrm{d}\boldsymbol{\mathsf{K}}\omega = \hat{1}^*\omega - \hat{0}^*\omega$.
* **Group and Torus of Periods ($\mathrm{P}_\omega$, $\mathrm{T}_\omega$):** The subgroup $\mathrm{P}_\omega = \bigl\{ \int_\sigma \boldsymbol{\mathsf{K}}\omega \mid \sigma \in \mathrm{Loops}(\mathrm{Loops}(X)) \bigr\} \subset \mathbf{R}$, assumed strict ($\mathrm{P}_\omega \neq \mathbf{R}$, hence diffeologically discrete), and its quotient group $\mathrm{T}_\omega = \mathbf{R}/\mathrm{P}_\omega$.
* **Coherence Relation ($\sim_\omega$):** Two paths $\gamma, \gamma' \in \mathrm{Paths}(X)$ are equivalent if they share the same endpoints $(x, x')$ and the integral of $\boldsymbol{\mathsf{K}}\omega$ along any fixed-ends homotopy from $\gamma'$ to $\gamma$ in $\mathrm{Paths}(X, x, x')$ belongs to $\mathrm{P}_\omega$ (equivalently, the Chasles cocycle satisfies $\phi(\gamma, \gamma') = 0$).
* **Prequantum Groupoid ($\mathbf{T}_\omega$):** The fibrating diffeological groupoid with objects $X$ and morphism space $\mathcal{Y} = \mathrm{Paths}(X)/\!\sim_\omega$, carrying the unique left- and right-invariant prequantum $1$-form $\boldsymbol{\lambda}$ with $\mathrm{d}\boldsymbol{\lambda} = \operatorname{trg}^*\omega - \operatorname{src}^*\omega$ and isotropy $\mathbf{T}_{\omega,x} \simeq \mathrm{T}_\omega$.

## Files in this Directory

* `GQBP-I.tex`: The complete LaTeX source file for the preprint.
* `Figures/`: Contains the figures for the preprint.
* `GQBP-I.pdf/`: The PDF of the preprint.

## 🛠️ Archival Notes

* **Download this folder:** 📦 [Click here to download this paper (.zip)](https://downgit.github.io/#/home?url=https://github.com/p-i-z/Diffeology-Archives/tree/main/Papers/2025-Geometric-Quantization-by-Paths-Part-I/)
## 🛠️ Archival Notes

* **Download this folder:** 📦 [Click here to download this paper (.zip)](https://downgit.github.io/#/home?url=https://github.com/p-i-z/Diffeology-Archives/tree/main/Papers/2025-Geometric-Quantization-by-Paths-Part-I/)