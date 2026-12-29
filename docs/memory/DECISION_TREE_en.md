# DECISION TREE — ARITHMETIC_TENSOR_GEOMETRY_IN_MINKOWSKI_METRIC

**Coverage:** 001–057

Statuses: `chosen`, `unexplored` (open return point), `dead_end` (rejected/obstacle), `superseded` (falsified/replaced).

## [006] Candidates for a new geometric functional (A–D) (`clean/006.md`)
- **[dead_end] A:** Absolute value interval |d²|^(1/2) log d — *Causal structure vanishes and the triangle inequality is severely violated*
- **[unexplored] B:** Signed interval (real/imaginary) — *Lorentz scalar, but additivity does not extend to the absolute value*
- **[unexplored] C:** Complex / two-component cost F ∈ C or (F_space, F_time) — *Promising; reappears in section 007 as a requirement for the sum law*
- **[superseded] D:** Spatial projection / sum of pairs (causal cost) → `#007` — *Selected for testing; refuted in section 007 (≥3 points do not reduce to Euclidean)*

## [007] D fails in computational examples → three open primary problems (`clean/007.md`)
- **[chosen] Ongelma 1:** Substitute for Minkowski mean width (Lorentz-invariant, Euclidean reduction) → `#008` — *Cornerstone of the entire framework*
- **[unexplored] Ongelma 2:** Formulation of the two-component / complex sum law — *Time-like component required to prevent stacking of free terms*
- **[unexplored] Ongelma 3:** Complex or vector-valued extension of the Strassen spectrum — *Complexity theory question; pending resolution of problems 1–2*
- **[dead_end] Timantti (a):** Compactness via bounding (causal diamond) — *Violates Lorentz invariance: result depends on the chosen diamond*

## [008] Candidates for Minkowski mean width (A–D) + contingency plan (`clean/008.md`)
- **[dead_end] A:** Spatial diameter max √d² — *Too coarse: fails to distinguish between collinear and non-collinear configurations*
- **[dead_end] B:** Geometric mean of null directions √(W_+ W_-) — *Yields 1.366 for a triangle (Euclidean 1.5); null directions do not determine ≥2D geometry*
- **[chosen] C:** Hyperbolic integral geometry (Crofton formula & valuation theory) → `#009` — *The only Lorentz-invariant and geometrically rich candidate*
- **[unexplored] D:** Rest frame (T^μν) + Euclidean mean width — *Breaks down in degenerate cases; for limited use only*
- **[unexplored] Varapolku:** Restricted theory (spatial hypersurfaces only) — *Pragmatic contingency plan (e.g., holographic slices)*

## [010] Hyperbolic Hadwiger's theorem → selection of generators (`clean/010.md`)
- **[superseded] W₁:** First hyperbolic quermassintegral W₁ → `#011` — *Selected for testing; in step 011, Crofton width was found to replace W₁*
- **[dead_end] W_k / χ:** Other quermassintegrals (W_{n-1}) and Euler characteristic χ — *χ does not scale; curvature terms dominate at small scales*

## [011] Course correction: existing hyperbolic Crofton width (Lean 4) (`clean/011.md`)
- **[chosen] Crofton W_C:** Hyperbolic Crofton width with Liouville–Santaló measure (SL₂(R)-invariant) → `#012` — *Exact calibration croftonDist = dist; proven for ≤4 points*
- **[unexplored] Koko taso:** Existence of a cost function for the entire hyperbolic plane (>4 points) — *Open problem in Sekinal/atg-theory Chapter V*

## [013] Causal sum law in the hyperbolic Crofton framework (`clean/013.md`)
- **[chosen] add_dsum:** Analysis of the CroftonSpectralSystem.add_dsum structure in Lean formalization → `#014` — *Clarifies the independence of the positivity condition and the sum law*
- **[unexplored] Kaus. konveks.:** Causal convexity and valuation property without translation invariance — *Open candidate for additional structure to link the sum law to the Crofton measure*

## [016] Proceeding without a general add_dsum theory: Path A vs. Path B (`clean/016.md`)
- **[chosen] Polku A:** Restricted configurations where add_dsum is proven (hypRegularSquare, 2 points) → `#017` — *Selected in step 017: concrete, verifiable results first*
- **[unexplored] Polku B:** Conditional Strassen bounds under the CroftonSpectralSystem assumption — *Parallel line; builds upon Path A results*
- **[unexplored] Yleinen teoria:** General characterization for all add_dsum configurations (Eto 2026) — *Genuinely open problem; documented but does not halt progress*

## [018] Hyperbolic square (s=600) passes symmetric test → asymmetric tests (`clean/018.md`)
- **[chosen] Epäsymm. testi:** Asymmetric add_dsum test (triangle + square) and subadditivity analysis → `#019` — *Implemented in steps 019–020: revealed the division between disjoint and intersecting covers*
- **[unexplored] Alkulukurikkomus:** Searching for Eto (2026)-type two-prime violations in hyperbolic configurations — *Tests the boundary between preflat and flat classes on the hyperbolic plane*

## [020] Geometric classification: disjoint (additive) vs. intersecting (subadditive) covers (`clean/020.md`)
- **[chosen] Lean & k-gonit:** Numerical Lean mapping and regular k-gons (k=3–6) → overlap test → `#021` — *Implemented in steps 021–024; led to an explicit breakdown threshold in step 024*
- **[unexplored] Vain erilliset:** Restricted hyperbolic spectrum only for disjoint (additive) configurations — *Safe subclass where W_C is additive and add_dsum holds*

## [024] Overlapping triangle + square (w=2): breakdown threshold → strategic review (`clean/024.md`)
- **[chosen] Uusi suunta:** Mapping of alternative frameworks and goal reformulation → `#025` — *Initiated at point 025 after the publication of the GitHub Pages archive*
- **[unexplored] Kaus. eristys:** Causal isolation condition or restricted intersection to preserve the add_dsum condition — *Investigates whether causal isolation suffices for a physically meaningful hyperbolic spectrum*
- **[unexplored] Vaihe 3: 2-komp.:** Return to the two-component Minkowski functional F = (F_space, F_time) — *Couples the hyperbolic spatial sector to the timelike component*

## [025] Strategic branch: Path 1 (new geometries) vs. Path 2 (preflat spectrum) (`clean/025.md`)
- **[chosen] Polku 2:** Goal reformulation: independent preflat spectrum theory without the Strassen add_dsum condition → `#026` — *Selected at point 026 as the primary line; the obstacle is interpreted as a characteristic of hyperbolic theory*
- **[unexplored] Polku 1a: Funk:** Funk geometry as a unified framework (Euclidean, Minkowski, Hilbert, hyperbolic) — *Side path (return point 1): January 2026 Cauchy–Crofton formula in Funk geometry*
- **[unexplored] Polku 1b: Jakaut.:** Pseudo-Riemannian Crofton formulas with distributions (Bernig–Faifman–Solanes 2022) — *Side path (return point 2): formally signature-independent Alesker Radon transform*
- **[unexplored] Polku 1c: Monot.:** Monotonic Hadwiger theorems on hyperbolic convex sets (September 2026) — *Side path: coupling of monotonic valuations to subadditivity*
- **[unexplored] Polku 1d: A–P:** Hyperbolic Ambartzumian–Pleijel identity as an alternative Crofton structure — *Side path: alternative route to the Crofton formula and isoperimetric inequality*

## [027] Path 2: Preflat spectrum S_H = (y, δ) and three hyperbolic analogies (`clean/027.md`)
- **[chosen] Coxeter-testi:** Growth rate analogy of hyperbolic Coxeter groups (Δ(2,3,7) → 4 triangle groups) → `#028` — *Extended at points 028–031: growth rate τ and geometric size (W_C, A) are ordered differently*
- **[unexplored] Gromov-normi:** Hyperbolic volume and Gromov norm as an additive reference point — *Additive for compositions (||M#N|| = ||M||+||N||), subadditive in isometric gluing (Kuessner)*
- **[unexplored] Kvanttiresurssi:** Subadditivity of quantum entanglement and obstacles to additivity in resource theory — *Direct structural connection: tensor-additive vs. subadditive resource monotones*
- **[unexplored] Berger/Cayley:** Berger masses and Cayley–Menger determinants (Euclidean W vs. hyperbolic semi-perimeter) — *Literature hint from sources in point 027 (hexagonmath.org, December 2026)*

## [032] Multidimensional spectrum → vector-form add_dsum and independence test (`clean/032.md`)
- **[chosen] M1: Δ(2,3,7):** Growth rate vs. Crofton threshold: explicit minimal model M1 (033–037) → `#033` — *Led to the M1 audit and the naming of extensions L1–L3 in section 037*
- **[unexplored] Pinta-alakynnys:** Exact breakdown threshold of area dimension for hyperbolic configurations — *Remained a side branch from section 033 (area correlates with W_C but scales differently)*

## [037] Audit of minimal model M1 → extensions L1, L2, and L3 (`clean/037.md`)
- **[chosen] L2: Δ(3,3,4):** Strictest family test: exact growth rate of Δ(3,3,4) τ ≈ 1.4013 (ratio 0.398) → `#038` — *Implemented in section 038: confirmed the independence direction within the family, left L1 open*
- **[superseded] M1 (F=0,3):** Value F = 0.3 for the Δ(2,3,7) triangle with integer indices → `#039` — *In section 039, it was shown that F = 0.3 is not satisfied for integer-valued q ≥ 2 (q=2 → F ≈ 0.502)*

## [038] L2 complete → selection between critical L1 and L3 (`clean/038.md`)
- **[chosen] L1 (kriittisin):** Audit of F_growth ≡ log τ identification and Coxeter bridge (paths a and b) → `#039` — *Selected in section 039: revealed scale mismatch and ambiguity of the sum operation*
- **[superseded] L3 (suoraan):** Non-identical and non-Coxeter configurations without L1 verification → `#040` — *Moved to pure Crofton form after L1 in section 040*

## [039] L1 audit: correction τ(G₁×G₂)=max → strong conjecture vs. weak claim (`clean/039.md`)
- **[chosen] Reitti (b) + L3:** Weak claim in a pure Crofton framework without Coxeter bridge (040–044) → `#040` — *Led to the general breakdown threshold (042) and classification into three regions (043–044)*
- **[unexplored] Reitti (a): Coxeter:** Strong claim (open conjecture): tensor bridge for log τ & sum operation (× vs. *) — *Separate subproject: in direct product τ=max (no breakdown), in free product τ(Z*Z)=3>2; strong claim tested for other functionals in steps 053–057*
- **[dead_end] log τ additiiv.:** Assumption τ(G₁ × G₂) = τ₁ τ₂ with direct product word metric — *Refuted in section 039: with standard word metric τ(G₁ × G₂) = max(τ₁, τ₂)*

## [044] Trichotomy (A, B, C): no permanent breakdown without containment (b < 1) (`clean/044.md`)
- **[chosen] Uniformi C?:** Can a uniform constant C > 1 be constructed for non-contained configurations? → `#045` — *Tested in section 045: homogeneity forces C_min = ∞ for all s > 1*
- **[unexplored] Ei-konveksit:** Exceeding the Crofton constraint with non-convex sets or weighted measures — *Open direction if permanent breakdown is sought without containment*

## [045] Uniform C_min = ∞ whenever s > 1 → transition to models M2 and M3 (`clean/045.md`)
- **[chosen] M2 + M3 (κ):** Restricted alphabet size q_i ≤ Q (M2) and normalized binary entropy constant κ (M3) → `#046` — *Led to the exact scaling law C_min(Q) = κ Q^(s-1) and correction κ = h(a) in section 047*
- **[dead_end] Uniformi C:** Finite uniform weak-subadditivity constant for unbounded q ≥ 2 — *Impossible whenever s > 1 due to the homogeneity g(λq₁, λq₂) = λ^(s-1)g*

## [047] Correction κ = h(a) = 2^(-H₂(a)) (exact Q ≥ Q₀) → non-Coxeters and general theorem (`clean/047.md`)
- **[chosen] Ei-Coxeter → M0:** Right-angled pentagons (048–050), general preflat theorem M0 (051), and comparison (052) → `#048` — *Confirmed the independence of κ from form and the general M0 bound F(S+T) ≤ max(F₁,F₂) + w log 2*
- **[superseded] κ = h(b):** Formula from section 046 as a function of the larger share b → `#047` — *Corrected in section 047: the constraint q_i ≤ Q forces the optimum to the smaller share a = w₁/w_sum*
- **[dead_end] Hyp. suorakulmio:** Hyperbolic rectangle with four right angles (proposed in 048) — *Corrected in section 049: angle sum of a hyperbolic quadrilateral < 2π → replaced with a pentagon*

## [052] General preflat bound M0 (+ w log 2) vs. κ-refinement (0.77 < 1) → REX follow-up question (`clean/052.md`)
- **[chosen] Vahva väite (REX):** Does another hyperbolic preflat exist outside Crofton width (without Coxeter growth rate)? → `#053` — *Selected in turn 053 (REX 0.2.0 CONTEXTUALIZE) to test the multi-dimensionality of the hyperbolic spectrum*
- **[unexplored] Colab/Lean-audit:** Verification of commensurability and numerical values (042–052) between M0 and M2/M3 models — *Checks the direct sum F_sum definition (w_sum log q vs. F₁+F₂) and exact hyperbolic perimeters in Colab*
- **[unexplored] Minkowski / Vaihe 3:** Extension of the M0 theorem and κ-refinement to Minkowski signature (2-component F) — *Links the achieved hyperbolic preflat theory back to the project's original Minkowski objective*
- **[unexplored] Polku 1a/1b:** Return to Funk geometry or pseudo-Riemannian Crofton distributions in light of the M0 bound — *Tests whether the weakened preflat sum law (+ w log 2) transfers directly to the Funk or pseudo-Riemannian framework*
- **[unexplored] N ≥ 3 komponenttia:** Generalization of weak subadditivity and the κ-constant to the sum of three or more configurations — *Deconstructs the two-component constraint of the M2/M3 minimal models*

## [054] REX EXPLORE (053–054): Mapping alternative hyperbolic preflat candidates (V1–V3) (`clean/054.md`)
- **[superseded] V2 / I1: Keskileveys:** Hyperbolic mean width as a distinct hyperbolic preflat → `#055` — *Selected for testing in turn 054; failed in turn 055 due to the EPR pair value and lack of translation invariance*
- **[unexplored] V3 / I2: Tilavuus/ala:** Hyperbolic volume and surface area as a negative control (EPR condition & tensor product) — *Remained untested in turn 054; promoted as the next discriminative test in turns 056–057 (TEST V3)*
- **[unexplored] Grothendieck-sivu:** Grothendieck-type hyperbolic preflat (inspired by Eto 2026's arithmetic functional) — *Return condition refined in turn 057: activates only if V3 holds and no Crofton width variants are found*

## [055] REX TEST V2: Hyperbolic mean width fails on the EPR pair value → V1 is partially confirmed (`clean/055.md`)
- **[dead_end] V2 / I1 kaatunut:** Hyperbolic mean width (Santaló, Fillmore, Lassak, Leichtweiss) as a preflat candidate — *No translation invariance and no consistent EPR pair value d_H(p,q) log q for two points*
- **[chosen] Kirjaus & jatko:** V1 partially confirmed → REX record (056) and change of discussion (057) → `#056` — *Distinguishes tested V2 from untested V3 and introduces the question of Crofton width variations*

## [057] REX LOG & SWITCH DISCUSSION (056–057): Subsequent discriminative tests for the strong claim (`clean/057.md`)
- **[unexplored] KOETTELE V3:** Negative control: do hyperbolic volume and surface area satisfy the EPR condition and tensor product additivity? — *Designated as the next starting prompt in turn 057*
- **[unexplored] Crofton-muunnelmat:** Crofton width variations (different weightings or measure fields) with preflat axioms — *Tested after V3; if a variation with a different threshold is found, the strong claim gains its first candidate*
- **[unexplored] Grothendieck-preflat:** Grothendieck-type hyperbolic preflat (tensor norms & Grothendieck inequality) — *Fallback condition (057): activated only if V3 holds and no Crofton variations are found*
