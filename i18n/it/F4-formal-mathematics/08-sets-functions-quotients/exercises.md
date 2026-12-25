---
title: Esercizi
source: content/F4-formal-mathematics/08-sets-functions-quotients/exercises.md
source_hash: "217af249"
translator: agent
reviewed_by: ""
---

::: exercise exr:sfq-membership {level=1 lean=true}
Dimostra ciascun enunciato due volte: una volta con un termine o `intro`, e una volta con `decide` o `simp` dove funzionano.

```text
example : (6 : ℕ) ∈ {x : ℕ | x % 3 = 0} := sorry
example : (7 : ℕ) ∉ {x : ℕ | x % 2 = 0} := sorry
example : {x : ℕ | x < 3} ⊆ {x : ℕ | x < 5} := sorry
```
:::

::: exercise exr:sfq-set-identities {level=1 lean=true}
Per insiemi `s t : Set α`, dimostra `s ∩ (s ∪ t) = s` con `ext` e `rintro`, senza `simp`. Poi dimostra `(s ∩ t)ᶜ = sᶜ ∪ tᶜ` e `s \ t = s ∩ tᶜ` come preferisci.
:::

::: exercise exr:sfq-finset-eval {level=1 lean=true}
Indovina che cosa stampa ogni riga. Poi eseguila e confronta.

```text
#eval ({5, 1, 5, 2} : Finset ℕ)
#eval ({5, 1, 5, 2} : Finset ℕ).card
#eval (Finset.range 6).filter (fun n => n % 2 = 1)
#eval ∑ i ∈ Finset.range 4, i ^ 2
#eval (Finset.univ : Finset (Fin 3))
```
:::

::: exercise exr:sfq-image-laws {level=2 lean=true}
Dimostra la parte 5 del @thm:sfq-image-preimage, `f '' (s₁ ∩ s₂) ⊆ f '' s₁ ∩ f '' s₂`. Poi dimostra `f '' s ⊆ t ↔ s ⊆ f ⁻¹' t` e trova il suo nome in Mathlib.
:::

::: exercise exr:sfq-interval-images {level=2 lean=true}
Dimostra `(fun x : ℝ => x + 1) '' Set.Icc 0 1 = Set.Icc 1 2`. Poi dimostra `(fun x : ℝ => x ^ 2) '' Set.Icc (-1) 1 = Set.Icc 0 1`. Per il secondo, l'inverso di `y` è `Real.sqrt y`, e ti servono `Real.sq_sqrt`, `Real.sqrt_nonneg` e `Real.sqrt_le_one`.
:::

::: exercise exr:sfq-comp-injective {level=2 lean=true}
Dimostra in Lean la @prop:comp-surjective: una composizione di suriezioni è suriettiva. Poi dimostra che `f` è iniettiva quando `g ∘ f` è iniettiva, e fa' un esempio a parole in cui `g ∘ f` è iniettiva ma `g` no.
:::

::: exercise exr:sfq-bool-equiv {level=2 lean=true}
Costruisci un'equivalenza `F4.boolFin : Bool ≃ Fin 2` che manda `false` in `0` e `true` in `1`. Dimostra `left_inv` per casi sul booleano e `right_inv` con `fin_cases`. Verifica `F4.boolFin true` e `F4.boolFin.symm 0` con `#eval`.
:::

::: exercise exr:sfq-odd-sum {level=2 lean=true}
Dimostra `∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2` per induzione su `n`.
:::

::: exercise exr:sfq-finite-set {level=2 lean=true}
Dimostra che l'insieme `{n : ℕ | n ^ 2 < 50}` è finito. Mostra prima che è un sottoinsieme di `{n : ℕ | n < 8}`, poi usa `Set.Finite.subset` con `Set.finite_lt_nat`.
:::

::: exercise exr:sfq-subtype-injon {level=2 lean=true}
Dimostra `Set.InjOn (fun x : ℝ => x ^ 2) {x | x ≤ 0}` e `Set.MapsTo (fun x : ℝ => x ^ 2) {x | x ≤ 0} {x | 0 ≤ x}`. Poi spiega perché il primo enunciato non segue dall'esempio della Sezione 8.5 senza una nuova dimostrazione.
:::

::: exercise exr:sfq-propext {level=2 lean=true}
Dimostra `(p ∨ False) = p` per `p : Prop` con `propext`, e ancora una volta con `simp`. Verifica con `#print axioms` quali assiomi usa ciascuna dimostrazione.
:::

::: exercise exr:sfq-mod-add {level=3 lean=true}
Con le definizioni della Sezione 8.6, definisci `F4.Mod.add` e `F4.Mod.mul` con `Quotient.lift₂`. Dimostra che sono ben definite con `Int.ModEq.add` e `Int.ModEq.mul`. Poi dimostra `F4.Mod.add (F4.Mod.mk 5 3) (F4.Mod.mk 5 4) = F4.Mod.mk 5 2` e `F4.Mod.mul (F4.Mod.mk 5 3) (F4.Mod.mk 5 4) = F4.Mod.mk 5 2`.
:::

::: exercise exr:sfq-frac-add {level=3 lean=true}
Con le definizioni della Sezione 8.6, definisci l'addizione `F4.Q.add` su `F4.Q` mediante la regola $\frac{a}{b} + \frac{c}{d} = \frac{ad + cb}{bd}$, e dimostra che è ben definita. Confronta la dimostrazione con la dimostrazione della parte 1 della @prop:rat-pair-field-ops.
:::

::: exercise exr:sfq-pigeonhole {level=3 lean=true}
(a) Sia `s : Finset ℕ` con 6 elementi. Dimostra che esistono `x ≠ y` in `s` tali che `(5 : ℤ) ∣ (x : ℤ) - y`. (b) Mostra che 5 elementi non bastano: dimostra che due elementi distinti di `Finset.range 5` non hanno lo stesso resto modulo 5.
:::

::: exercise exr:sfq-parity-equiv {level=3 lean=true}
Con le definizioni della Sezione 8.6, costruisci un'equivalenza `F4.Mod 2 ≃ Bool`. L'applicazione verso `Bool` è un sollevamento di `fun a => decide (a % 2 = 1)`, e l'inversa manda `false` nella classe di `0` e `true` nella classe di `1`. Usa `Quotient.ind` e `Int.emod_two_eq_zero_or_one` per `left_inv`.
:::

::: exercise exr:sfq-multiset-sum {level=3 lean=true}
(a) Definisci il numero di elementi di un multinsieme, `F4.mlen : Multiset ℕ → ℕ`, come sollevamento di `List.length`, e dimostra `F4.mlen [3, 1, 4] = 3`. (b) Mostra che il primo elemento `List.head?` non è ben definito sui multinsieme: da' due liste che sono permutazioni l'una dell'altra e hanno primo elemento diverso.
:::

::: exercise exr:sfq-funext {level=4 source=avigad2024tpil lean=true}
Dimostra l'estensionalità delle funzioni da `Quot.sound` in Lean, seguendo la dimostrazione della @prop:sfq-funext-from-quot. Enunciala come `F4.funext'` per `f g : (x : α) → β x` con `α : Type` e `β : α → Type`, e non usare `funext` né la tattica `funext`. Verifica con `#print axioms` che la tua dimostrazione usa solo `Quot.sound`.
:::

::: exercise exr:sfq-cantor {level=4 source=mathlib2020 lean=true}
Dimostra il @thm:cantor-power-set per tipi: nessuna funzione `f : α → Set α` è suriettiva. Usa l'insieme `{a | a ∉ f a}`. Poi trova il teorema in Mathlib e confronta il suo enunciato con il tuo.
:::
