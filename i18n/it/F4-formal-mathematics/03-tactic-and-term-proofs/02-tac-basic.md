---
title: Le tattiche fondamentali
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/02-tac-basic.md
source_hash: "de907cca"
translator: agent
reviewed_by: ""
---

Circa venti tattiche svolgono la maggior parte del lavoro nelle dimostrazioni di questo libro. Questa sezione le presenta in gruppi, nell'ordine delle regole logiche. Per ciascuna indica come cambia l'obiettivo e la parte di termine che la tattica scrive. I termini provengono da `show_term`, che la Sezione 3.4 spiega; qui basta leggerli.

## intro, exact e apply

Un obiettivo $p \to r$ richiede una funzione. La tattica `intro hp` ne inizia una: scrive `fun hp => ?m` e sposta `hp : p` nel contesto, così il nuovo obiettivo è `r`. La tattica `exact t` chiude l'obiettivo con il termine `t`, quando `t` ha il tipo della meta. La tattica `apply f` lavora a ritroso: quando `f : q → r` e la meta è `r`, scrive `f ?m` e lascia l'obiettivo `q` per l'argomento.

```lean
theorem F4.imp_trans (p q r : Prop) (hpq : p → q) (hqr : q → r) : p → r := by
  intro hp
  apply hqr
  apply hpq
  exact hp
```

Gli obiettivi dopo `intro hp` e dopo `apply hqr` sono questi; la @fig:tac-intro-apply mostra la variazione.

```text
p q r : Prop
hpq : p → q
hqr : q → r
hp : p
⊢ r
p q r : Prop
hpq : p → q
hqr : q → r
hp : p
⊢ q
```

::: figure fig:tac-intro-apply {fig=f4-tac-intro-apply width=1.0}
L'obiettivo prima e dopo `intro hp` e `apply hqr`, con le variabili `p q r : Prop` non mostrate. `intro` sposta nel contesto il membro sinistro della freccia. `apply hqr` fa corrispondere l'estremo `r` di `hqr : q → r` con la meta, e lascia la premessa `q` come nuovo obiettivo.
:::

Dopo `apply hpq` l'obiettivo è `p`, e `exact hp` lo chiude. Il termine ha un `fun` per l'`intro` e un'applicazione per ogni `apply`:

```lean
#print F4.imp_trans
```

```text
theorem F4.imp_trans : ∀ (p q r : Prop), (p → q) → (q → r) → p → r :=
fun p q r hpq hqr hp => hqr (hpq hp)
```

Quando `f` ha più premesse, `apply f` lascia un obiettivo per ciascuna premessa che non riesce a ricavare dalla meta. Quindi `apply` è la regola di F1 «per dimostrare $r$, basta dimostrare le premesse di un teorema che termina con $r$». La tattica `intro` funziona anche su un obiettivo `∀ x, P x`, poiché è anch'esso un tipo funzione: `intro x` introduce una nuova variabile `x` e l'obiettivo `P x`. Accetta più nomi in una volta sola, come in `intro x hx`.

## constructor, refine e use

La tattica `constructor` applica il primo costruttore adatto al tipo della meta, e lascia un obiettivo per ciascun argomento. Su `p ∧ q` scrive `And.intro ?left ?right`, come nella Sezione 3.1. Su `p ↔ q` scrive `Iff.intro` e lascia i due versi.

La tattica `refine t` è `exact t` con dei buchi: ogni `?_` in `t` diventa un nuovo obiettivo. Quindi `refine ⟨?_, ?_⟩` fa ciò che `constructor` fa su `p ∧ q`, e dà agli obiettivi i nomi `refine_1` e `refine_2`. Con `refine` puoi dare una parte del termine e lasciare il resto.

La tattica `use w` dimostra un obiettivo `∃ x, P x` con il testimone `w`. Lascia l'obiettivo `P w`, ma prima prova a chiuderlo con `rfl`. Qui l'obiettivo `7 * 7 = 49` si chiude subito:

```lean
example : ∃ n : ℕ, n * n = 49 := by
  use 7
```

Il termine è `Exists.intro 7 (Eq.refl (7 * 7))`: il testimone e una dimostrazione che `7 * 7` è uguale a sé stesso, che viene verificata perché `7 * 7` si calcola in `49`.

## Scomporre le ipotesi: obtain e rcases

Un'ipotesi `h : ∃ x, P x ∧ (Q x ∨ R x)` contiene tre pezzi: un testimone, una dimostrazione di `P x` e una dimostrazione di un `∨`. La tattica `obtain` con uno schema lo scompone in una sola riga. Lo schema `⟨x, hp, hq | hr⟩` dà un nome alle parti, e la barra suddivide il `∨` in due casi.

```lean
example (P Q R : ℕ → Prop) (h : ∃ x, P x ∧ (Q x ∨ R x)) :
    ∃ x, P x ∧ (R x ∨ Q x) := by
  obtain ⟨x, hp, hq | hr⟩ := h
  · exact ⟨x, hp, Or.inr hq⟩
  · exact ⟨x, hp, Or.inl hr⟩
```

Dopo l'`obtain` ci sono due obiettivi, uno per ciascun lato del `∨`, come mostra la @fig:tac-rcases-pattern:

```text
case inl
P Q R : ℕ → Prop
x : ℕ
hp : P x
hq : Q x
⊢ ∃ x, P x ∧ (R x ∨ Q x)

case inr
P Q R : ℕ → Prop
x : ℕ
hp : P x
hr : R x
⊢ ∃ x, P x ∧ (R x ∨ Q x)
```

::: figure fig:tac-rcases-pattern {fig=f4-tac-rcases-pattern width=1.0}
Come lo schema `⟨x, hp, hq | hr⟩` scompone `h : ∃ x, P x ∧ (Q x ∨ R x)`. Le parentesi angolari scompongono l'`∃` e il `∧` in tre parti e le nominano. La barra suddivide il `∨` in due obiettivi, `inl` e `inr`, che differiscono solo per l'ultima ipotesi.
:::

Il termine usa gli eliminatori dei tre tipi, uno dentro l'altro:

```text
Try this:
  [apply] exact Exists.casesOn h fun x h =>
    And.casesOn h fun hp right =>
      Or.casesOn right (fun hq => Exists.intro x ⟨hp, Or.inr hq⟩) fun hr => Exists.intro x ⟨hp, Or.inl hr⟩
```

La tattica `rcases h with ⟨x, hp, hq | hr⟩` equivale alla riga con `obtain`. La forma `obtain ⟨x, hx⟩ := t` scompone anche un termine `t` che non è ancora un'ipotesi, come un lemma applicato ad argomenti.

## left, right ed exfalso

Su un obiettivo `p ∨ q`, la tattica `left` sceglie il membro sinistro e `right` quello destro. Scrivono `Or.inl ?m` e `Or.inr ?m`. Su qualsiasi obiettivo, `exfalso` cambia la meta in `False`: scrive `False.elim ?m`, poiché una dimostrazione di `False` dimostra qualsiasi cosa.

```lean
example (p q : Prop) (hq : q) : p ∨ q := by
  right
  exact hq
example (p q : Prop) (hp : p) (hnp : ¬p) : q := by
  exfalso
  exact hnp hp
```

I termini sono `Or.inr hq` e `False.elim (hnp hp)`. Nella seconda dimostrazione, `hnp : ¬p` è una funzione dalle dimostrazioni di `p` alle dimostrazioni di `False`, quindi `hnp hp : False`.

## by_contra e push Not

La tattica `by_contra h` avvia una dimostrazione per assurdo: aggiunge la negazione della meta come `h` e mette `False` come meta. Qui dimostra che un numero minore di ogni $\varepsilon$ positivo è al più $0$.

```lean
example (x : ℝ) (h : ∀ ε > 0, x ≤ ε) : x ≤ 0 := by
  by_contra hx
  push Not at hx
  have h2 := h (x / 2) (by linarith)
  linarith
```

Dopo `by_contra hx` l'ipotesi è `hx : ¬x ≤ 0`. La tattica `push Not at hx` spinge la negazione all'interno, secondo le regole della negazione in F1, e dà `hx : 0 < x`:

```text
x : ℝ
h : ∀ ε > 0, x ≤ ε
hx : ¬x ≤ 0
⊢ False
x : ℝ
h : ∀ ε > 0, x ≤ ε
hx : 0 < x
⊢ False
```

Poi `h2 : x ≤ x / 2` deriva da `h` con $\varepsilon = x/2$, e `linarith` trova la contraddizione con $0 < x$.

Il termine di `by_contra` è `Classical.byContradiction fun hx => ?m`, oppure `Decidable.byContradiction` quando l'enunciato ha una procedura di decisione; qui l'ordine su `ℝ` ne ha una, per logica classica. Il termine del resto di questa dimostrazione è lungo. `show_term` ne stampa 200 righe, quasi tutte i passaggi che `linarith` e `ring` hanno trovato. Una tattica breve può stare per un termine lungo.

## specialize, have e show

La tattica `specialize h a` sostituisce un'ipotesi `h : ∀ x, P x` con `h : P a`. Non scrive alcun nuovo termine: nel termine finale, `h a` sta dove la dimostrazione usa `h`.

```lean
example (f : ℕ → ℕ) (h : ∀ n, f n = n + 1) : f 2 = 3 := by
  specialize h 2
  exact h
```

Dopo `specialize h 2` l'ipotesi è `h : f 2 = 2 + 1`, e `exact h` chiude l'obiettivo `f 2 = 3`, poiché `2 + 1` si calcola in `3`. Il termine è `h 2`.

La tattica `have h : A := t` aggiunge un'ipotesi `h : A` con la dimostrazione `t`, e `have h : A := by tac` ne aggiunge una con una dimostrazione con tattiche. La tattica `show B` cambia la meta in `B`, che deve essere uguale alla meta a meno di calcolo. È un controllo per il lettore, e fallisce quando `B` non è la meta:

```lean
example (a b : ℕ) (h1 : a ≤ b) (h2 : b ≤ a + 0) : a = b := by
  have h3 : b ≤ a := by simpa using h2
  show a = b
  omega
```

Con `show b = a` al posto di `show a = b`, Lean si ferma:

```text
error: `show` tactic failed, pattern
  b = a
is not definitionally equal to target
  a = b
```

## cases e induction

La tattica `cases n` suddivide secondo i costruttori del tipo di `n`. Per un numero naturale i casi sono `zero` e `succ k`. La tattica `induction n` fa lo stesso e aggiunge l'ipotesi induttiva nel caso `succ`. Il suo termine è un'applicazione del ricursore della @sec:typ-recursion; `#print` mostra `Nat.recAux`, una forma di `Nat.rec`. Nella forma `induction n with`, ogni riga nomina un caso e le sue variabili:

```lean
theorem F4.lt_two_pow (n : ℕ) : n < 2 ^ n := by
  induction n with
  | zero => norm_num
  | succ k ih =>
    rw [pow_succ]
    omega
```

Nel caso `succ`, l'obiettivo prima e dopo la riscrittura è:

```text
case succ
k : ℕ
ih : k < 2 ^ k
⊢ k + 1 < 2 ^ (k + 1)
case succ
k : ℕ
ih : k < 2 ^ k
⊢ k + 1 < 2 ^ k * 2
```

Il lemma `pow_succ` dice che $a^{n+1} = a^n \cdot a$. Dopo la riscrittura, `omega` vede `2 ^ k` come un'incognita $y$. Da $k < y$ ricava $k + 1 \le y$, e $y \ge 1$ dà $k + 1 < 2y$. La tattica `cases` funziona su qualsiasi tipo induttivo, e anche sulle ipotesi: `cases h` su `h : p ∨ q` dà i due casi `inl` e `inr`.

## Le tattiche e i loro termini

La tabella elenca le tattiche di questa sezione con la parte di termine che ciascuna scrive. Un buco `?m` è un nuovo obiettivo.

| tattica | obiettivo prima | parte di termine |
| --- | --- | --- |
| `intro h` | `A → B` | `fun h => ?m` |
| `exact t` | `A` | `t` |
| `apply f` | `B`, con `f : A → B` | `f ?m` |
| `constructor` | `A ∧ B` | `And.intro ?left ?right` |
| `refine ⟨?_, ?_⟩` | `A ∧ B` | `⟨?m₁, ?m₂⟩` |
| `use w` | `∃ x, P x` | `Exists.intro w ?m` |
| `obtain ⟨x, hx⟩ := h` | qualsiasi | `Exists.casesOn h fun x hx => ?m` |
| `left`, `right` | `A ∨ B` | `Or.inl ?m`, `Or.inr ?m` |
| `exfalso` | qualsiasi | `False.elim ?m` |
| `by_contra h` | `A` | `byContradiction fun h => ?m` |
| `specialize h a` | qualsiasi | `h a` al posto di `h` |
| `induction n` | `P n` | un'applicazione di `Nat.rec` |

Le tattiche `rw` e `calc` sono nella Sezione 3.5, e le tattiche di ricerca, come `simp`, `linarith` e `omega`, sono nel Capitolo 7.

::: check chk:tac-basic
1. Quali obiettivi restano dopo `apply h` quando `h : p → q → r` e la meta è `r`?
2. La meta è `∃ n : ℕ, n + 2 = 5`. Che cosa lascia `use 3`?
3. Scrivi uno schema per `obtain` che scomponga `h : (p ∧ q) ∨ r` in due casi.
:::
