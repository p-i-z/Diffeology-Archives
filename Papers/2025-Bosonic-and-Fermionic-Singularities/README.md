# Bosonic and Fermionic Singularities in Diffeology

**Author:** Patrick Iglesias-Zemmour  
**Date:** December 2025; revised December 2026 (Preprint)  
**Status:** Revised Draft  
**Keywords:** Diffeology, Differential spaces, Orbifolds, Manifolds with corners, Differential forms, Symmetric tensors, Singularities, Singular capacity.

## Abstract

We investigate differential forms and covariant tensors on the orbifold half-line $`\Delta_1 = \mathbf{R}/\{\pm 1\}`$ and the orbifold quadrant $`\Delta_1^2 = \mathbf{R}^2/(\mathbf{Z}_2 \times \mathbf{Z}_2)`$, and we contrast them with the subset diffeologies $`\Delta = [0,\infty[ \subset \mathbf{R}`$ and $`\mathrm{C}_2 = {[0,\infty[}^2 \subset \mathbf{R}^2`$. On $`\Delta_1`$ and $`\Delta_1^2`$, we establish a sharp dichotomy between differential forms and symmetric tensors. While differential forms are simply restrictions of smooth ambient forms (a "fermionic" behavior governed by antisymmetry), symmetric tensors exhibit a "bosonic" behavior in which singularities survive. We prove a decomposition theorem on $`\Delta_1^2`$ showing that the singular parts of symmetric $`2`$-tensors are purely axial: the mixed cross-term is forced to be regular by the symmetries of the corner. We characterize the Riemannian metrics on $`\Delta_1`$, showing that the singular tensor $`dx^2/(4x)`$ is in fact the canonical flat orbifold metric. We also classify covariant $`k`$-tensors on $`\Delta_1`$ via the notion of *singular capacity* $`\kappa(k) = \lfloor k/2 \rfloor`$. Finally, we prove that on the subset diffeologies $`\Delta`$ and $`\mathrm{C}_2`$, as well as on the higher quotient half-lines $`\Delta_n = \mathbf{R}^n/\mathrm{O}(n)`$ for $`n \ge 2`$, all covariant singularities vanish. Consequently, symmetric $`2`$-tensors distinguish the orbifold half-line $`\Delta_1`$ from all $`\Delta_n`$ ($`n \ge 2`$) and $`\Delta`$, whereas differential forms cannot tell them apart.

## Significance

This paper develops a physical analogy to explain how algebraic symmetry controls the behavior of geometric objects at orbifold boundaries and corners—and shows how this phenomenon separates inequivalent diffeologies on the same underlying half-line or quadrant.

Key contributions include:

1. **Orbifold Singular Tensors and the Axial Selection Rule:** On $`\Delta_1`$, the space of smooth symmetric $`2`$-tensors decomposes uniquely as
```math
\mathcal{S}^2(\Delta_1) = \mathbf{R} \cdot \tau_{\mathrm{sing}} \oplus j^*\bigl(\mathcal{S}^2(\mathbf{R})\bigr),
```
where $`\tau_{\mathrm{sing}}`$ is given on $`]0,\infty[`$ by $`\frac{dx^2}{x}`$. On the orbifold quadrant $`\Delta_1^2`$, every smooth symmetric $`2`$-tensor decomposes uniquely on $`{]0,\infty[}^2`$ as
```math
\tau = \tau_{\mathrm{reg}} + \frac{A(y)}{x}\,dx^2 + \frac{B(x)}{y}\,dy^2,
```
with $`A, B \in \mathrm{C}^\infty(\Delta_1)`$: the $`\mathbf{Z}_2 \times \mathbf{Z}_2`$ corner symmetry forces the off-diagonal cross-term $`dx\,dy`$ to remain regular.

2. **Riemannian Metrics on $`\Delta_1`$:** Using the diffeological definition of a Riemannian metric from *Lectures on Diffeology* (2025), the paper characterizes all Riemannian metrics $`g = c\,\tau_{\mathrm{sing}} + j^*(f(x)\,dx^2)`$ on $`\Delta_1`$ by the conditions $`c \ge 0`$ and $`c + x f(x) > 0`$ for all $`x > 0`$. In particular, the singular tensor $`g_0 = \frac{1}{4}\tau_{\mathrm{sing}} = \frac{dx^2}{4x}`$ **is** a valid Riemannian metric on $`\Delta_1`$—namely, the canonical flat Euclidean orbifold metric induced from $`dt^2`$ on $`\mathbf{R}`$, with finite distance $`\sqrt{a}`$ to the boundary.

3. **Singular Capacity:** Covariant $`k`$-tensors on $`\Delta_1`$ are completely classified by
```math
\mathcal{T}^k(\Delta_1) = \left(\bigoplus_{p=1}^{\lfloor k/2 \rfloor} \mathbf{R} \cdot \tau_{k,p}\right) \oplus j^*\bigl(\mathcal{T}^k(\mathbf{R})\bigr),
```
where $`\tau_{k,p}`$ restricts to $`\frac{dx^{\otimes k}}{x^p}`$ on $`]0,\infty[`$, rigorously establishing the singular capacity $`\kappa(k) = \lfloor k/2 \rfloor`$. On $`\Delta_1^n = \mathbf{R}^n/\mathbf{Z}_2^n`$, this refines to the directional singular capacity $`\kappa_i = \lfloor m_i/2 \rfloor`$ (where $`m_i`$ is the multiplicity of $`dx_i`$), which unifies the regularity of differential forms ($`m_i \le 1`$), the axial selection rule at rank $`k = 2`$, and the emergence of genuine mixed corner singularities such as $`\frac{1}{xy}\,dx^2 dy^2`$ at rank $`k = 4`$.

4. **Separating the Hierarchy of Half-Lines:** In sharp contrast to $`\Delta_1`$ and $`\Delta_1^2`$, every covariant $`k`$-tensor on the higher quotients $`\Delta_n = \mathbf{R}^n/\mathrm{O}(n)`$ ($`n \ge 2`$) and on the subset half-line $`\Delta`$ is regular ($`\mathcal{T}^k(\Delta_n) = \mathcal{T}^k(\Delta) = j^*\mathcal{T}^k(\mathbf{R})`$), as is every symmetric $`2`$-tensor on the subset quadrant $`\mathrm{C}_2`$ ($`\mathcal{S}^2(\mathrm{C}_2) = j_2^*\mathcal{S}^2(\mathbf{R}^2)`$). Thus, whereas smooth functions and differential forms cannot distinguish $`\Delta_1`$ from $`\Delta_n`$ ($`n \ge 2`$) or $`\Delta`$, symmetric $`2`$-tensors separate them cleanly.

## Archival Notes (2025–2026)

This is a born-digital LaTeX document, archived directly from the author's revised manuscript.

* **Format:** `amsart` class with "ventilated prose".
* **Self-Contained:** The source code is fully autonomous, with complete proofs via subduction descent lemmas, Whitney's theorem, and Schwarz's theorem.
* **Revision Note (December 2026):** Clarified the distinction between the orbifold diffeologies ($`\Delta_1`$, $`\Delta_1^2`$) and the subset diffeologies ($`\Delta`$, $`\mathrm{C}_2`$), aligned the Riemannian metric characterization with *Lectures on Diffeology* (2025), replaced the scaling heuristic for singular capacity with an exact decomposition theorem, and added the regularity/separation theorem for $`\Delta_n`$ ($`n \ge 2`$), $`\Delta`$, and $`\mathrm{C}_2`$.

## Files in this Directory

* `BAFSID.tex`: The complete LaTeX source file.
* `BAFSID.pdf`: The PDF file.
