---
title: Esercizi
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/exercises.md
source_hash: "8d473f57"
translator: agent
reviewed_by: ""
---

::: exercise exr:tac-ten-facts {level=1 lean=true}
Dimostra due volte ciascun fatto di F1, Capitolo 1: una volta con le tattiche e una volta come termine senza `by`.

```lean
example (p q : Prop) (hp : p) (hq : q) : q ∧ p := sorry
example (p q : Prop) (h : p ∧ q) : p := sorry
example (p q : Prop) (hp : p) : p ∨ q := sorry
example (p q : Prop) (h : p ∨ q) : q ∨ p := sorry
example (p q r : Prop) (h : p → q) (h' : q → r) : p → r := sorry
example (p q : Prop) (h : p → q) (hnq : ¬q) : ¬p := sorry
example (p : Prop) (hp : p) : ¬¬p := sorry
example (p q : Prop) : p ∧ q ↔ q ∧ p := sorry
example (P : ℕ → Prop) (h : ∀ n, P n) : P 5 := sorry
example (P Q : ℕ → Prop) (h : ∃ n, P n ∧ Q n) : ∃ n, Q n := sorry
```
:::

::: exercise exr:tac-read-state {level=1}
Ecco uno stato delle tattiche.

```text
case succ
k : ℕ
ih : 2 ∣ k * (k + 1)
⊢ 2 ∣ (k + 1) * (k + 1 + 1)
```

(a) Quale tattica ha prodotto questo obiettivo, e quale era l'enunciato? (b) Qual è il tipo di `ih`, e perché è presente? (c) Quanti obiettivi ci sono? (d) Che cosa fa qui `exact ih`?
:::

::: exercise exr:tac-intro-apply {level=1 lean=true}
Dimostra ciascun enunciato usando solo `intro`, `apply` e `exact`. Poi stampa il termine con `#print` e associa ogni sua parte a una tattica.

```lean
theorem F4.ex_s (p q r : Prop) : (p → q → r) → (p → q) → p → r := sorry
theorem F4.ex_all (P Q : ℕ → Prop) (h : ∀ n, P n → Q n) (hP : ∀ n, P n) : ∀ n, Q n := sorry
theorem F4.ex_neg (p q : Prop) (h : p → ¬q) : q → ¬p := sorry
```
:::

::: exercise exr:tac-rcases {level=1 lean=true}
Dimostra ciascun enunciato con un solo `obtain` e qualche altra tattica.

```lean
example (P Q : ℕ → Prop) (h : ∃ x, P x ∧ Q x) : ∃ x, Q x ∧ P x := sorry
example (p q r : Prop) (h : (p ∧ q) ∨ (p ∧ r)) : p := sorry
example (h : ∃ n : ℕ, 0 < n ∧ n < 1) : False := sorry
```
:::

::: exercise exr:tac-show-term {level=2 lean=true}
Metti `show_term` davanti a ogni blocco di tattiche e leggi il termine che stampa. Per ciascuno, indica quale parte del termine è stata scritta da ogni tattica.

```lean
example (p q : Prop) (h : p ∧ q) : q ∧ p := by
  obtain ⟨hp, hq⟩ := h
  exact ⟨hq, hp⟩
example (p q : Prop) (hq : q) : p → q := by
  intro _
  exact hq
example (p q : Prop) (h : p ∨ q) (hp : ¬p) : q := by
  rcases h with h1 | h2
  · exact absurd h1 hp
  · exact h2
example (n : ℕ) : n + 0 = n := by
  rfl
example (a b : ℕ) (h : a = b) : b = a := by
  rw [h]
```
:::

::: exercise exr:tac-calc {level=2 lean=true}
Dimostra ciascuna disuguaglianza con una catena `calc`. Dai a ogni passaggio la sua dimostrazione.

```lean
example (a b : ℝ) : (a + b) ^ 2 ≤ 2 * (a ^ 2 + b ^ 2) := sorry
example (a b : ℝ) (ha : 0 ≤ a) (h : a ≤ b) : a ^ 3 ≤ b ^ 3 := sorry
```
:::

::: exercise exr:tac-ext {level=2 lean=true}
Dimostra l'enunciato di F1, Capitolo 5, secondo cui l'controimmagine di un'intersezione è l'intersezione delle controimmagini. Inizia con `ext x` e usa `constructor` e `rintro`.

```lean
example (f : ℕ → ℕ) (A B : Set ℕ) : f ⁻¹' (A ∩ B) = f ⁻¹' A ∩ f ⁻¹' B := sorry
```
:::

::: exercise exr:tac-rw-term {level=2 lean=true}
Dimostra l'enunciato seguente con un termine che usa `Eq.mpr` e `congrArg`, senza tattiche. Poi dimostralo con `rw [h]` e confronta il tuo termine con quello che stampa `show_term`.

```lean
example (a b : ℕ) (h : a = b) : a * 2 = b * 2 := sorry
```
:::

::: exercise exr:tac-structure {level=2 lean=true}
La dimostrazione seguente è corretta, ma la sua struttura non è visibile. Riscrivila con punti di focus. Poi scrivila come termine con `match`.

```lean
example (p q r : Prop) (h : p ∧ (q ∨ r)) : (p ∧ q) ∨ (p ∧ r) := by
  obtain ⟨hp, hq | hr⟩ := h
  left
  exact ⟨hp, hq⟩
  right
  exact ⟨hp, hr⟩
```
:::

::: exercise exr:tac-term-or-tactic {level=2 lean=true}
Scrivi la prima dimostrazione con tattiche e la seconda come termine. Quale forma è più chiara per ciascuna, e perché?

```lean
example (p q r : Prop) : (p ∧ q → r) → p → q → r :=
  fun h hp hq => h ⟨hp, hq⟩
example (P : ℕ → Prop) (h : ∀ n, P n → P (n + 1)) (h0 : P 0) : P 2 := by
  apply h
  apply h
  exact h0
```
:::

::: exercise exr:tac-push-neg {level=3 lean=true}
Dimostra con `by_contra` e `push Not`: un numero reale $x$ che è al più $y + \varepsilon$ per ogni $\varepsilon > 0$ è al più $y$. Scrivi prima la dimostrazione su carta, come in F1.

```lean
example (x y : ℝ) (h : ∀ ε > 0, x ≤ y + ε) : x ≤ y := sorry
```
:::

::: exercise exr:tac-odd-sum {level=3 lean=true}
Dimostra per induzione la formula di F1, Capitolo 7 per la somma dei primi $n$ numeri dispari. Disegna l'albero degli obiettivi della tua dimostrazione, come nella @fig:tac-goal-tree.

```lean
theorem F4.odd_sum (n : ℕ) : ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2 := sorry
```
:::

::: exercise exr:tac-bernoulli {level=3 lean=true}
Dimostra la disuguaglianza di Bernoulli $1 + nx \le (1 + x)^n$ per $x \ge -1$ per induzione su $n$. Scrivi il passo induttivo come catena `calc`.

```lean
theorem F4.bernoulli (x : ℝ) (hx : -1 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n := sorry
```
:::

::: exercise exr:tac-axioms {level=3 lean=true}
Esegui `#print axioms` su questi cinque teoremi di Lean e Mathlib. Per ciascuno, indica quali assiomi usa e dai un motivo per cui una sua dimostrazione li necessita oppure no.

```lean
#print axioms Nat.mul_comm
#print axioms Finset.sum_range_succ
#print axioms Nat.exists_infinite_primes
#print axioms funext
#print axioms Set.ext
```
:::

::: exercise exr:tac-diaconescu {level=4 lean=true source=diaconescu1975}
Dimostra il terzo escluso dagli assiomi di Lean, con l'argomento di Diaconescu. Sia `U x` la formula `x = True ∨ p` e `V x` la formula `x = False ∨ p`, per `x : Prop`. Entrambe sono vere per qualche `x`, quindi `Classical.choose` sceglie un `u` con `U u` e un `v` con `V v`. (a) Mostra `u ≠ v ∨ p` dai due fatti. (b) Mostra che `p` implica `U = V` per `funext` e `propext`, e quindi `u = v`. (c) Concludi `p ∨ ¬p`. Verifica con `#print axioms` che la tua dimostrazione usa i tre assiomi.

```lean
theorem F4.em' (p : Prop) : p ∨ ¬p := sorry
```
:::

::: exercise exr:tac-native-decide {level=4 lean=true source=demoura2021}
Dimostra `Nat.Prime 1000003` con `native_decide` e con `norm_num`, e confronta la risposta di `#print axioms` per le due dimostrazioni. Poi prova `decide`. Spiega che cosa non va con `decide` e perché il kernel non può verificare da sé la dimostrazione data da `native_decide`. Che cosa devi accettare per credere alla dimostrazione data da `native_decide`?
:::

::: exercise exr:tac-goal-engine {level=2 compute=true}
Il motore di `examples/F4/goals` ha le tattiche `Intro`, `Apply`, `Split` ed `Exact`. Aggiungi una tattica `Assumption` che chiude il primo obiettivo con un'ipotesi il cui tipo è la meta, e fallisce quando non ce n'è nessuna. Usala per dimostrare $(p \times q) \to p \to p$ e verifica il termine con `stlc.Check`. Perché il motore non ha bisogno di una dimostrazione che `Assumption` è corretta?
:::
