---
title: Soluzioni
source: content/F3-set-theory/11-sets-in-lean/solutions.md
source_hash: "77879aa0"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:stl-types-sets
1. Il suo tipo è `Set ℕ`, e `6 ∈ {n | n % 3 = 0}` è, per definizione, l'enunciato `6 % 3 = 0`.
2. Un insieme `A : Set α` vive dentro il tipo `α`, quindi il suo complementare è l'insieme dei termini di `α` che non sono in `A`. In ZFC non c'è un tipo fisso attorno a un insieme, e il complementare di un insieme sarebbe una classe propria.
3. No. Gli elementi di `evens : Set ℕ` sono numeri naturali, e `evens` non è un numero naturale, quindi `evens ∈ evens` non è ben tipizzato.
:::

::: answer chk:stl-cardinal
1. In `Type 3`, per la @prop:stl-cardinal-quotient.
2. `#ℕ` sta in `Cardinal.{0}` e `#(ULift.{1} ℕ)` sta in `Cardinal.{1}`, e Lean confronta solo termini di uno stesso tipo. Devi sollevare prima il membro di sinistra: `Cardinal.lift.{1} #ℕ = #(ULift.{1} ℕ)`.
3. La confrontabilità dei tipi, `Function.Embedding.total`, e quindi la totalità dell'ordine sui cardinali.
:::

::: answer chk:stl-ordinal
1. L'ordinale $5$: l'ordine su `Fin 5` è un ordine lineare finito con cinque elementi.
2. Che `α` sia equivalente a qualche tipo in `Type 0`.
3. `Ordinal.univ.{0, 1}` è un termine di `Ordinal.{1}`, che vive in `Type 2`. `Ordinal.{0}` vive in `Type 1`.
:::

::: answer chk:stl-choice
1. Usa `h.some`, che viene da `Classical.choice`, e Lean non può calcolare un valore da quell'assioma.
2. `propext`, `Classical.choice` e `Quot.sound`.
3. No. `decide` valuta una procedura di decisione, e `#print axioms` non mostra alcun assioma per una dimostrazione di questo tipo.
:::

::: answer chk:stl-zfset
1. Per esempio `PSet.mk Bool A` con `A false = ∅` e `A true = {∅}`, e `PSet.mk (Fin 3) B` con `B 0 = ∅`, `B 1 = {∅}` e `B 2 = ∅`. Il secondo albero ripete il figlio $\emptyset$, ed entrambi danno $\{\emptyset, \{\emptyset\}\}$.
2. Due pre-insiemi con gli stessi elementi possono differire come alberi, per esempio nei loro tipi di indice. ZFC richiede l'estensionalità, quindi `ZFSet` li identifica.
3. Fondazione (@def:zfc-foundation): ogni insieme non vuoto ha un elemento che gli è disgiunto.
:::

::: answer chk:stl-milestone
1. `False`, con l'ipotesi `h : 2 ^ ℵ₀ = ℵ_ ω`.
2. Cambierebbe il lemma `cof_aleph_omega`. La cofinalità di $\aleph_{\omega_1}$ è $\aleph_1$, quindi la dimostrazione otterrebbe $\aleph_0 < \aleph_1$, che non è una contraddizione. Servirebbero altre informazioni, e il @cor:cof-continuum-not-aleph-omega non le dà.
3. Il lemma `cof_omega` dice $\operatorname{cf} \omega_\alpha = \operatorname{cf} \alpha$ solo per un $\alpha$ limite. Per un $\alpha$ successore, $\omega_\alpha$ è regolare.
:::

::: answer chk:stl-comparison
1. Il tipo `Ordinal.{0}`, che vive in `Type 1`.
2. `3 : ℕ` e `π : ℝ` sono termini, non insiemi, e `∈` richiede un insieme a destra i cui elementi abbiano il tipo del membro di sinistra. `ℝ` non ha un'istanza di appartenenza.
3. Il cardinale di `Cardinal.{0}`, come cardinale di `Cardinal.{1}`, è più che numerabile, regolare e limite forte.
:::

## Esercizi

::: solution exr:stl-read
1. Per tutti gli insiemi $A$ e $B$ dello stesso tipo, $A \cap B \subseteq A$. Questo è un fatto di F1, dalla definizione di intersezione.
2. L'insieme delle parti di $\mathbb{N}$ ha cardinale $2^{\aleph_0}$. La dimostrazione riscrive $\#\mathcal{P}(\mathbb{N})$ come $2^{\#\mathbb{N}}$, poi $\#\mathbb{N}$ come $\aleph_0$; questa è in parte la @prop:crd-continuum.
3. Ogni cardinale $c$ è minore di $2^c$: è il teorema di Cantor.
:::

::: solution exr:stl-names
```lean
example (c : Cardinal) : c < 2 ^ c := cantor c
example (α β : Type) (f : α → β) (g : β → α)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    ∃ h : α → β, Function.Bijective h := Function.Embedding.schroeder_bernstein hf hg
example (κ : Cardinal) (h : ℵ₀ ≤ κ) : κ * κ = κ := mul_eq_self h
example : ¬ Small.{0} Ordinal.{0} := not_small_ordinal
```

Questi sono il teorema di Cantor, il teorema di Schröder-Bernstein, il @thm:crd-hessenberg e il paradosso di Burali-Forti nella forma della @prop:stl-not-small.
:::

::: solution exr:stl-set-ops
```lean
def threes : Set ℕ := {n | n % 3 = 0}
def evens' : Set ℕ := {n | n % 2 = 0}
example : 6 ∈ evens' ∩ threes := ⟨rfl, rfl⟩
example : 4 ∉ evens' ∩ threes := fun h => absurd (show 4 % 3 = 0 from h.2) (by decide)
example : 3 ∈ evens' ∪ threes := Or.inr rfl
```

Un elemento di un'intersezione è una coppia di dimostrazioni, quindi `⟨rfl, rfl⟩` dimostra `6 % 2 = 0` e `6 % 3 = 0`. Per il secondo, `h.2` dimostrerebbe `4 % 3 = 0`, che `decide` smentisce. Un elemento di un'unione è una dimostrazione di uno dei due casi; `Or.inr` prende quello di destra.
:::

::: solution exr:stl-card-bool
```lean
example : #Bool = 2 := by simp
example : #(Fin 2) = #Bool := mk_congr finTwoEquiv
```

`simp` conosce il cardinale di un tipo finito. `finTwoEquiv` è l'equivalenza tra `Fin 2` e `Bool`, e `mk_congr` la trasforma in un'uguaglianza tra cardinali, per la @prop:stl-cardinal-quotient.
:::

::: solution exr:stl-set-ext
```lean
example {α : Type} (A B C : Set α) : A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C) := by
  ext x
  simp only [Set.mem_inter_iff, Set.mem_union]
  tauto
example {α : Type} (A B : Set α) : (A ∪ B)ᶜ = Aᶜ ∩ Bᶜ := by
  ext x
  simp
```

Dopo `ext x`, l'obiettivo è `x ∈ A ∩ (B ∪ C) ↔ x ∈ A ∩ B ∨ x ∈ A ∩ C`. Il passo `simp only` trasforma le appartenenze in «e» e «o», e `tauto` dimostra la legge logica che resta. Nel secondo caso, `simp` esegue entrambi i passi.
:::

::: solution exr:stl-set-diff
```lean
example {α : Type} (A B : Set α) : A \ B ⊆ A := fun _ hx => hx.1
example {α : Type} (A B : Set α) : (A \ B) ∩ B = ∅ := by
  ext x
  simp only [Set.mem_inter_iff, Set.mem_sdiff, Set.mem_empty_iff_false, iff_false]
  tauto
```

Una dimostrazione di `x ∈ A \ B` è una coppia di una dimostrazione di `x ∈ A` e una dimostrazione di `x ∉ B`, quindi `hx.1` è la prima. Nel secondo caso, l'obiettivo dopo `simp only` è `¬ ((x ∈ A ∧ x ∉ B) ∧ x ∈ B)`.
:::

::: solution exr:stl-card-fin
```lean
example (n : ℕ) : #(Fin n) = n := by simp
example : #(Fin 3 × Fin 4) = 12 := by simp
```

`simp` usa `mk_fin` e la regola $\#(\alpha \times \beta) = \#\alpha \cdot \#\beta$, e calcola $3 \cdot 4 = 12$ tra i cardinali.
:::

::: solution exr:stl-aleph0
```lean
example : ℵ₀ + ℵ₀ = ℵ₀ := aleph0_add_aleph0
example : ℵ₀ * ℵ₀ = ℵ₀ := aleph0_mul_aleph0
example : ℵ₀ * ℵ₀ = ℵ₀ := mul_eq_self le_rfl
```

Nella terza dimostrazione, `mul_eq_self` richiede $\aleph_0 \le \aleph_0$, e `le_rfl` la dà.
:::

::: solution exr:stl-card-set-nat
```lean
example : #(Set ℕ) = 2 ^ ℵ₀ := by rw [mk_set, mk_nat]
example : #ℕ < #(Set ℕ) := by rw [mk_set]; exact cantor _
```

Dopo `rw [mk_set]`, l'obiettivo è $\#\mathbb{N} < 2^{\#\mathbb{N}}$, che è il è il teorema di Cantor.
:::

::: solution exr:stl-continuum-omega-omega
```lean
theorem cof_aleph_omega_add : (ℵ_ (ω + ω)).ord.cof = ℵ₀ := by
  rw [ord_aleph, cof_omega (isSuccLimit_add ω isSuccLimit_omega0),
    cof_add _ omega0_ne_zero, cof_omega0]
example : (2 : Cardinal) ^ ℵ₀ ≠ ℵ_ (ω + ω) := by
  intro h
  have key := lt_cof_ord_power (a := ℵ₀) (b := 2) le_rfl one_lt_two
  rw [h, cof_aleph_omega_add] at key
  exact lt_irrefl _ key
```

L'ordinale $\omega + \omega$ è un limite, per `isSuccLimit_add`, quindi $\operatorname{cf} \omega_{\omega + \omega} = \operatorname{cf}(\omega + \omega)$. Per `cof_add`, $\operatorname{cf}(\omega + \omega) = \operatorname{cf} \omega = \aleph_0$. Il resto è la dimostrazione della Sezione 11.6 con $\omega + \omega$ al posto di $\omega$.
:::

::: solution exr:stl-omega-transitive
```lean
theorem mem_ofNat_mem_omega (n : ℕ) (z : ZFSet) (hz : z ∈ ZFSet.mk (PSet.ofNat n)) :
    z ∈ ZFSet.omega := by
  induction n generalizing z with
  | zero => exact absurd hz (ZFSet.notMem_empty z)
  | succ n ih =>
    have e : ZFSet.mk (PSet.ofNat (n + 1)) =
        insert (ZFSet.mk (PSet.ofNat n)) (ZFSet.mk (PSet.ofNat n)) := rfl
    rw [e, ZFSet.mem_insert_iff] at hz
    rcases hz with rfl | hz
    · exact ⟨⟨n⟩, PSet.Equiv.rfl⟩
    · exact ih z hz

example : ZFSet.omega.IsTransitive := by
  intro y hy z hz
  induction y using Quotient.inductionOn with
  | h x =>
    obtain ⟨⟨n⟩, h⟩ := hy
    rw [ZFSet.mk_eq, ZFSet.sound h] at hz
    exact mem_ofNat_mem_omega n z hz
```

Su carta: gli elementi di $\omega$ sono gli insiemi $n$, e gli elementi di $n + 1 = n \cup \{n\}$ sono $n$ e gli elementi di $n$. Per induzione su $n$, ogni elemento di $n$ è un elemento di $\omega$. In Lean, l'insieme di `PSet.ofNat 0` è l'insieme vuoto, che non ha elementi. Nel passo induttivo, l'elemento è l'insieme di `PSet.ofNat n`, che sta in `ZFSet.omega` all'indice `n`, oppure è un suo elemento per l'ipotesi induttiva. Per il teorema, un elemento `y` di `ZFSet.omega` è uguale per estensione a qualche `PSet.ofNat n`, quindi un elemento `z` di `y` è un elemento di quell'insieme.
:::

::: solution exr:stl-not-small
```lean
example : ¬ Small.{0} Ordinal.{0} := not_small_ordinal
example : ¬ ∃ α : Type, Nonempty (Ordinal.{0} ≃ α) := by
  rintro ⟨α, ⟨e⟩⟩
  exact not_small_ordinal (Small.mk' e)
```

Un'equivalenza con un tipo di `Type 0` rende `Ordinal.{0}` piccolo, per `Small.mk'`, il che contraddice `not_small_ordinal`. Nel Capitolo 3 la contraddizione era che gli ordinali formerebbero un insieme. Qui il tipo di tutti gli ordinali di `Type 0` esiste, ma non può essere un tipo di `Type 0`, il che è lo stesso ragionamento un livello più in alto (@prop:stl-not-small).
:::

::: solution exr:stl-pset-equal
```lean
example : ZFSet.mk (PSet.mk Bool (fun _ => ∅)) = {∅} := by
  apply ZFSet.ext
  intro z
  rw [ZFSet.mem_singleton]
  induction z using Quotient.inductionOn with
  | h x =>
    rw [ZFSet.mk_eq, ZFSet.mk_mem_iff]
    constructor
    · rintro ⟨b, h⟩
      exact ZFSet.sound h
    · intro h
      exact ⟨true, ZFSet.exact h⟩
```

Per estensionalità, basta mostrare che un insieme `z` è un elemento del membro di sinistra esattamente quando `z = ∅`. Scrivi `z` come l'insieme di un pre-insieme `x`. Allora `x` è un elemento del pre-insieme quando `x` è uguale per estensione a uno dei suoi due figli, ed entrambi i figli sono `∅`. Quindi l'appartenenza dice che `x` è uguale per estensione a `∅`, che è l'enunciato `ZFSet.mk x = ∅`. `ZFSet.sound` e `ZFSet.exact` passano tra le due forme.
:::

::: solution exr:stl-axioms
```lean
theorem pow_example : (2 : Cardinal) ^ ℵ₀ ≠ ℵ₀ := (cantor ℵ₀).ne'
#print axioms pow_example
```

L'articolo su Mathlib dice che la libreria si fonda sui tipi dipendenti e si concentra sulla matematica classica. La logica di Lean è una teoria dei tipi, e la libreria usa tre assiomi sopra di essa. Per `pow_example`, Lean elenca `propext`, `Classical.choice` e `Quot.sound`. La maggior parte dei teoremi sui cardinali mostra tutti e tre, poiché l'ordine sui cardinali usa la scelta: la sua totalità deriva da `Function.Embedding.total` (Sezione 11.2). Un teorema dimostrato con `decide` su numeri naturali, come `two_ne_three` della Sezione 11.4, non usa alcun assioma.
:::

::: solution exr:stl-ch-formal
```lean
def CH : Prop := (2 : Cardinal.{0}) ^ ℵ₀ = ℵ_ 1
example : CH ↔ (2 : Cardinal.{0}) ^ ℵ₀ = ℵ_ 1 := Iff.rfl
```

Han e van Doorn definiscono, dentro Lean, le formule della logica del primo ordine e la teoria ZFC come un insieme di queste formule. L'ipotesi del continuo è una formula di quel linguaggio. Il loro teorema dice che né lei né la sua negazione hanno una dimostrazione formale da ZFC, e lo dimostrano con modelli a valori booleani, costruiti in Lean tramite forcing. L'enunciato `CH` qui non è una formula di quel linguaggio: è un enunciato di Lean sul tipo `Cardinal.{0}`. Quindi il loro teorema riguarda la dimostrabilità nella teoria formale ZFC, e non risolve di per sé `CH` in Lean.
:::
