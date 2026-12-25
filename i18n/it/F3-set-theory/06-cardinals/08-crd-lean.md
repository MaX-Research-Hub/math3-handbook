---
title: I cardinali in Lean
source: content/F3-set-theory/06-cardinals/08-crd-lean.md
source_hash: "c20bc722"
translator: agent
reviewed_by: ""
---

Questa sezione mostra come Mathlib enuncia i risultati di questo capitolo. Come al solito, puoi leggerla senza eseguire Lean, e il testo spiega ogni riga. Tutti i listati sono stati verificati con Lean 4 e Mathlib.

Mathlib non costruisce i cardinali come ordinali iniziali. Il suo tipo `Cardinal` è il tipo di tutti i tipi a meno di equinumerosità, e `#α` è la classe del tipo `α`. Mathlib dimostra poi che ogni cardinale è la cardinalità di un ordinale iniziale, con `Cardinal.ord`. Quindi passa dalle classi agli ordinali, il contrario di quello che facciamo noi. Scrive `ℵ_ o` e `ℶ_ o` per $\aleph_o$ e $\beth_o$, `ℵ₀` per $\aleph_0$, `ω_ o` per l'ordinale iniziale $\omega_o$ e `𝔠` per $\mathfrak{c}$. Ogni listato apre lo spazio di nomi `Cardinal`, così i nomi brevi funzionano.

## Cardinalità e confronto

```lean
open Cardinal in
example (α β : Type) (f : α → β) (hf : Function.Injective f) : #α ≤ #β :=
  mk_le_of_injective hf

example (α β : Type) (f : α → β) (g : β → α)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    ∃ h : α → β, Function.Bijective h :=
  Function.Embedding.schroeder_bernstein hf hg

open Cardinal in
example (a : Cardinal) : a < 2 ^ a := cantor a
```

Il primo esempio è una metà del punto 2 della @prop:crd-compare: un'iniezione dà $|A| \le |B|$. Il secondo è il teorema di Schröder-Bernstein, il @thm:schroeder-bernstein, con due iniezioni in direzioni opposte e una biiezione come conclusione. Il terzo è il teorema di Cantor nella forma $\kappa < 2^\kappa$ della @sec:crd-exponentiation. In Lean, l'ordine su `Cardinal` è totale, poiché Mathlib assume l'assioma della scelta ovunque.

## Hartogs e gli aleph

```lean
open Cardinal in
example (α : Type) : ∃ o : Ordinal.{0}, ¬ (o.card ≤ #α) :=
  ⟨(Order.succ #α).ord, by rw [card_ord]; exact not_le.mpr (Order.lt_succ #α)⟩

open Cardinal in
example : ℵ_ 0 = ℵ₀ := aleph_zero

open Cardinal in
example (o₁ o₂ : Ordinal) : ℵ_ o₁ < ℵ_ o₂ ↔ o₁ < o₂ := aleph_lt_aleph

open Cardinal in
example (o : Ordinal) : ℵ_ (o + 1) = Order.succ (ℵ_ o) := (succ_aleph o).symm

open Cardinal Ordinal in
example (o : Ordinal) : (ℵ_ o).ord = ω_ o := ord_aleph o
```

Il primo esempio è un ordinale che non si inietta in `α`, come nel @thm:crd-hartogs. Il termine `Order.succ #α` è il cardinale successore $|A|^+$, e `.ord` è il suo ordinale iniziale. Il lemma `card_ord` trasforma di nuovo la cardinalità di quell'ordinale in $|A|^+$, e `Order.lt_succ` dice che $|A| < |A|^+$. La dimostrazione usa il cardinale successore di Mathlib, che Mathlib costruisce con la scelta. La nostra dimostrazione del @thm:crd-hartogs non usa la scelta. I tre esempi successivi riguardano la @def:crd-aleph e il punto 1 della @prop:crd-alephs, con il caso successore. L'ultimo dice che l'ordinale iniziale di $\aleph_o$ è $\omega_o$, come nella nostra definizione.

## Somme e prodotti

```lean
open Cardinal in
example (α β : Type) : #(α ⊕ β) = #α + #β := by simp

open Cardinal in
example (α β : Type) : #(α × β) = #α * #β := by simp

open Cardinal in
example (c : Cardinal) (h : ℵ₀ ≤ c) : c * c = c := mul_eq_self h

open Cardinal in
example (a b : Cardinal) (ha : ℵ₀ ≤ a) (hb : b ≤ a) : a + b = a := by
  rw [add_eq_max ha, max_eq_left hb]

open Cardinal in
example (a b : Cardinal) (ha : ℵ₀ ≤ a) (hb : ℵ₀ ≤ b) : a * b = max a b := mul_eq_max ha hb
```

Il tipo `α ⊕ β` contiene una copia di `α` e una copia di `β`, quindi il primo esempio è la @def:crd-sum. Il secondo è la @def:crd-product. La tattica `simp` trova i lemmi di Mathlib `mk_sum` e `mk_prod`. Il terzo esempio, `mul_eq_self`, è il @thm:crd-hessenberg. Gli ultimi due riguardano la @prop:crd-max. Il lemma `add_eq_max` dà $a + b = \max(a, b)$, e `max_eq_left` trasforma $\max(a, b)$ in $a$ quando $b \le a$.

## Potenze e continuo

```lean
open Cardinal in
example (α β : Type) : #α ^ #β = #(β → α) := power_def α β

open Cardinal in
example (α : Type) : #(Set α) = 2 ^ #α := mk_set

open Cardinal in
example (a b c : Cardinal) : a ^ (b + c) = a ^ b * a ^ c := power_add a b c

open Cardinal in
example (a b c : Cardinal) : a ^ (b * c) = (a ^ b) ^ c := power_mul

open Cardinal in
example : #ℝ = 𝔠 := mk_real

open Cardinal in
example : ℵ₀ ^ ℵ₀ = 𝔠 := by
  rw [power_self_eq le_rfl]; rfl
```

Il primo esempio è la @def:crd-power, con le funzioni da `β` ad `α`. Il secondo è $|\mathcal{P}(A)| = 2^{|A|}$, poiché `Set α` è il tipo dei sottoinsiemi di `α`. I due successivi sono i punti 1 e 2 della @prop:crd-power-laws. Gli ultimi due riguardano la @prop:crd-continuum. Il lemma `power_self_eq` dice che $\kappa^\kappa = 2^\kappa$ per $\kappa$ infinito. L'obiettivo diventa $2^{\aleph_0} = \mathfrak{c}$, che vale per definizione di `𝔠`, quindi `rfl` lo chiude.

## Unioni e numeri beth

```lean
open Cardinal in
example {α ι : Type} (f : ι → Set α) : #(⋃ i, f i) ≤ #ι * ⨆ i, #(f i) := mk_iUnion_le f

open Cardinal in
example : ℶ_ 0 = ℵ₀ := beth_zero

open Cardinal in
example (o : Ordinal) : ℶ_ (o + 1) = 2 ^ ℶ_ o := beth_add_one o

open Cardinal in
example : ℶ_ 1 = 𝔠 := by
  rw [← zero_add (1 : Ordinal), beth_add_one, beth_zero, two_power_aleph0]
```

Il primo esempio è il @thm:crd-union-bound, con `⨆ i, #(f i)` come estremo superiore delle cardinalità. I due successivi sono i casi 1 e 2 della @def:crd-beth. Nell'ultimo, `rw` scrive $1$ come $0 + 1$, applica i due casi e conclude con `two_power_aleph0`, che dice che $2^{\aleph_0} = \mathfrak{c}$. Mathlib non ha un lemma per $|C(\mathbb{R})| = \mathfrak{c}$, la @prop:crd-continuous-functions, e non diamo alcun listato per esso.
