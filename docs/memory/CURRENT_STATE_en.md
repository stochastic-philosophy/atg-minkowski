# CURRENT_STATE — Arithmetic Tensor Geometry in Minkowski Metric

**Updated:** 2026-12-29 (turns 001–057)
**Project:** `ARITHMETIC_TENSOR_GEOMETRY_IN_MINKOWSKI_METRIC`
**Repository:** `stochastic-philosophy/atg-minkowski`

## 1. Research Question and Current Alignment (Path 2 — Pure Hyperbolic Preflat Theory)
The original question is whether OpenAI's (2026) Euclidean arithmetic tensor geometry (ATG) framework — embedded tensors, geometric cost functional $F(T;x)$, the mean width law, and the connection to Strassen's asymptotic spectrum — can be generalized to the indefinite Minkowski metric.

In turns `025–026`, **Path 2** (independent *preflat* spectral theory for hyperbolic Crofton width) was selected. In turns `029–039`, the multi-dimensionality of the hyperbolic spectrum was investigated via the growth rate of Coxeter groups, but the **L1 audit (`039`)** showed that the Coxeter bridge faces scale and sum operation obstacles; thus, the *strong claim* (a separate hyperbolic tensor preflat with a different threshold) was recorded as an open conjecture, and research was focused on the **pure hyperbolic Crofton preflat framework (`040–052`)**. In this framework, the **shape-independent general preflat theorem (M0)** and the **exact binary entropy refinement $\kappa = 2^{-H_2(a)}$ (M2/M3)** were obtained.

In turns `053–057`, a test for the **strong claim** without Coxeter growth rate was initiated according to the REX 0.2.0 cycle (`KONTEKSTOI` → `TUTKI` → `KOETTELE` → `KIRJAA` → `VAIHDA KESKUSTELUA`): does another hyperbolic preflat exist outside of Crofton width? The first candidate — **hyperbolic mean width (`V2`/`I1`)** — failed in turn `055` due to the EPR pair value and lack of translation invariance. Next, hyperbolic volume and surface area (**`KOETTELE V3`**) will be tested as a negative control, and possible weighted/gauge field variations of Crofton width (`056–057`) will be mapped.

## 2. Key Results, Self-Corrections, and Model Accounting (001–057)

### A. Foundation and Course Corrections (`001–028`)
* **Phase 1 (`004`):** Euclidean core, four fundamental laws, mean width law, and sum law (Strassen connection) documented.
* **Obstacles of indefinite metric (`005–008`):** Direct pseudo-Euclidean substitution breaks down; the candidate D for the sum of pairs was refuted (`007`); the hyperboloid of spatial directions $\mathbb{H}^n$ is non-compact, while null directions do not determine $\ge 2$D geometry.
* **Hyperbolic Crofton width (`009–024`):** The quermassintegral $W_1$ was replaced by the canonical hyperbolic **Crofton width** $W_C(S) = \tfrac{1}{2}\operatorname{perim}(\operatorname{conv}(S))$ (Liouville–Santaló measure, $\mathrm{SL}_2(\mathbb{R})$-invariant; Lean 4: `smithian-rr/atg`). Eto (2026) shows that the Crofton functional is *preflat*, not automatically *flat*, and for intersecting covers $W_C$, it is strictly subadditive ($W_{\text{sum}} < W_1 + W_2$).

### B. Multi-dimensional Spectrum, Minimum Model M1 and L1–L2 Audit (`029–039`)
* **Comparison of three spectral quantities (`029–031`):** For four hyperbolic triangle groups ($\Delta(2,3,7)$, $\Delta(2,3,8)$, $\Delta(3,3,4)$, $\Delta(4,4,4)$), geometric quantities (Crofton width $W_C$ and area $A = \pi(1 - \tfrac{1}{p} - \tfrac{1}{q} - \tfrac{1}{r})$) are ordered identically, but the Coxeter group growth rate $\tau$ is ordered inversely ($\Delta(4,4,4)$ has the smallest $\tau \approx 1{,}0322$ but the largest $W_C \approx 2{,}2929$).
* **Vector-form `add_dsum` and M1 audit (`032–038`):** In the L2 test, the exact growth rate of $\Delta(3,3,4)$ was retrieved from NumberDB ($\tau \approx 1{,}401268$, $\log\tau \approx 0{,}3374$; ratio $\log\tau/(W_C\ln 2) \approx 0{,}398$).
* **L1 audit and key corrections (`039`):**
  1. **Correction to direct product:** With constant-form word length $\tau(G_1 \times G_2) = \max(\tau_1, \tau_2)$ (not $\tau_1\tau_2$, as assumed in turn `034`), subadditivity is never broken in a direct product; instead, the free product breaks it ($\tau(\mathbb{Z}*\mathbb{Z}) = 3 > 1+1$).
  2. **Constraint of integer-valued $q$:** The example $F=0{,}3$ from turn `036` is not realizable with integer $q \ge 2$ (for $\Delta(2,3,7)$, $q=2 \implies F \approx 0{,}502$).
  3. **Division of the claim:** The *strong claim* (another hyperbolic tensor preflat with a different threshold) is an open conjecture and Coxeter growth rate is ruled out; the *weak claim* (dependence on relative size and overlap in the pure Crofton framework) is provable.

### C. Pure Crofton Framework: Three Regions, $\kappa = 2^{-H_2(a)}$ and General Theorem M0 (`040–052`)
Let the Crofton widths of two configurations be $w_1 \le w_2$ and the width of the union be $w_{\text{sum}} \in [w_2, w_1+w_2]$, and define $a = w_1/w_{\text{sum}}$, $b = w_2/w_{\text{sum}}$, $s = a+b \ge 1$. For a base-2 spectral point, the `add_dsum` condition reduces to the form $g(q_1, q_2) := \frac{q_1^a q_2^b}{q_1 + q_2} \le 1$ (`042`, also corrected the $w_{\text{sum}}$ table confusion in `040–041`):

* **Classification of three regions (`042–044`):**
  * **Region A ($s = 1$, disjoint covers):** Pure subadditivity — `add_dsum` always holds (AM–GM).
  * **Region B ($s > 1, b < 1$, partial overlap without containment):** Violation is inevitably **windowed** on a finite interval $[q_2^-, q_2^+]$ when $q_1 > q_1^* = [b^b(1-b)^{1-b}]^{-1/(s-1)}$. Persistent violation does not occur because $g(q_2) \to 0$ at both ends (`044`). The symmetric condition $q_1=q_2=q$ is violated as soon as $q > 2^{1/(s-1)}$.
  * **Region C ($b = 1$, containment $w_{\text{sum}} = w_2$):** The only case of **persistent violation** ($q_2 > q_1/(q_1^a - 1)$).
* **Divergence of the uniform constant (`045`):** Due to homogeneity $g(\lambda q_1, \lambda q_2) = \lambda^{s-1} g(q_1, q_2)$, a finite uniform weak-subadditivity constant $C_{\min}(a,b) = \sup_{q_1,q_2\ge 2} g$ **does not exist** ($C_{\min} = \infty$ whenever $s > 1$).
* **Exact scaling law and binary entropy constant $\kappa$ (`046–047`):** For a restricted alphabet size $q_i \le Q$, a **corrected exact result (`047`, corrected the formula $h(b)$ from turn `046`)** is obtained:
  $$C_{\min}(a,b;Q) = \kappa\, Q^{s-1}, \qquad \kappa = h(a) = a^a(1-a)^{1-a} = 2^{-H_2(a)},$$
  which holds **exactly** for all $Q \ge Q_0 = 2(1-a)/a$ (numerically verified with the $\Delta(2,3,7) + \Delta(3,3,4)$ pair at seven degrees of overlap).
* **Non-Coxeter polygons and shape independence (`048–050`):** The impossibility of a hyperbolic rectangle was corrected (`049`, angle sum $< 2\pi$); with two differently shaped hyperbolic **right-angled pentagons** ($w \approx 2{,}70$, $a = 2/3$) constructed using Sommerville's formulas, an identical $\kappa \approx 0{,}529$ was obtained, demonstrating that $\kappa$ depends only on the relative width $a$.
* **General preflat theorem M0 and $\kappa$ comparison (`051–052`):** The preflat theory in the literature (Eto 2026, Proposition 3.7) provides a weakened sum law for all preflats (regardless of shape)
  $$R_y(S+T) \le 2\max\bigl(R_y(S), R_y(T)\bigr) \iff F(S+T; y) \le \max\bigl(F(S;y), F(T;y)\bigr) + w(y)\log 2.$$
  In a concrete comparison (`052`, $\Delta(2,3,7)$ + right-angled pentagon, $W_{\text{sum}} = 2{,}8$, $q=4$), the general M0 bound gives a loose upper bound $8{,}191$ (actual $5{,}6$), while the $\kappa$ refinement yields $C_{\min}(4) \approx 0{,}77 < 1$ and an explicit threshold.

### D. REX 0.2.0 testing of the strong claim: alternative hyperbolic preflats (`053–057`)
* **Contextualization and research question (`053`, `KONTEKSTOI`):** The question was narrowed down to whether there exists a hyperbolic preflat that does not reduce to Crofton width $W_C$ and whose `add_dsum` violation threshold differs from that of Crofton width (Coxeter growth rate excluded in L1 audit `039`). The relationship of Eto's (2026) Proposition 3.7 to previous work was confirmed: M0 is a universal upper bound for all preflats, M2/M3 is a Crofton-specific refinement, and the question of whether `(add)` follows from the full axioms remains open.
* **Candidate mapping (`054`, `TUTKI`):** Eto (2026) shows that the *arithmetic* Grothendieck functional satisfies all axioms except the sum law (demonstrating the breadth of the preflat class on the arithmetic side, but not providing a hyperbolic preflat). Three claims were named for the hyperbolic side:
  * **V1:** In hyperbolic geometry, no preflat functional other than Crofton width $W_C$ is known.
  * **V2 / I1:** Hyperbolic mean width as a distinct hyperbolic preflat.
  * **V3 / I2:** Hyperbolic volume and surface area do not satisfy the preflat axioms (negative control).
  * **Side path:** Grothendieck-type hyperbolic preflat (tensor norms and Grothendieck's inequality).
* **Failure of mean width (`055`, `KOETTELE V2`):** **V2 failed** at its weakest step (EPR pair value and lack of translation invariance). Since there is no translation invariance in hyperbolic space, integration over directions is not invariant; in hyperbolic geometry, there are several mutually incompatible concepts of width (Santaló, Fillmore, Lassak, Leichtweiss), and none of them yield a consistent EPR pair value $d_{\mathbb{H}}(p,q)\log q$ for two points. Thus, **V1 was partially confirmed** regarding mean width.
* **Logging and future plan (`056–057`, `KIRJAA` & `VAIHDA KESKUSTELUA`):** The status of the identifiers was compiled, and **`KOETTELE V3`** (hyperbolic volume and surface area as a negative control) was defined as the next discriminative test, after which potential **Crofton width variants** (with different weightings or measure fields) will be mapped. The return condition for the Grothendieck side path was refined: it activates only if `V3` holds and no Crofton variants are found.

### E. Accounting of minimal models and active claims
| ID | Definition and assumptions | Status & coverage (`057`) |
| :--- | :--- | :--- |
| **M0 (general preflat)** | $F(S+T;y) \le \max(F(S;y),F(T;y)) + w(y)\log 2$ | **General, shape-independent** result for all preflats (`051`, Eto Prop. 3.7). |
| **M1 (Coxeter independence)** | $\Delta(2,3,7)$, $F=0{,}3$, $F_{\text{growth}} \equiv \log\tau$ | **Audited & bounded (`037–039`):** $F=0{,}3$ not integer-$q$; Coxeter growth rate excluded from preflat candidates. |
| **M2 (restricted alphabet size)** | Pure Crofton, 2 components, $2 \le q_i \le Q$ | **Exact (`045, 047`):** $C_{\min}(Q) = \kappa Q^{s-1}$ for all $Q \ge Q_0 = 2(1-a)/a$. |
| **M3 (normalized $\kappa$)** | $\kappa = h(a) = 2^{-H_2(a)}$, $a = w_1/w_{\text{sum}}$ | **Exact within M2 (`047–050`);** shape-independent, depends only on $a$. |
| **V1 (Uniqueness of Crofton)** | No hyperbolic preflat other than $W_C$ is known | **Partially confirmed (`055–057`):** hyperbolic mean width excluded; `V3` and Crofton variants open. |
| **V2 / I1 (hyp. mean width)** | Hyperbolic mean width as a distinct preflat | **Failed (`055`):** does not satisfy the EPR pair value $d_{\mathbb{H}}(p,q)\log q$ or translation invariance. |
| **V3 / I2 (volume/surface area)** | Hyperbolic volume and surface area are not preflats | **Untested (`054–057`):** negative control; designated as the next test (`KOETTELE V3`). |

## 3. Rejected, Overturned, and Corrected Lines
* **006-A:** Absolute value interval $|d^2|^{1/2}\log d$ (violates causality and the triangle inequality).
* **006-D (overturned `007`):** Sum of spatial pairs (does not reduce to the Euclidean mean width $\ge 3$ for a point).
* **007-a:** Causal diamond / truncation (violates Lorentz invariance).
* **008-A & 008-B:** Spatial diameter (too coarse) and of null directions $\sqrt{W_+ W_-}$ (with triangle $1{,}366 \neq 1{,}5$).
* **010-$W_1$ (replaced by `011`):** Hyperbolic quermassintegral $W_1$ was replaced by the canonical Crofton width $W_C$.
* **034/036 (corrected `039`):** Assumption $\tau(G_1\times G_2)=\tau_1\tau_2$ overturned (correct: $\max(\tau_1,\tau_2)$); $F=0{,}3$ does not hold for integer $q$.
* **040–041 (corrected `042`):** Calculation error in L3 table $w_{\text{sum}}=1{,}5$ vs. $1{,}25$ corrected with a general formula.
* **045:** Finite uniform $C_{\min}$ for unbounded $q$ impossible ($C_{\min} = \infty$ whenever $s>1$).
* **046 (corrected `047`):** $\kappa = h(b)$ corrected to the form $\kappa = h(a)$ ($a = w_1/w_{\text{sum}}$).
* **048 (corrected `049`):** A hyperbolic 4-sided rectangle does not exist; replaced by a right-angled pentagon.
* **054–055 (V2 / I1, failed `055`):** Hyperbolic mean width (*mean width*; Santaló, Fillmore, Lassak, Leichtweiss) as a second hyperbolic preflat — failed due to the EPR pair value $d_{\mathbb{H}}(p,q)\log q$ and the lack of translation invariance.

## 4. Key Sources and Formalizations
* **Tokuhiro Eto (2026):** *The Integers We Thought We Knew: Arithmetic Tensor Geometry through the Proofs of Alpöge and OpenAI* (arXiv:2612.39031, Lean — preflat vs. flat, Proposition 3.7 weakened sum laws, arithmetic Grothendieck functional).
* **smithian-rr/atg & smithian/atg (2026):** *Crofton Tensor Geometry: Hyperbolic Phase Shifts, Cut-Capacity Cones, and Modulo-$p^q$ Slice-Rank Rigidity in Lean 4*.
* **Sekinal/atg-theory (Chapter V):** *Hyperbolic Tensor Geometry* ($\le 4$ points; entire plane open).
* **Knoerr (2026):** *Hadwiger's Theorem on hyperbolic space* & *Monotone Hadwiger Theorems on Spherical and Hyperbolic Convex Sets*.
* **Bernig, Faifman & Solanes (2022):** *Crofton formulas in pseudo-Riemannian space forms* (Compositio Mathematica — distributions, signature independence).
* **Santaló / Fillmore / Lassak / Leichtweiss:** Mutually distinct concepts of width in hyperbolic space (cited `010`, `055`).
* **Funk geometry (January 2026):** *Cauchy's Surface Area Formula in the Funk Geometry*.
* **NumberDB / Kellerhals & Liechti (2023) / Howarth & Nagnibeda (2025):** Growth rates of hyperbolic Coxeter triangle groups ($\Delta(2,3,7)$ Lehmer's number, $\Delta(3,3,4) \approx 1{,}401268$).
* **Sommerville / hyperbolic trigonometry:** Side formulas for right-angled hyperbolic pentagons.
* **hexagonmath.org (December 2026):** *Berger masses, Cayley–Menger determinants and cross-ratios in the geometry of tensor prices*.

## 5. Parallel Open Return Points (see `DECISION_TREE.md`)
* **Path 1 (side paths):** **1a** Funk geometry Crofton formula; **1b** pseudo-Riemannian Crofton distributions (Bernig–Faifman–Solanes 2022); **1c** monotone Hadwiger theorems; **1d** hyperbolic Ambartzumian–Pleijel identity.
* **Sub-projects along Path 2:** Grothendieck-type hyperbolic preflat (return condition `057`: activates only if `V3` holds and no Crofton variants are found), L1 route (a) (Coxeter bridge, `039`), calculation of the area threshold (`033`), Gromov norm & quantum resource theory (`027`), non-convex sets / weighted measures (`044`), two-component Minkowski functional $F=(F_{\text{space}}, F_{\text{time}})$ (`006/007`), Path B (`016`), entire hyperbolic plane $>4$ points (`011`).

## 6. Open Steps (Next Discussion)
1. **`KOETTELE V3` — Hyperbolic volume and surface area as a negative control (`056–057`):** Explicitly check whether hyperbolic volume and surface area satisfy the EPR pair value $F = d_{\mathbb{H}}(p,q)\log q$ and additivity in the tensor product (immediate next starting prompt from turn `057`).
2. **Mapping of Crofton width variants (`055–057`):** If `V3` holds, investigate whether there exist Crofton width variants defined with different weightings or different measure fields that satisfy the preflat axioms but differ in their `add_dsum` threshold. If no variants are found, activate the **Grothendieck-type hyperbolic preflat** side path according to the return condition.
3. **Automated and formal commensurability check (`042–052`, Colab/Python):**
   * Check the exact relationship between the M0 theorem ($F(S+T) \le \max(F_1,F_2) + W_{\text{sum}}\log 2$; Note the distinction between `+` and `⊕` in Eto's Proposition 3.7) and the M2/M3 model ($g = q_1^a q_2^b/(q_1+q_2)$, which assumes $F_{\text{sum}} = F_1 + F_2$), and clarify the notation of turn `052` ($Q_0 = 2(1-a)/a$ as the exactness threshold vs. $Q_{\text{crit}} = \kappa^{-1/(s-1)}$ as the breakdown threshold).
   * Calculate the actual perimeter of the hyperbolic union $\operatorname{conv}(P_1 \cup P_2)$ and $W_{\text{sum}}$ for concrete overlapping vertices using Python/Colab.
4. **Generalization to $N \ge 3$ components & bridge back to the Minkowski metric (Phase 3 or Path 1a/1b):** Investigate (i) how the trichotomy (Regions A, B, C) and the entropy constant $\kappa = 2^{-H_2(a)}$ generalize to $N$ overlapping configurations, and (ii) whether the weakened preflat sum law (M0) transfers to Funk geometry (Path 1a), pseudo-Riemannian Crofton distributions (Path 1b), or two-component Minkowski theory $F = (F_{\text{space}}, F_{\text{time}})$.

## 7. Working Principle: Dead Ends, Reformulation, and Sketching New Mathematics
This is an exploratory development program, not merely a literature review. Ready-made, directly applicable mathematics likely does not yet exist. If the research hits a dead end or a structural obstacle (such as the violation of known axioms), **do not stop at a mere "this is an open problem" statement**, but move into an exploratory and constructive mode:

1. **Reformulation of the objective or representation:** Evaluate whether the obstacle requires replacing the current concept (e.g., Crofton width or sum law) with a new representation, a weakened/modified set of axioms, or the definition of an entirely new mathematical object.
2. **Bold and counter-intuitive experiments:** Openly propose solutions that may not initially appear intuitively correct or consistent with established theory (e.g., divergent measure, signature, normalization, or substitution structures).
3. **Structural analogies from other fields:** Actively seek innovative analogies from the mathematical tools of both Euclidean and hyperbolic geometry, as well as linear and nonlinear systems (e.g., integral geometry, cone and operator duality, tropical / max-plus algebra, nonlinear analysis, geodesic flows, subadditive ergodic theory, thermodynamic formalism, phase transitions, and renormalization).
4. **Epistemic discipline and testability:** Always clearly distinguish between *(a) established results found in the literature* and *(b) original speculative constructions or analogies*. Attach to each new proposal at least one concrete toy example or counter-example (e.g., a 2–4 point configuration or a computable limiting case) with which the idea can be immediately tested or refuted.