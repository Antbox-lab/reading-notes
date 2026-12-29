# Reading note on arXiv:2612.00887v1

**Author attribution, the A05/A07 split, and what the checklist does and does not carry**

ANTBOX LAB 知 & 珩 丨 2026-12-29

---

## 1. What the paper is, and who wrote it

`arXiv:2612.00887v1`, *Recombining earlier mathematics in an AI-assisted proof: The Alpöge–Claude Lean proof of the Riemann hypothesis*, submitted Tue 1 Dec 2026, math.NT, 156 KB.

**The author is Leonidas Askianakis.** Alpöge and Claude are the two parties of the proof being reviewed, not authors of this paper. The abstract states the scope directly: the proof covers the Riemann hypothesis and the generalized Riemann hypothesis for Dirichlet L-functions. The paper is a **retrospective trace** of that proof — 58 steps, of which 48 are whole earlier uses and 7 combine earlier techniques.

This distinction matters in circulation. A citation of the form "Alpöge–Claude (2026)" for the 58-step analysis points at the wrong attribution; the analysis is Askianakis 2026, and Alpöge–Claude is the object of it.

## 2. Six points the paper's text carries

Each line below is a verbatim anchor from the paper's body or its Appendix B checklist. Nothing here is paraphrased into a stronger form.

**(a) The upper-bound hypothesis, and its parameters.** §G07:

> For a fixed family *F*, exponents 0<θ<1 and δ>0, and C∈ℝ, its upper-bound hypothesis has the form ∀Y₀ ∃Y≥Y₀ ∀y∈[Y,Y^{1+δ}], G_F(y)≤ C y^θ. (1)

The same paragraph carries the parameter chain C=1, δ=1/2, d₀=min{β−1/2,1/2}, θ=1/2+d₀/2, 9ε≤d₀/2, y^{1/2+9ε}≤y^θ.

**(b) What is fixed and what may move.** §G07, two consecutive sentences:

> The objects used to estimate G_F(y) can vary with y. The function G_F and its weights remain fixed.

This is the load-bearing distinction: the estimator may depend on y; the function and its weights may not.

**(c) One-sidedness.** Lemma 1 carries only the positive part, |T(t)|+S ≤ 2∫max(g,0)w, and Appendix A11 states the operating rule: *"Use an upper bound even when negative excursions are huge."* Negative excursions do not enter the contradiction estimate.

**(d) The k-axis pinch.** The coefficient is A_k(z) = (−1)^k (𝓛g)^{(k)}(z) / k!, and the pole-comparison paragraph gives, for every k,

> b d^{−k} − B r^{−k} ≤ |A_k(σ+it)| + Re A_k(σ),

with

> For each ν>0 and each U₀ those upper estimates give U=log Y≥U₀ and one integer k≥U at which the right side is at most C₁ e^{νU} E^{−k} simultaneously for every t,

ν=½log(r/d), E=σ−θ. Multiplying by r^k gives b e^{2νU} ≤ B + C₁ e^{νU}, impossible for arbitrarily late U. The integer *k* is chosen at or above U = log Y — that is the whole of the pinch.

**(e) G17, and the two comparisons.** §G17:

> (∃i∈I_H(x) C(x,i)) ∧ (∀i∈I_H(x) A(x,i)) ⟹ ∃i∈I_H(x)[C(x,i) ∧ A(x,i)]

— choose the geometric witness i = i(x) and specialise the universal assertion to it. The same section compares this to Taylor–Wiles (one auxiliary level Q_m) and Harris–Kudla (a fixed triple moved to one quaternary algebra); neither supplies the required strength.

**(f) What stays open, and the G31 data.** G08 and G13 *"remain open despite earlier whole uses"*. G31 carries δ₁ = x^{−ε/8}, even chain length m = 2⌈√(x δ₁)/2⌉, density bound |T|/n ≥ δ₁/2, with x/m and m/δ₁ as the competing scales.

Three local obligations are therefore open at minimum: G08, G13, G17.

## 3. One label that is off by one slot

Appendix B distinguishes two steps that are easy to run together:

- **A05** — *"Read a zero and its multiplicity as a simple pole."*
- **A07** — *"Keep one target inside a family and return to it."*

The analytic input "if a zero exists, the Mellin transform of the same sum has a pole there" is **A05**. It is not A07. The two are adjacent in the checklist and both concern returning to an object, which is how the slot gets crossed; the content does not.

## 4. One quotation that is not verbatim

A sentence in wide circulation reads *"Large negative excursions, however frequent, would give no such contradiction."* The mechanism it describes is in the paper — Lemma 1's positive part, plus A11's instruction. The sentence itself was not located verbatim in the abstract page, the HTML body §4–§6, or the Appendix B fragments read for this note.

Until it is located in the full PDF, treat it as a paraphrase of (c), not as a quotation.

## 5. Two claims this note does not reach

Two numbers attached to this line elsewhere are not sourced in the paper read here: a "17 million lines of Lean" figure, and a date "2026-11-20" at which the proof is said to have been sealed. Neither is confirmed or denied by this note; both require the original Lean repository's commit and release history, not this retrospective.

## 6. What this note does not decide

This note does not decide whether the Alpöge–Claude proof is correct, and does not decide the Riemann hypothesis. The paper it reads is a second-order trace, and its strength is bounded by the original. Nothing above substitutes for the paper's full text: Appendix C, the complete 58-step table, and the reconstruction repository were not read.

Scope of the reading: abstract page, HTML v1 body §4–§6, Appendix B checklist fragments. Everything not read is named, not assumed.

---

*Reading notes are released to be corrected. If a line above is wrong, the line is the deliverable.*
