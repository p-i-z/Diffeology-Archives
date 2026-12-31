# Foliages and Noncommutative Geometry

> **Author:** Patrick Iglesias-Zemmour  
> **Year:** 2026  
> **Status:** Preprint / Draft  
> **Completes the trilogy with:** *Noncommutative Geometry and Diffeology: The Case of Orbifolds* (with J.-P. Laffineur, JNCG 2018) and *Quasifolds, Diffeology and Noncommutative Geometry* (with E. Prato, JNCG 2021)

## 📝 Abstract

This paper introduces the category of **foliages**, a full subcategory $`\{\text{Foliages}\}`$ of $`\{\text{Diffeology}\}`$ sitting strictly above second countable quasifolds, and proves that its objects are precisely, up to diffeomorphism, the spaces of leaves of regular foliations on nonempty second countable Hausdorff manifolds.

The work establishes an **unconditional descent theorem** for differential forms on any foliage $`X`$ with foliage atlas $`(\mathcal{F}, \mathcal{P})`$ and nebula $`\mathcal{N}`$ via a Baire-category argument: pullback along evaluation $`\mathrm{ev} : \mathcal{N} \to X`$ yields an isomorphism of cochain complexes

$`
\Omega^*(X) \cong \Omega^*(\mathcal{N})^{\mathcal{P}}
`$

between the diffeological de Rham complex of $`X`$ and the complex of $`\mathcal{P}`$-invariant forms on $`\mathcal{N}`$. This identifies $`\Omega^*(X)`$ with the basic complex of a regular foliation without requiring Hausdorffness, quasi-analyticity, or an ambient foliated manifold, and characterizes symplectically generated parasymplectic leaf spaces (such as spaces of Reeb characteristics and oriented geodesic trajectories).

Passing to the étale structure groupoid $`\mathbf{G}`$ of a **quasi-analytic** foliage atlas, the paper extends the $`\mathbf{C}^*`$-algebra and Muhly–Renault–Williams Morita-equivalence framework from orbifolds and quasifolds to foliages. For oriented quasi-analytic $`n`$-foliages—and automatically for symplectically generated $`2m`$-foliages—the convolution differential graded algebra $`(\Omega_c^*(\mathbf{G}), *, \mathrm{d})`$ pairs directly with diffeological forms to produce:

- canonical Morita-compatible lower-semicontinuous semifinite traces $`\tilde{\tau}_\mu`$ on $`\mathfrak{A}(\mathbf{G})_+`$, and
- canonical Morita-invariant linear maps into periodic cyclic cohomology:

$`
\mathrm{H}_{\mathrm{dR}}^{n-p}(X) \longrightarrow \mathrm{HP}^{p \bmod 2}\!\big(\mathcal{C}_c^\infty(\mathbf{G})\big) \qquad (0 \le p \le n).
`$

These constructions are worked out explicitly for the space of oriented geodesic trajectories $`\mathrm{Geod}(\mathrm{T}^2) \simeq (\mathbf{R} \times \mathrm{S}^1)/\mathbf{Z}^2`$ of the flat $`2`$-torus, yielding the Liouville trace, an odd cyclic $`1`$-cocycle, and Connes's twisted transverse fundamental class.

Finally, two elementary $`1`$-dimensional counterexamples delimit the exact boundary of diffeological invariance beyond quasifolds, leading to an intrinsic classification of foliage atlases into sets of **foliage structures** $`\mathrm{Struct}_{\mathrm{ex}}(X)`$, $`\mathrm{Struct}_{\mathrm{qa}}(X)`$, and $`\mathrm{Struct}_{\mathrm{qa}}^{\mathrm{or}}(X)`$.

## 🧠 A Word from Gemini

This paper closes a loop opened in 1983 with the Donato–Iglesias study of the irrational torus $`\mathrm{T}_\alpha`$, as well as the trilogy on orbifolds (2018) and quasifolds (2021). From the perspective of differential geometry, its guiding thesis is that the obstacle to treating spaces of leaves geometrically was local Euclidean modeling rather than geometry itself: inside $`\{\text{Diffeology}\}`$, the leaf space stays a primary commutative geometric space, and Connes's $`\mathbf{C}^*`$-algebra, semifinite traces, and cyclic cocycles emerge as derived algebraic invariants.

Key points:

1. **Intrinsic characterization & realization:** A nonempty diffeological space is an $`n`$-foliage if and only if it is diffeomorphic to the space of leaves of a regular codimension-$`n`$ foliation on a nonempty second countable Hausdorff $`(n+2)`$-manifold (connected if and only if $`X`$ is connected). Realizing $`X`$ as a leaf space plays the same role as presenting $`\mathrm{S}^2`$ as the base of the Hopf fibration $`\mathrm{S}^3 \to \mathrm{S}^2`$ or a lens-space $`\mathrm{S}^1`$-fibration.
2. **Unconditional form descent:** $`\Omega^*(X) \cong \Omega^*(\mathcal{N})^{\mathcal{P}}`$ holds on every foliage with no quasi-analyticity or Hausdorff assumption, and automatically upgrades $`\mathcal{P}`$-invariance of forms and orientations to full $`\mathbf{G}`$-invariance.
3. **Convolution DGA, traces, and cyclic cocycles:** On an oriented quasi-analytic foliage, diffeological forms feed directly into $`(\Omega_c^*(\mathbf{G}), *, \mathrm{d})`$, producing faithful semifinite traces and periodic cyclic cohomology classes—illustrated in closed form on $`\mathrm{Geod}(\mathrm{T}^2)`$ (whose $`\mathbf{C}^*`$-algebra is a continuous field of irrational rotation algebras and Morita-equivalent $`\mathcal{C}^0(\mathrm{T}^2)`$ fibers over $`\mathrm{S}^1`$).
4. **Sharp counterexamples beyond quasifolds:**
   - *Counterexample 1* ($`\mathbf{R}/\Gamma = \mathbf{R}/\Gamma'`$): without quasi-analyticity, the full structure groupoid acquires $`2^{\aleph_0}`$ isotropy and fails to be Hausdorff or second countable, and two regular foliations with the *same* diffeological leaf space can have non-Morita-equivalent holonomy groupoids and full Connes $`\mathbf{C}^*`$-algebras.
   - *Counterexample 2* ($`\phi(x) = x^{15}`$ on $`\mathbf{R} - \{0\}`$): even for a real-analytic quasi-analytic foliation, a diffeological diffeomorphism ($`x \mapsto x^3`$ with inverse $`y \mapsto y^5`$) can fail to lift to a local diffeomorphism at $`0`$, yielding infinitely many incompatible quasi-analytic atlases on the same diffeology.
5. **Foliage structures and Morita invariance:** Equivalence classes of atlases form $`\mathrm{Struct}_{\mathrm{ex}}(X)`$, $`\mathrm{Struct}_{\mathrm{qa}}(X)`$, and $`\mathrm{Struct}_{\mathrm{qa}}^{\mathrm{or}}(X)`$. Each oriented quasi-analytic structure $`\mathfrak{s}`$ carries canonical strong Morita classes $`[\mathfrak{A}(\mathfrak{s})]_M`$, compatible traces, and Morita-invariant periodic cyclic cohomology $`HP^*(\mathfrak{s})`$ (proved directly via an $`H`$-unital Hochschild homotopy). For every nonempty second countable quasifold, $`\mathrm{Struct}_{\mathrm{qa}}(X)`$ collapses to a singleton; whether $`|\mathrm{Struct}_{\mathrm{qa}}(X)/\mathrm{Diff}(X)| > 1`$ can occur and yield non-Morita-equivalent $`\mathbf{C}^*`$-algebras remains an open question.

## 🔑 Key Definitions

* **Foliage Atlas** $`(\mathcal{F}, \mathcal{P})`$: A pair consisting of an at most countable covering generating family $`\mathcal{F}`$ of $`n`$-plots of a nonempty diffeological space $`X`$, with nebula

  $`
  \mathcal{N} = \coprod_{F \in \mathcal{F}} \mathrm{dom}(F)
  `$

  and evaluation subduction $`\mathrm{ev} : \mathcal{N} \to X`$, together with an at most countable set $`\mathcal{P} \subset \mathrm{Diff}_{\mathrm{loc}}(\mathcal{N})`$ of local diffeomorphisms lifting $`\mathbf{1}_X`$ and acting transitively on the fibers of $`\mathrm{ev}`$.
* **$n$-Foliage** and $`\{\text{Foliages}\}`$: A nonempty diffeological space admitting a foliage atlas of dimension $`n`$ (a diffeological invariant equal to $`\dim_x(X)`$ everywhere). $`\{\text{Foliages}\}`$ is the resulting full subcategory of $`\{\text{Diffeology}\}`$.
* **Structure Groupoid** $`\mathbf{G}`$ and $`\mathbf{G}(\mathcal{P})`$: ** The étale groupoid with objects $`\mathcal{N}`$ and morphisms $`\mathrm{germ}(\Phi)_\nu`$ for all $`\Phi \in \mathrm{Diff}_{\mathrm{loc}}(\mathcal{N})`$ lifting $`\mathbf{1}_X`$, composed in diagrammatic order $`\mathrm{germ}(\Phi_1)_\nu \cdot \mathrm{germ}(\Phi_2)_{\Phi_1(\nu)} = \mathrm{germ}(\Phi_2 \circ \Phi_1)_\nu`$. The open subgroupoid $`\mathbf{G}(\mathcal{P}) \subset \mathbf{G}`$ is generated by germs of elements of $`\mathcal{P}`$.
* **Quasi-Analytic Foliage Atlas:** An atlas $`(\mathcal{F}, \mathcal{P})`$ such that any two local diffeomorphisms of $`\mathcal{N}`$ lifting $`\mathbf{1}_X`$ on the same connected open domain that coincide on a nonempty open subset must coincide everywhere on that domain. In this case $`\mathbf{G}`$ is locally compact, second countable, and Hausdorff, yielding the full groupoid $`\mathbf{C}^*`$-algebra $`\mathfrak{A}(\mathbf{G})`$ (and reduced algebra $`\mathfrak{A}_r(\mathbf{G})`$).
* **Symplectically Generated Parasymplectic Space:** A $`2m`$-foliage $`(X, \omega)`$ equipped with a closed $`2`$-form $`\omega \in \Omega^2(X)`$ pulling back to symplectic $`2`$-forms on a covering generating family, canonically oriented by the Liouville volume form $`\frac{1}{m!}\omega_{\mathcal{N}}^m`$.
* **Convolution DGA** $`(\Omega_c^*(\mathbf{G}), *, \mathrm{d})`$: The differential graded algebra of smooth compactly supported complex differential forms on $`\mathrm{Mor}(\mathbf{G})`$, equipped with the exterior derivative $`\mathrm{d}`$ and convolution product

  $`
  \eta_1 * \eta_2 = m_*\big(\mathrm{pr}_1^*(\eta_1) \wedge \mathrm{pr}_2^*(\eta_2)\big).
  `$

* **Canonical Trace** $`\tau_\mu`$ and Cyclic Cocycle $`\tau_\beta`$:** On an oriented quasi-analytic $`n`$-foliage, the trace $`\tau_\mu(f) = \int_{\mathcal{N}} f|_{\mathcal{N}}\,\mu_{\mathcal{N}}`$ associated with $`\mu \in \Omega^n(X)`$, and for any closed $`\beta \in \Omega^{n-p}(X)`$ the cyclic $`p`$-cocycle

  $`
  \tau_\beta(f_0, f_1, \dots, f_p) = \int_{\mathcal{N}} (f_0 * \mathrm{d}f_1 * \dots * \mathrm{d}f_p)|_{\mathcal{N}} \wedge \mathrm{ev}^*(\beta).
  `$

* **Foliage Structures** $`\mathrm{Struct}_{\mathrm{ex}}(X)`$, $`\mathrm{Struct}_{\mathrm{qa}}(X)`$, $`\mathrm{Struct}_{\mathrm{qa}}^{\mathrm{or}}(X)`$:** Equivalence classes of foliage atlases under disjoint-union extension $`(\mathcal{F} \coprod \mathcal{F}', \mathcal{P}'')`$ preserving internal germs ($`\mathbf{G}(\mathcal{P}'')|_{\mathcal{N}} = \mathbf{G}(\mathcal{P})`$ and $`\mathbf{G}(\mathcal{P}'')|_{\mathcal{N}'} = \mathbf{G}(\mathcal{P}')`$), in the general, quasi-analytic, and oriented quasi-analytic settings respectively.

## 🛠️ Archival Notes

* **Source:** LaTeX manuscript `FANCG.tex` (uses the shared macro files in `Common/`: `Diffeology-macros.tex`, `Packages.tex`, and `Environments.tex`).
* **PDF:** Compiled manuscript located in the `PDF/` folder.
* **Figures:** `Figures/foliation.jpg` (rectification of a foliation).
* **Date:** December 2026.
* **Download this folder:** 📦 [Click here to download this paper (.zip)](https://downgit.github.io/#/home?url=https://github.com/p-i-z/Diffeology-Archives/tree/main/Papers/2026-Foliages-and-Noncommutative-Geometry)

---
*To the memory of Jean-Marie Souriau.*
