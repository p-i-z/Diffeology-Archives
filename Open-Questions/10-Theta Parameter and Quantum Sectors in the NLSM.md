# Open Question: Theta Parameter and Quantum Sectors in the NLSM

Date Added: [date]

> **Status:** Open

### Context

In the Geometric Quantization by Paths (GQbP) framework, the prequantum structure of a parasymplectic space $(X, \omega)$ with non-trivial fundamental group is not a single groupoid but an affine family of quantum sectors, indexed by the moduli space
$$
\cM(X, \omega) = \Hom(\FundamentalGroup(X, x_0), \Torus_\omega),
$$
where $\Torus_\omega = \fieldR/\Periods_\omega$ is the torus of periods. This is established in Chapter IV of [1].

For the two-dimensional $\O(3)$ non-linear sigma model, the space of motions is the loop space $X = \Loops(\Sph^2)$, whose fundamental group is
$$
\FundamentalGroup(\Loops(\Sph^2)) \simeq \pi_2(\Sph^2) \simeq \ringZ,
$$
and whose torus of periods is $\Torus_\omega = \fieldR/4\pi\ringZ \simeq \Sph^1$. The moduli space is therefore
$$
\cM(X, \omega) = \Hom(\ringZ, \Sph^1) \simeq \Sph^1.
$$
The point of this circle labels the **quantum sector** of the model. In the physics literature, the same circle appears as the $\theta$-parameter of the theory, the coefficient of the topological term $\theta \int c_1$ in the Lagrangian, with physics periodic in $\theta$ modulo $2\pi$.

The two descriptions agree numerically, but their identification has not been made precise. In particular, the GQbP framework constructs the family of prequantum groupoids without privileging any sector, while the physics literature typically fixes $\theta$ once and for all. The open questions below concern the precise relation between the two.

### The Problem

Let $X = \Loops(\Sph^2)$ with the parasymplectic form $\omega = \int_0^1 \hat{t}^*(\Surf)\, \dt$ inherited from the area form on $\Sph^2$, and let $\{\Groupoid{T}_{c+\chi}\}_{\chi \in \cM(X,\omega)}$ be the family of quantum sectors over $(X, \omega)$.

Questions:

1. **Canonical identification of the two circles.** The GQbP moduli space $\cM(X,\omega)$ and the $\theta$-parameter circle are both isomorphic to $\Sph^1$, but the isomorphism is not canonical. What fixes it? Is it the choice of generator of $\FundamentalGroup(\Loops(\Sph^2))$, the normalization of $\Surf$, or a third datum? Is there a natural geometric normalization that pins the period to $2\pi$?

2. **What fixes the period.** In the standard physics, the periodicity in $\theta$ comes from the integrality of the topological charge $Q[\phi] \in \ringZ$. In GQbP, the periodicity comes from the discreteness of the period group $\Periods_\omega \subset \fieldR$. Do the two mechanisms give the same period? If the area form $\Surf$ is rescaled, or if the sphere is replaced by another target of the same homotopy type, does the GQbP period change in the same way as the physics period?

3. **The base sector and physical observables.** The GQbP framework does not single out any sector. A base sector can be chosen, for instance by fixing the base cochain $c = 0$, but no geometric datum of $(X, \omega)$ privileges one. Is there a physical observable that distinguishes the choice of base sector? Or is the family itself the only invariant, and the choice of origin a gauge fixing with no observable consequence?

4. **Crossing the analytical threshold.** For the harmonic oscillator, the prequantum groupoid has been polarized and the exact quantum spectrum recovered, as a calibration of the framework [1, Chapter VI]. For the NLSM, the analytical threshold has not been crossed. Is there a natural polarization on $\Loops(\Sph^2)$ — for instance, a Lagrangian foliation adapted to the loop parameter — that would make the $\theta$-dependence of the spectrum computable? What would be the GQbP analogue of the $\theta$-vacuum structure?

5. **Physical consequences at special sectors.** The value $\theta = \pi$ is conjectured to be a critical point of the 2D $\O(3)$ NLSM, corresponding to the $\SU(2)_1$ WZW model (Haldane's conjecture). The value $\theta = 0$ is conjectured to be massive. In the GQbP framework, these are simply two points of the moduli space, $\chi = 0$ and $\chi = \pi$. Does the geometric structure of the corresponding prequantum groupoids distinguish these two sectors in a way that anticipates the physical phase structure? Is there a geometric invariant of the sector that vanishes at $\theta = 0$ and is non-trivial at $\theta = \pi$, or vice versa?

6. **Deformation to dense periods.** The period group $4\pi\ringZ$ is discrete. If the area form $\Surf$ is replaced by a form whose periods generate a dense strict subgroup of $\fieldR$, the torus of periods becomes an irrational torus, and the moduli space changes. Does the physics change qualitatively? Is there a physical signature of the passage from discrete to dense periods, in the NLSM or in any other field-theoretic model?

7. **Higher-dimensional analogue.** The $\theta$-parameter is specific to two dimensions, where the topological charge is an integer degree. In higher dimensions, the analogous object is a cohomology class in $H^d(X, \ringZ)$ for a $d$-dimensional spacetime. Does the GQbP framework suggest a natural generalisation of the $\theta$-parameter to higher dimensions, and if so, what is the corresponding moduli space of quantum sectors?

### Conjecture

We conjecture that the GQbP moduli space $\cM(X,\omega)$ and the physics $\theta$-parameter are the same geometric object, and that the identification is canonical once the parasymplectic form and the homotopy generator of the loop space are fixed. We further conjecture that the geometric distinction between sectors carries information about the physical phase structure — in particular, that the sector $\theta = \pi$ is characterised by a non-trivial invariant of the prequantum groupoid that vanishes at $\theta = 0$. A proof of either part would establish GQbP as a genuine geometric counterpart of the topological-term physics, beyond the level of identification of moduli spaces.

### References

[1] Iglesias-Zemmour, P. *Geometric Quantization by Paths*. Memoir, Chapter IV (quantum sectors and the moduli space), Chapter V (NLSM benchmark), Chapter VI (analytical threshold).
📄[Link to memoir in repository]

[2] Haldane, F. D. M. "Continuum dynamics of the 1-D Heisenberg antiferromagnet: identification with the O(3) nonlinear sigma model." Physics Letters A, 93(9):464–468, 1983.

[3] Affleck, I. "Quantum spin chains and the Haldane gap." In *Fields, Strings and Critical Phenomena* (Les Houches 1988), North-Holland, 1990.