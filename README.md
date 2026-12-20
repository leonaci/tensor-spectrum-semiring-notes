# A Semiring-Theoretic and Sheaf-Theoretic Dictionary for Euclidean and Arithmetic Tensor Geometry

**Informal Expository & Open-Problem Note** · December 2026 · License: [CC0 1.0 Public Domain](./LICENSE)  
📄 **[Read / Download Typeset PDF (`note.pdf`)](./note.pdf)** · [Direct Raw PDF](https://raw.githubusercontent.com/leonaci/tensor-spectrum-semiring-notes/main/note.pdf) · [LaTeX Source (`note.tex`)](./note.tex)

**Primary Target Manuscripts:**
1. **[EGT]** OpenAI, *Euclidean geometry in the asymptotic spectrum of tensors* (November 24, 2026), `openai/math` Family 379.
2. **[ATG]** OpenAI, *Arithmetic tensor geometry* (December 11, 2026), `openai/math`.

> [!NOTE]
> **Purpose and Scope.** The recent manuscripts [EGT] and [ATG] introduce *spectral spaces*, *compatible tensor price systems*, and *modular comparisons* using a predominantly combinatorial and algebraic-complexity vocabulary. The goal of this short note is **not** to claim new proofs, but to record a precise structural dictionary translating their algebraic skeleton into standard concepts from:
> 1. **Real algebraic geometry of preordered semirings** (Fritz's *Vergleichsstellensätze* [Fri21, Fri23] and Viro/Maslov dequantized semirings [Vir01]),
> 2. **Presheaf descent on categories of finite metric configurations** (where realizing a metric space as a spectral space becomes the non-emptiness of global sections $\Gamma(\mathcal{C}_M, \mathcal{P}\mathrm{rice}_M)$), and
> 3. **Adelic / Arakelov-type intersection bounds over number fields**.
>
> Section 4 isolates four concrete open mathematical questions suggested by this translation. This note is dedicated to the public domain (CC0 1.0); researchers are welcome to adapt, critique, or pursue any part of it without attribution.

---

## Executive Summary: Structural Dictionary

| Concept in [EGT] / [ATG] | Semiring / Categorical / Arakelov Counterpart | Exact Locator in [EGT] / [ATG] |
| :--- | :--- | :--- |
| Tensor classes on $S$ modulo mutual restriction | Preordered commutative $\mathbb{N}$-semiring $(\mathcal{T}(S), \oplus, \otimes, \le)$ | [EGT, §2.1] |
| Singleton tensor classes ($\lvert S\rvert = 1$) | Boolean idempotent semiring $\mathbb{B} = \{0,1\}$ (characteristic $1$ collapse) | [EGT, §2.2, eq. (2.2)] |
| Strassen spectral point $F_S$ ($\lvert S\rvert \ge 2$) | Monotone semiring character $F_S \in \mathbf{Spec}(\mathcal{T}(S)) = \mathrm{Hom}_{\mathbf{OrdSR}}(\mathcal{T}(S), \mathbb{R}_{\ge 0})$ | [EGT, §2.1] |
| Strict spectral comparison | Real-algebraic cone separation on $S_{\neq 0}^{-1} K_0(\mathcal{T}(J)) \otimes_{\mathbb{Z}} \mathbb{Q}$ (*Vergleichsstellensatz*) | [EGT, Lemma 2.2]; cf. [Fri21, Fri23] |
| Price $H_S(T) = \delta(S)\log_2 F_S(T)$ | Ordered semiring morphism $\mathcal{T}(S) \to \mathbb{R}_{\delta(S)}$ into Viro/Maslov dequantized semiring at scale $\hbar = \delta(S)$ | [EGT, §2.2, eq. (2.3)]; cf. [Vir01] |
| Padding ($I \hookrightarrow S$) & grouping ($I \twoheadrightarrow S$) | Symmetric monoidal pushforward functor $\mathcal{T} : \mathbf{FinSet} \to \mathbf{OrdMon}_0$ | [EGT, §2.2] |
| Subset normalization $(F_S \circ i_*)^{1/\delta(I)}$ | Scale-changing restriction morphism $\mathrm{res}_{S,I} : \mathcal{P}\mathrm{rice}_M(S) \to \mathcal{P}\mathrm{rice}_M(I)$ of compact Hausdorff fibers | [EGT, §2.2, "Normalization on subsets"] |
| Compatible price system on $(M, d)$ | Global section $H \in \Gamma(\mathcal{C}_M, \mathcal{P}\mathrm{rice}_M) = \varprojlim_{S \in \mathcal{C}_M} \mathcal{P}\mathrm{rice}_M(S)$ | [EGT, §2.2 & Theorem 1.1] |
| Diagonal price function $S \mapsto \delta(S)$ | Metric *diversity* $(M, \delta)$ (equal to normalized mean width $W(S)$ on Euclidean flats) | [EGT, eq. (2.1) & Theorem 5.3]; cf. [BT12] |
| Shifted crossing & nonpositive curvature | $\mathrm{CAT}(0)$ curvature obstruction to $\Gamma(\mathcal{C}_M, \mathcal{P}\mathrm{rice}_M) \neq \emptyset$ | [EGT, Theorems 4.1 & 4.3] |
| Hilbert prices & $H(T; Lx) \le \lVert L\rVert\,H(T; x)$ | $\mathrm{Isom}(\mathcal{K})$-equivariant global section on $\mathbf{FinHilb}_{\mathrm{iso}}$ & placement-seminorm contraction | [EGT, Theorem 6.1] |
| Modular comparison $X \preceq_{\mathrm{M}} Y$ over $\mathbb{Z}[1/2]$ | Quotient semiring preorder under simultaneous $2$-adic ($G_n \in 2^{cn}\mathbb{Z}$) and Archimedean ($\lVert L_n\rVert_\infty \le 2^{-cn}$) errors; closed subspectrum $\mathbf{Spec}_{\mathrm{M}} \subseteq \mathbf{Spec}$ | [ATG, Definition 5.1, Lemmas 5.2–5.3, Theorem 5.8] |
| Field trace $\mathrm{Tr}_{K/\mathbb{Q}}(\xi T^{\otimes t})$ + certificates | Adelic degree-$0$ entanglement-capacity height inequality transferring across Archimedean and finite places | [ATG, §16, Lemma 16.3, Theorems 16.4 & 16.7] |

---

## 1. Local Fiber Structure: $\mathbb{N}$-Semialgebras, *Vergleichsstellensätze*, and Maslov Dequantization

Fix a ground field $k$ and a finite set of sites $S$. Finite-dimensional $k$-tensors indexed by $S$, modulo mutual local linear restriction ($X \sim Y \iff X \le Y \text{ and } Y \le X$), form a commutative semiring $(\mathcal{T}(S), \oplus, \otimes)$ equipped with a compatible semiring preorder $\le$ ([EGT, §2.1]).

### 1.1 $\mathbb{N}$-Semialgebra Characters and the Singleton Boolean Degeneration

The unique unital semiring morphism $\iota_S : \mathbb{N} \to \mathcal{T}(S)$ maps $r \in \mathbb{N}$ to the rank-$r$ diagonal tensor

$$
\Delta_S(r) := \sum_{j=1}^r \bigotimes_{s \in S} e_j, \qquad \Delta_S(0) = 0,
$$

inducing a tensor-multiplication action $\mathbb{N} \to \mathrm{End}_{\oplus}(\mathcal{T}(S))$, $r \mapsto (X \mapsto \Delta_S(r) \otimes X \cong X^{\oplus r})$.

- **Non-degenerate fibers ($\lvert S\rvert \ge 2$):** Every nontrivial bipartite cut flattening supplies a monotone semiring morphism $\mathcal{T}(S) \to \mathbb{N}$, splitting $\iota_S$ and proving $\iota_S : \mathbb{N} \hookrightarrow \mathcal{T}(S)$ is injective. Strassen's asymptotic spectrum

$$
\mathbf{Spec}(\mathcal{T}(S)) := \mathrm{Hom}_{\mathbf{OrdSR}}\bigl(\mathcal{T}(S), \mathbb{R}_{\ge 0}\bigr)
$$

  is the Gelfand-type character space of monotone $\mathbb{N}$-semialgebra homomorphisms (automatic normalization $F_S(\Delta_S(r)) = r$). Because $1 \le T \le \Delta_S(R(T))$ for every nonzero tensor of rank $R(T)$, $\mathbf{Spec}(\mathcal{T}(S)) \subset \prod_{[T]} [0, R(T)]$ is a **compact Hausdorff space** in the topology of pointwise convergence.
- **Important structural caveat (non-convexity of fibers):** Unlike state spaces of operator algebras, $\mathbf{Spec}(\mathcal{T}(S))$ is **not convex** (convex combinations break multiplicativity $F(X \otimes Y) = F(X)F(Y)$, and geometric means break direct-sum additivity, as illustrated by horizontal and vertical wires on a square in [EGT, §1.1]). Rather, in the localization proof of Strict Spectral Comparison ([EGT, Lemma 2.2]), one passes to the localized rational Grothendieck ring $A := S_{\neq 0}^{-1} K_0(\mathcal{T}(S)) \otimes_{\mathbb{Z}} \mathbb{Q}$ with restriction cone $P$: positive normalized $\mathbb{Q}$-linear functionals on $(A, P)$ form a compact convex state space, and $\mathbf{Spec}(\mathcal{T}(S))$ is precisely its **extreme boundary** (Krivine–Kadison–Dubois representation; cf. Fritz's abstract *Vergleichsstellensätze* [Fri21, Fri23]). Despite lacking linear convexity, $\mathbf{Spec}(\mathcal{T}(S))$ was recently shown to be *connected* via nonlinear interpolation [VZ26].
- **Singleton collapse ($\lvert S\rvert = 1$):** When $\lvert S\rvert = 1$, every nonzero vector is mutually restrictable to $\Delta_{\{s\}}(1)$, so $\mathcal{T}(\{s\}) \cong \mathbb{B} = (\{0, 1\}, \lor, \land)$, the idempotent Boolean semiring ("characteristic $1$"). Since $\mathrm{Hom}_{\mathbf{SR}}(\mathbb{B}, \mathbb{R}_{\ge 0}) = \emptyset$, ordinary spectral points degenerate at singletons, whereas logarithmic prices extend smoothly across $\lvert S\rvert = 1$ via the $\hbar \to 0^+$ limit below.

### 1.2 Logarithmic Prices as Viro/Maslov Dequantized Semiring Valuations

For $\lvert S\rvert \ge 2$, fix a scale $\delta(S) > 0$ and define Viro's dequantized (Maslov) real semiring [Vir01]

$$
\mathbb{R}_{\hbar} := \bigl(\mathbb{R} \cup \{-\infty\},\, \oplus_{\hbar},\, +,\, \le\bigr), \qquad a \oplus_{\hbar} b := \hbar \log_2\!\bigl(2^{a/\hbar} + 2^{b/\hbar}\bigr)
$$

for $\hbar > 0$, whose $\hbar \to 0^+$ limit is the max-plus tropical semiring $\mathbb{T}\mathbb{R} := (\mathbb{R} \cup \{-\infty\}, \max, +, \le)$.

Passing from a spectral point $F_S \in \mathbf{Spec}(\mathcal{T}(S))$ to its scaled price $H_S(T) := \delta(S)\log_2 F_S(T)$ (with $H_S(0) = -\infty$) is an **isomorphism of character sets**:

$$
\mathrm{Hom}_{\mathbf{OrdSR}}\bigl(\mathcal{T}(S), \mathbb{R}_{\ge 0}\bigr) \;\xrightarrow{\;\sim\;}\; \bigl\{\, H_S \in \mathrm{Hom}_{\mathbf{OrdSR}}\bigl(\mathcal{T}(S), \mathbb{R}_{\delta(S)}\bigr) \;\big\vert\; H_S(\Delta_S(2)) = \delta(S) \,\bigr\}.
$$

Under this map:
1. Tensor products become exact addition: $H_S(X \otimes Y) = H_S(X) + H_S(Y)$.
2. Ordinary sums $\sum_{i=1}^m T_i$ in a common ambient space factor as local restrictions of $T_1 \oplus_S \dots \oplus_S T_m$, immediately yielding the soft-max / tropical bound ([EGT, eq. (2.3)]):

$$
H_S\!\left(\sum_{i=1}^m T_i\right) \le \delta(S)\log_2\!\left(\sum_{i=1}^m 2^{H_S(T_i)/\delta(S)}\right) \le \max_{1 \le i \le m} H_S(T_i) + \delta(S)\log_2 m.
$$

3. As $\mathrm{diam}(S) \to 0$ (collapsing to a singleton $\{s\}$), $\delta(S) \to 0^+$ drives $\mathbb{R}_{\delta(S)} \to \mathbb{T}\mathbb{R}$, where the unique unital semiring map $\mathbb{B} \hookrightarrow \mathbb{T}\mathbb{R}$ ($0 \mapsto -\infty, 1 \mapsto 0$) recovers the convention $H_{\{s\}}(T) = 0$ for all $T \neq 0$ ([EGT, §2.2]).
4. On a Euclidean flat, the Maslov deformation parameter $\hbar(S) = \delta(S)$ of the fiber over $S$ is uniquely forced to equal the normalized convex-hull mean width $W(S) = \sqrt{2\pi}\,\mathbb{E}\max_{s \in S}\langle g, s\rangle$, i.e., the Gaussian expectation of the convex support function ([EGT, Theorem 5.3]).

---

## 2. Global Structure: Functoriality on Finite Configurations and Presheaf Descent

Section 2.2 of [EGT] defines a *spectral space* as a metric space $(M, d)$ equipped with compatible prices $H(T; x)$ for all finite placements $x : [r] \to M$. Categorically, this is a **descent / gluing problem** over finite subsets of $M$.

### 2.1 Monoidal Pushforward vs. Fiberwise Semiring Addition

Let $\mathbf{FinSet}$ be the category of finite sets. Any map $f : I \to S$ induces a pushforward $f_* : \mathcal{T}(I) \to \mathcal{T}(S)$ factoring into:
- **Surjections $p : I \twoheadrightarrow S$ (grouping coincident sites):** taking the tensor product of local vector spaces over each fiber $p^{-1}(s)$;
- **Injections $i : I \hookrightarrow S$ (padding unused sites):** adjoining trivial one-dimensional factors $1_{S \setminus I} = k^{\otimes (S \setminus I)}$, i.e., $i_*(T) = T \otimes 1_{S \setminus I}$.

This defines a covariant functor into preordered commutative monoids with absorbing zero:

$$
\mathcal{T} : \mathbf{FinSet} \longrightarrow \mathbf{OrdMon}_0, \qquad S \longmapsto \bigl(\mathcal{T}(S), \otimes, 1_S, 0_S, \le\bigr).
$$

Crucially, **$i_*$ is *not* a semiring homomorphism with respect to $\oplus$** when $I \subsetneq S$:

$$
i_*(U \oplus_I V) = (U \oplus_I V) \otimes 1_{S \setminus I} \;\neq\; (U \otimes 1_{S \setminus I}) \oplus_S (V \otimes 1_{S \setminus I}),
$$

because $\oplus_S$ takes direct sums of blocks at *every* site in $S$ (producing local dimension $2$ on $S \setminus I$ even for $1_I \oplus_I 1_I$: $i_*(\Delta_I(2)) = \Delta_I(2) \otimes 1_{S \setminus I}$ whereas $1_S \oplus_S 1_S = \Delta_S(2)$).

For a fixed metric space $(M, d)$, let $\mathcal{C}_M := \mathrm{Fin}_{>0}(M)$ be the poset category of finite subsets $S \subset M$ with $\mathrm{diam}(S) > 0$, ordered by inclusion $i_{I,S} : I \hookrightarrow S$. Restricting $\mathcal{T}$ to $\mathcal{C}_M$, a compatible price assignment on $(M, d)$ is first of all a **natural transformation to the constant monoid functor** $\Delta_{(\mathbb{R} \cup \{-\infty\}, +, \le)}$:

$$
H : \mathcal{T}\big\vert_{\mathcal{C}_M} \Longrightarrow \Delta_{(\mathbb{R} \cup \{-\infty\}, +, \le)} \quad \Big(\text{equivalently, a morphism out of the colimit } \varinjlim_{S \in \mathcal{C}_M} \mathcal{T}(S) \to \mathbb{R} \cup \{-\infty\}\Big)
$$

such that each component $H_S$ is a Maslov semiring homomorphism $\mathcal{T}(S) \to \mathbb{R}_{\delta(S)}$ (with $\delta(S) = H_S(\Delta_S(2)) > 0$), invariant under leg grouping, and calibrated on two-point wires by $H_{\{u,v\}}(E_{uv}(2)) = d(u, v)$.

### 2.2 The Price Presheaf $\mathcal{P}\mathrm{rice}_M$ and Global Sections

Why do fiberwise semiring structures glue across $I \hookrightarrow S$ despite the failure of $i_*$ to preserve $\oplus$? The asymptotic binomial expansion in [EGT, §2.2, "Normalization on subsets"] proves that for any $F_S \in \mathbf{Spec}(\mathcal{T}(S))$ and $I \subseteq S$ with $e := \log_2 F_S(\Delta_I(2) \otimes 1_{S \setminus I}) > 0$, the power-renormalized pullback $(F_S \circ i_{I,S,*})^{1/e}$ automatically regains $\oplus_I$-additivity and hence lies in $\mathbf{Spec}(\mathcal{T}(I))$. In logarithmic coordinates, the scale $\delta(S)$ cancels:

$$
\bigl(\delta(S)\log_2 F_S\bigr) \circ i_{I,S,*} = \bigl(e\,\delta(S)\bigr)\log_2\!\bigl((F_S \circ i_{I,S,*})^{1/e}\bigr),
$$

shifting the Maslov deformation parameter cleanly from $\delta(S)$ to $\delta(I) = e\,\delta(S)$.

Consequently, defining for each $S \in \mathcal{C}_M$ the compact Hausdorff space of metric-calibrated local prices

$$
\mathcal{P}\mathrm{rice}_M(S) := \Bigl\{\, H_S = \delta(S)\log_2 F_S \;\Big\vert\; F_S \in \mathbf{Spec}(\mathcal{T}(S)),\ \delta(S) > 0,\ H_S(E_{uv}(2)) = d(u,v)\ \forall\, u \neq v \in S \,\Bigr\},
$$

pullback $\mathrm{res}_{S,I}(H_S) := H_S \circ i_{I,S,*}$ defines a contravariant functor (**presheaf of compact Hausdorff spaces**)

$$
\mathcal{P}\mathrm{rice}_M : \mathcal{C}_M^{\mathrm{op}} \longrightarrow \mathbf{CompHaus} \hookrightarrow \mathbf{Set}.
$$

(By the wire-relocation Lipschitz bound $\lvert H(T; x) - H(T; y)\rvert \le \sum_i d(x_i, y_i)\log_2 q_i$ [EGT, eq. (2.2)], any compatible system extends uniquely to the metric completion of $M$ and respects leg grouping at distance zero.)

In the presheaf topos $\mathbf{Set}^{\mathcal{C}_M^{\mathrm{op}}}$, the geometric realization question—*which metric spaces $(M, d)$ carry compatible spectral prices?*—translates identically into the **existence of a global section**:

$$
\Gamma(\mathcal{C}_M, \mathcal{P}\mathrm{rice}_M) := \mathrm{Hom}_{\mathbf{PSh}(\mathcal{C}_M)}(\mathbf{1}, \mathcal{P}\mathrm{rice}_M) \cong \varprojlim_{S \in \mathcal{C}_M} \mathcal{P}\mathrm{rice}_M(S) \;\neq\; \emptyset.
$$

Projecting a global section $H \in \Gamma(\mathcal{C}_M, \mathcal{P}\mathrm{rice}_M)$ onto binary diagonals $\{\Delta_S(2)\}$ yields a set function $\delta : \mathrm{Fin}(M) \to \mathbb{R}_{\ge 0}$ satisfying the axioms of a **metric diversity** in the sense of Bryant and Tupper [BT12] (monotone, submodular on intersecting sets, coinciding with $d$ on pairs; cf. [EGT, eq. (2.1)] and Issue #99 on `oai-math-revised`).

### 2.3 Curvature Obstructions and Equivariant Sections over $\mathbf{FinHilb}_{\mathrm{iso}}$

1. **Curvature obstruction to global sections:** Geodesic extension ([EGT, Theorem 3.1 & Proposition 3.3], via exterior algebra) and the free-fermion vertex-superalgebra *Shifted Crossing Identity* ([EGT, Theorem 4.1]) prove that if $(M, d)$ is a geodesic metric space with $\Gamma(\mathcal{C}_M, \mathcal{P}\mathrm{rice}_M) \neq \emptyset$, then $(M, d)$ satisfies the Alexandrov squared midpoint inequality and is therefore **$\mathrm{CAT}(0)$** ([EGT, Theorem 4.3 & Lemma 4.4]). Positive curvature (e.g., $M = S^2$) thus creates a local-to-global gluing obstruction where $\varprojlim \mathcal{P}\mathrm{rice}_M(S) = \emptyset$ already on finite $4$-point configurations.
2. **Existence on Hilbert spaces and isometric functoriality:** Theorem 1.2 of [EGT] establishes $\Gamma(\mathcal{C}_{\mathbb{R}^d}, \mathcal{P}\mathrm{rice}_{\mathbb{R}^d}) \neq \emptyset$ for every $d \ge 1$ by contradiction: a largest flat dimension $k$ would exclude $(k+1)$-cube configurations uniformly across all spectral spaces, enabling via Strassen duality an impossible circuit-compression diagonalization ([EGT, Parts II–III]). Theorem 6.1 then uses Gaussian random projections $A = G/\sqrt{N}$, concentration of measure, polar factorization, and Tychonoff subnet compactness to upgrade the index category from inclusions $\mathcal{C}_{\mathcal{K}}$ on a fixed real Hilbert space $\mathcal{K}$ to the **category $\mathbf{FinHilb}_{\mathrm{iso}}$ of all finite subsets of $\mathcal{K}$ and isometric embeddings**, producing an $\mathrm{Isom}(\mathcal{K})$-invariant global section $H$. For each fixed tensor $T \neq 0$, $x \mapsto H(T; x)$ is a translation-invariant seminorm (jointly convex and positively $1$-homogeneous) on $\mathcal{K}^r$, giving contraction monotonicity $H(T; Lx) \le \lVert L\rVert\,H(T; x)$ for bounded linear operators $L : \mathcal{K} \to \mathcal{K}$ via SVD decomposition into orthogonal maps ([EGT, §6]).

---

## 3. Arithmetic Tensor Geometry [ATG] as a Semiring-Theoretic Arakelov Analogue

The sequel [ATG] lifts this presheaf of semiring spectra to an arithmetic setting over $\mathbb{Q}$ and number fields $K/\mathbb{Q}$, exhibiting a striking structural parallel with Arakelov geometry.

1. **Simultaneous $2$-adic and Archimedean quotient preorder ($\mathbf{Spec}_{\mathrm{M}} \subseteq \mathbf{Spec}$):**
   On dyadic rational tensors $\mathcal{T}_{\mathbb{Q}}(S)$, [ATG, Definition 5.1] introduces *modular comparison* $X \preceq_{\mathrm{M}} Y$, permitting on $n$-th tensor powers $X^{\otimes n} = P_n + G_n + L_n$ both a $2$-adically small integral error $(G_n)_i \in 2^{cn}\mathbb{Z}$ ("high error", small at $v = 2$) and an Archimedean small error $\lvert(L_n)_i\rvert_\infty \le 2^{-cn}$ ("low error", small at $v = \infty$), with height-$O(n)$ dyadic restrictions $P_n$ of $2^{o(n)}$ copies of $Y^{\otimes n}$. Lemmas 5.2–5.3 show $\preceq_{\mathrm{M}}$ is a Strassen semiring preorder cutting out a **closed modular subspectrum** $\mathbf{Spec}_{\mathrm{M}}(\mathcal{T}_{\mathbb{Q}}(S)) \subseteq \mathbf{Spec}(\mathcal{T}_{\mathbb{Q}}(S))$. Remarkably, the presheaf of modular prices on $\mathbb{R}^d$ still admits global sections ([ATG, Theorem 5.8 & Part III]), and the upper envelope $\mathcal{P} := \sup_{H \in \Gamma(\mathcal{C}_{\mathbb{R}^2}, \mathcal{P}\mathrm{rice}_{\mathbb{R}^2})} H$ satisfies the quantitative **Two-Error Bound** ([ATG, Theorem 1.1 & Theorem 8.1]).
2. **Orthogonality between field traces and degree-$0$ semiring characters:**
   In classical Diophantine approximation or Arakelov intersection theory, applying a field trace $\mathrm{Tr}_{K/\mathbb{Q}}(\xi \cdot -)$ sums $\sigma(\xi)\sigma(-)$ over all embeddings $\sigma : K \hookrightarrow \mathbb{C}$; via the triangle inequality for local norms $\lvert\cdot\rvert_v$, a single uncontrollable conjugate amplitude destroys the bound. By contrast, a spectral price $H_S$ is **completely invariant under nonzero local scalar multiplication and invertible local linear maps** (it is "amplitude-blind" / homogeneous of degree $0$ in tensor entries), measuring **multi-party entanglement / wiring capacity** rather than entry magnitude. By choosing an adelic multiplier $\xi \in K^\times$ via Minkowski/Banaszczyk covering ([ATG, Lemma 16.3]) and encoding low-complexity approximations across conjugate places into uniform *polynomial certificates* ([ATG, Definition 16.1]), the trace equation ties Archimedean accuracy, $2$-adic divisibility, and finite-prime interpolation ([ATG, Theorems 16.4 & 16.7]) against the rigid Euclidean mean-width lower bound $w(X) = \sum_j \Delta(R_j)\log_2 d_j$. Structurally, $\mathcal{P}$ acts as a **combinatorial entanglement height / Arakelov intersection pairing** coupling $v = \infty$ and finite places $v \nmid \infty$ on tensor powers.

---

## 4. Open Questions for Experts

For this dictionary to yield new structural theorems—or conceptual simplifications of the 80–100 page contradiction arguments in [EGT] and [ATG]—four questions appear particularly natural:

1. **Descent Obstruction Theory for $\mathcal{P}\mathrm{rice}_M$ on General $\mathrm{CAT}(0)$ Spaces:**
   For a complete geodesic space $(M, d)$, being $\mathrm{CAT}(0)$ is necessary for $\Gamma(\mathcal{C}_M, \mathcal{P}\mathrm{rice}_M) \neq \emptyset$ ([EGT, Theorem 4.3]), and sufficiency holds for trees (cut/quantum functionals) and real Hilbert spaces ([EGT, Theorem 1.1]).
   - **Question 1a:** Is $\Gamma(\mathcal{C}_M, \mathcal{P}\mathrm{rice}_M)$ non-empty for **hyperbolic spaces $\mathbb{H}^d$** or general **$\mathrm{CAT}(0)$ cube complexes**?
   - **Question 1b:** Conversely, do there exist complete $\mathrm{CAT}(0)$ spaces (for instance, Haettel–Kielak–Schwer orthoscheme complexes, which isometrically embed the matrix-rank metric $\sqrt{\mathrm{rank}(A-B)}$ on $\mathrm{Mat}_\mu(\mathbb{F}_2)$ relevant to contracting-type permanent hypotheses, or Hadamard spaces exhibiting non-Hilbertian Mendel–Naor nonlinear spectral-gap obstructions) for which $\Gamma(\mathcal{C}_M, \mathcal{P}\mathrm{rice}_M) = \emptyset$? Can the obstruction to lifting sections along $\mathcal{P}\mathrm{rice}_M(S') \to \mathcal{P}\mathrm{rice}_M(S)$ be captured cohomologically or via finite algebraic non-price certificates?

2. **Functoriality on $\mathbf{Met}_1$ ($1$-Lipschitz Maps) and Kan Extensions:**
   In [EGT, §6], the contraction bound $H(T; Lx) \le \lVert L\rVert\,H(T; x)$ is proved for bounded *linear* operators $L : \mathcal{K} \to \mathcal{K}$ by decomposing singular values into convex combinations of orthogonal maps.
   - **Question 2:** Does a global section exist (or can one characterize the extremal envelope $\overline{H}(T; x) := \sup_{H \in \Gamma} H(T; x)$) that is monotone under **arbitrary non-expansive ($1$-Lipschitz) maps $f : (X, d_X) \to (Y, d_Y)$** between subsets of Hilbert spaces (cf. Kirszbraun's extension theorem, which does not decompose nonlinear $1$-Lipschitz maps into global isometries)? More broadly, along the inclusion of Hilbert-embeddable finite metric spaces into $\mathbf{FinMet}_1$, do left/right Kan extensions of $\mathcal{P}\mathrm{rice}$ recover sharp upper/lower spectral envelopes on general metric spaces via bi-Lipschitz distortion?

3. **Axiomatic Synthesis with Semiring Schemes and Tropical / $\mathbb{F}_1$ Arakelov Geometry:**
   Each fiber $\mathbf{Spec}(\mathcal{T}(S))$ belongs to the real spectrum theory of preordered semirings [Fri21, Fri23], while logarithmic prices land in a bundle of Viro/Maslov semirings $\{\mathbb{R}_{\delta(S)}\}_{S \subseteq M}$ [Vir01] degenerating to $\mathbb{B} \hookrightarrow \mathbb{T}\mathbb{R}$ at singletons, and placement dependence $x \mapsto H(T; x)$ is a translation-invariant convex seminorm on $\mathcal{K}^r$.
   - **Question 3:** Can this coupled structure—*Maslov-dequantized semiring spectra in the fiber direction, convex metric/diversity geometry in the base direction, and adelic two-error quotients in the arithmetic direction*—be formalized within existing frameworks of **semiring schemes / blueprints** (Lorscheid [Lor26], Borger–Jun [BJ25]) or **Connes–Consani's $\mathbb{F}_1$ / $\Gamma$-ring Arakelov geometry on $\overline{\mathrm{Spec}\,\mathbb{Z}}$** [CC21]? In particular, does the non-conservative nature of additive group completion $K_0(-)$ over semirings explain any global information lost between integral tensor classes and placewise local prices?

4. **Algebraic Characterization of the Rigidity Locus $\mathcal{T}_{\mathrm{rigid}}(S) \subset \mathcal{T}(S)$:**
   Although a global section $H \in \Gamma(\mathcal{C}_{\mathbb{R}^d}, \mathcal{P}\mathrm{rice}_{\mathbb{R}^d})$ is constructed non-constructively via compactness and subnet limits (and need not be unique on all tensors), **every** global section collapses to the exact same geometric value on a surprisingly rich subsemiring $\mathcal{T}_{\mathrm{rigid}}(S) \subset \mathcal{T}(S)$: not only products of shared-label diagonals $\bigotimes_\nu \Delta_{I_\nu}(q_\nu)$ ([EGT, Theorem 5.3]), but also **abelian group code tensors** (via the Gaussian cut / zonotope projection-order formula [ATG, Appendix A, Theorem A.1]) and **scored exterior-power tensors** ([ATG, Appendix B, Theorem B.1]).
   - **Question 4:** Can the rigidity subsemiring

$$
\mathcal{T}_{\mathrm{rigid}}(S) := \bigl\{\, T \in \mathcal{T}(S) \;\big\vert\; H(T) = H'(T)\ \text{for all } H, H' \in \Gamma(\mathcal{C}_{\mathbb{R}^d}, \mathcal{P}\mathrm{rice}_{\mathbb{R}^d}) \,\bigr\}
$$

     be characterized intrinsically (e.g., via matroidal / stabilizer symmetries, zonotopal extrusion, or tightness between upper cut-integration bounds and lower degeneration bounds)?

---

## References

- **[ATG]** OpenAI, *Arithmetic tensor geometry*, OpenAI Math Release preprint (`Arithmetic-tensor-geometry-December-11-2026`), Dec 2026.
- **[BJ25]** J. Borger and J. Jun, *Facets of module theory over semirings*, Adv. Math. **479** (2025), 110431.
- **[BT12]** D. Bryant and P. F. Tupper, *Hyperconvexity and tight-span theory for diversities*, Adv. Math. **231** (2012), 3172–3198.
- **[CC21]** A. Connes and C. Consani, *Segal's Gamma rings and universal arithmetic*, Quart. J. Math. **72** (2021), 1–29.
- **[CVZ23]** M. Christandl, P. Vrana, and J. Zuiddam, *Universal points in the asymptotic spectrum of tensors*, J. Amer. Math. Soc. **36** (2023), 31–79.
- **[EGT]** OpenAI, *Euclidean geometry in the asymptotic spectrum of tensors*, OpenAI Math Release preprint (`Euclidean-geometry-in-the-asymptotic-spectrum-of-tensors-November-24-2026`), Nov 2026.
- **[Fri21]** T. Fritz, *A generalization of Strassen's Positivstellensatz*, Comm. Algebra **49** (2021), 482–499.
- **[Fri23]** T. Fritz, *Abstract Vergleichsstellensätze for preordered semifields and semirings I*, SIAM J. Appl. Algebra Geom. **7** (2023), 469–509.
- **[Lor26]** O. Lorscheid, *Two comparison theorems for semiring schemes*, preprint (2026).
- **[Str88]** V. Strassen, *The asymptotic spectrum of tensors*, J. Reine Angew. Math. **384** (1988), 102–152.
- **[Vir01]** O. Viro, *Dequantization of real algebraic geometry on logarithmic paper*, in *European Congress of Mathematics (Barcelona, 2000), Vol. I*, Progr. Math. **201**, Birkhäuser (2001), 135–146; arXiv:math/0005163.
- **[VZ26]** P. Vrana and J. Zuiddam, *The asymptotic spectrum of tensors is connected*, arXiv:2611.34664 (Nov 2026).
- **[WZ26]** A. Wigderson and J. Zuiddam, *Asymptotic spectra: theory, applications, and extensions*, Bull. Amer. Math. Soc. **63** (2026), 199–331.

---

*Provenance & Disclosure:* Conceptual connections were developed by an independent physics-trained reader while studying [EGT] and [ATG]; generative AI tools were used as a sounding board to organize the categorical/semiring dictionary, cross-check exact theorem locators against the [EGT]/[ATG] TeX sources, and polish the English exposition. Released under [CC0 1.0 Universal](./LICENSE).
