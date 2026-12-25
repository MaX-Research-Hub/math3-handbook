---
title: Soluzioni
source: content/F4-formal-mathematics/08-sets-functions-quotients/solutions.md
source_hash: "b2c92f49"
translator: agent
reviewed_by: ""
---

## Risposte alle verifiche

::: answer chk:sfq-sets
1. Il suo tipo è `Set ℕ`. Per definizione, `3 ∈ {x : ℕ | x < 5}` è l'enunciato `3 < 5`.
2. Ogni insieme vive in un tipo, e tutti i suoi elementi sono termini di quel tipo. I termini `1 : ℕ` e `{1} : Set ℕ` hanno tipi diversi, quindi nessun tipo li contiene entrambi.
3. L'obiettivo `x ∈ s ↔ x ∈ t` per una nuova variabile `x : α`.
:::

::: answer chk:sfq-images
1. Introduce `y` e una dimostrazione di `y ∈ f '' s`, scompone quella dimostrazione in `x` e `hx : x ∈ s`, e sostituisce `y` con `f x`. L'obiettivo diventa `f x ∈ t`.
2. Entrambi i membri si sviluppano nel predicato `fun x => f x ∈ t₁ ∧ f x ∈ t₂`, quindi sono lo stesso termine dopo il calcolo. I due membri della legge sull'immagine hanno le forme `∃ a, (a ∈ s₁ ∨ a ∈ s₂) ∧ f a = y` e `(∃ a ∈ s₁, f a = y) ∨ (∃ a ∈ s₂, f a = y)`. Sono equivalenti, ma termini diversi, e l'equivalenza richiede una dimostrazione.
3. L'applicazione costante `fun _ : ℕ => 0` con `{0}` e `{1}`, come nella Sezione 8.2. Un altro esempio è l'elevamento al quadrato su `ℝ` con `{-1}` e `{1}`, come nell'@ex:fun-image-intersection.
:::

::: answer chk:sfq-functions
1. `2 = 5`. Poiché questo è falso in `ℕ`, una funzione con `f 2 = f 5` non è iniettiva.
2. `F4.ofBij` prende l'inversa da `Classical.choose`, che non ha codice da eseguire. `F4.shift` dà l'inversa come formula `x - 1`.
3. È iniettiva, poiché $2a = 2b$ dà $a = b$. Non è suriettiva: il valore $1$ non è immagine di nulla, poiché $2n$ è pari.
:::

::: answer chk:sfq-finite
1. Stampa `2`. Il finset `{3, 1, 3}` è `{1, 3}`, poiché un secondo inserimento di `3` non cambia nulla.
2. La somma è un accumulo (*fold*) di `+` su una lista degli elementi. Ogni ordine della lista dà lo stesso risultato, poiché `+` è associativa e commutativa, quindi la somma non dipende dalla lista. La Sezione 8.6 mostra questo come sollevamento dalle liste ai multinsiemi.
3. `Finset ℕ` è un tipo di dati. `Fintype ℕ` è una classe, anch'essa un tipo di dati, e non ha termini, poiché `ℕ` è infinito. `Set.Finite s` è una proposizione.
:::

::: answer chk:sfq-subtypes
1. `x.val : ℝ` è il numero, e `x.2 : x.val ∈ s` è la dimostrazione che esso appartiene a `s`.
2. Un valore di `F4.sq` è un termine del sottotipo, quindi è una coppia di un numero e una dimostrazione che il numero è non negativo. La funzione su `ℝ` restituisce un numero reale senza una dimostrazione.
3. Il secondo. Il primo è falso, poiché $(-1)^2 = 1^2$.
:::

::: answer chk:sfq-quotients
1. `Quotient.sound` dà `⟦a⟧ = ⟦b⟧` da `a ≈ b`. `Quotient.exact` va nella direzione opposta e dà `a ≈ b` da `⟦a⟧ = ⟦b⟧`.
2. Il sollevamento richiede una dimostrazione di `a % 5 = b % 5 → a = b`, e questa è falsa per $a = 0$ e $b = 5$. L'applicazione `fun a => a % 5` si solleva, e `a % 5` è nella classe di `a`, poiché `(a % 5) % 5 = a % 5`.
3. No. Le coppie `⟨1, 2, _⟩` e `⟨2, 4, _⟩` sono correlate, e i loro denominatori sono diversi.
:::

::: answer chk:sfq-extensionality
1. L'addizione ricorre sul secondo argomento. Quindi `x + 0` si calcola in `x`, e i due termini diventano uguali. In `0 + x` il secondo argomento è la variabile `x`, e la calcolo si ferma.
2. `Quot.sound`, poiché `funext` è dimostrata da essa.
3. Due insiemi con gli stessi elementi hanno predicati che coincidono in ogni `x` a meno di `↔`. `propext` trasforma ogni `↔` in `=`, e poi `funext` dà l'uguaglianza dei predicati.
:::

## Soluzioni

::: solution exr:sfq-membership
Il primo enunciato è `6 % 3 = 0`, che vale per `rfl`. Il secondo è la negazione di `7 % 2 = 0`. Per il terzo, l'ipotesi `x < 3` dà `x < 5`.

```lean
example : (6 : ℕ) ∈ {x : ℕ | x % 3 = 0} := rfl
example : (6 : ℕ) ∈ {x : ℕ | x % 3 = 0} := by decide
example : (7 : ℕ) ∉ {x : ℕ | x % 2 = 0} := fun h => absurd h (by decide)
example : (7 : ℕ) ∉ {x : ℕ | x % 2 = 0} := by decide
example : {x : ℕ | x < 3} ⊆ {x : ℕ | x < 5} := by
  intro x hx
  have hx' : x < 3 := hx
  show x < 5
  omega
example : {x : ℕ | x < 3} ⊆ {x : ℕ | x < 5} := by
  intro x hx
  simp only [Set.mem_ofPred_eq] at hx ⊢
  omega
```

`decide` non funziona sul terzo enunciato, poiché quantifica su tutto `ℕ`.
:::

::: solution exr:sfq-set-identities
```lean
example (α : Type) (s t : Set α) : s ∩ (s ∪ t) = s := by
  ext x
  constructor
  · rintro ⟨hs, _⟩
    exact hs
  · intro hs
    exact ⟨hs, Or.inl hs⟩

example (α : Type) (s t : Set α) : (s ∩ t)ᶜ = sᶜ ∪ tᶜ := by
  ext x
  simp only [Set.mem_compl_iff, Set.mem_inter_iff, Set.mem_union]
  tauto

example (α : Type) (s t : Set α) : s \ t = s ∩ tᶜ := rfl
```

L'ultima identità vale per definizione: entrambi i membri sono `{x | x ∈ s ∧ x ∉ t}`. La seconda identità richiede il terzo escluso, e `tauto` lo usa.
:::

::: solution exr:sfq-finset-eval
```lean
#eval ({5, 1, 5, 2} : Finset ℕ)
#eval ({5, 1, 5, 2} : Finset ℕ).card
#eval (Finset.range 6).filter (fun n => n % 2 = 1)
#eval ∑ i ∈ Finset.range 4, i ^ 2
#eval (Finset.univ : Finset (Fin 3))
```

```text
{1, 5, 2}
3
{1, 3, 5}
14
{0, 1, 2}
```

L'ordine in cui un finset viene stampato è l'ordine di una lista interna, e non ha un significato. La somma è $0 + 1 + 4 + 9 = 14$.
:::

::: solution exr:sfq-image-laws
```lean
example (α β : Type) (f : α → β) (s₁ s₂ : Set α) :
    f '' (s₁ ∩ s₂) ⊆ f '' s₁ ∩ f '' s₂ := by
  rintro y ⟨x, ⟨h1, h2⟩, rfl⟩
  exact ⟨⟨x, h1, rfl⟩, ⟨x, h2, rfl⟩⟩

example (α β : Type) (f : α → β) (s : Set α) (t : Set β) :
    f '' s ⊆ t ↔ s ⊆ f ⁻¹' t := by
  constructor
  · intro h x hx
    exact h ⟨x, hx, rfl⟩
  · rintro h y ⟨x, hx, rfl⟩
    exact h hx

example (α β : Type) (f : α → β) (s : Set α) (t : Set β) :
    f '' s ⊆ t ↔ s ⊆ f ⁻¹' t := Set.image_subset_iff
```

Il nome `Set.image_subset_iff` si legge dal membro sinistro: l'immagine di un insieme è un sottoinsieme.
:::

::: solution exr:sfq-interval-images
```lean
example : (fun x : ℝ => x + 1) '' Set.Icc 0 1 = Set.Icc 1 2 := by
  ext y
  simp only [Set.mem_image, Set.mem_Icc]
  constructor
  · rintro ⟨x, ⟨h0, h1⟩, rfl⟩
    constructor <;> linarith
  · rintro ⟨h0, h1⟩
    exact ⟨y - 1, ⟨by linarith, by linarith⟩, by ring⟩

example : (fun x : ℝ => x ^ 2) '' Set.Icc (-1) 1 = Set.Icc 0 1 := by
  ext y
  simp only [Set.mem_image, Set.mem_Icc]
  constructor
  · rintro ⟨x, ⟨h0, h1⟩, rfl⟩
    constructor <;> nlinarith
  · rintro ⟨h0, h1⟩
    refine ⟨Real.sqrt y, ⟨?_, ?_⟩, Real.sq_sqrt h0⟩
    · linarith [Real.sqrt_nonneg y]
    · rw [Real.sqrt_le_one]
      exact h1
```

Nella seconda dimostrazione, `nlinarith` dimostra $x^2 \le 1$ da $-1 \le x \le 1$ con il prodotto $(1 - x)(1 + x) \ge 0$.
:::

::: solution exr:sfq-comp-injective
```lean
example (α β γ : Type) (f : β → γ) (g : α → β)
    (hf : Function.Surjective f) (hg : Function.Surjective g) :
    Function.Surjective (f ∘ g) := by
  intro c
  obtain ⟨b, rfl⟩ := hf c
  obtain ⟨a, rfl⟩ := hg b
  exact ⟨a, rfl⟩

example (α β γ : Type) (f : α → β) (g : β → γ)
    (h : Function.Injective (g ∘ f)) : Function.Injective f := by
  intro a₁ a₂ hf
  apply h
  show g (f a₁) = g (f a₂)
  rw [hf]
```

Per l'esempio, sia `f` che manda l'unico elemento di un tipo con un termine in `0 : ℕ`, e sia `g : ℕ → ℕ` costante. Allora `g ∘ f` ha un dominio con un elemento, quindi è iniettiva, mentre `g` non lo è.
:::

::: solution exr:sfq-bool-equiv
```lean
def F4.boolFin : Bool ≃ Fin 2 where
  toFun b := if b then 1 else 0
  invFun k := decide (k = 1)
  left_inv b := by cases b <;> rfl
  right_inv k := by fin_cases k <;> rfl

#eval F4.boolFin true
#eval F4.boolFin.symm 0
```

```text
1
false
```

Ogni caso è un calcolo con termini chiusi, quindi `rfl` lo dimostra.
:::

::: solution exr:sfq-odd-sum
```lean
theorem F4.odd_sum (n : ℕ) : ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2 := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, ih]
    ring
```

Dopo la riscrittura, l'obiettivo è `k ^ 2 + (2 * k + 1) = (k + 1) ^ 2`, un'identità degli anelli commutativi.
:::

::: solution exr:sfq-finite-set
```lean
example : {n : ℕ | n ^ 2 < 50}.Finite := by
  apply (Set.finite_lt_nat 8).subset
  intro n hn
  have hn' : n ^ 2 < 50 := hn
  show n < 8
  by_contra h
  have h8 : 8 ≤ n := not_lt.mp h
  nlinarith
```

Se $n \ge 8$, allora $n^2 \ge 64$, e `nlinarith` trova questo prodotto di `h8` con sé stesso.
:::

::: solution exr:sfq-subtype-injon
```lean
example : Set.InjOn (fun x : ℝ => x ^ 2) {x | x ≤ 0} := by
  intro x hx y hy h
  have hx' : x ≤ 0 := hx
  have hy' : y ≤ 0 := hy
  simp only at h
  nlinarith [sq_nonneg (x - y), sq_nonneg (x + y)]

example : Set.MapsTo (fun x : ℝ => x ^ 2) {x | x ≤ 0} {x | 0 ≤ x} := by
  intro x _
  show (0 : ℝ) ≤ x ^ 2
  positivity
```

L'esempio della Sezione 8.5 riguarda l'insieme `{x | 0 ≤ x}`, e `Set.InjOn` su un insieme non dice nulla su un altro insieme. Entrambe le dimostrazioni usano la stessa idea: $x^2 = y^2$ dà $(x - y)(x + y) = 0$, e $x + y$ è zero solo quando $x = y = 0$.
:::

::: solution exr:sfq-propext
```lean
theorem F4.or_false' (p : Prop) : (p ∨ False) = p :=
  propext ⟨fun h => h.elim id False.elim, fun h => Or.inl h⟩

theorem F4.or_false'' (p : Prop) : (p ∨ False) = p := by simp

#print axioms F4.or_false'
#print axioms F4.or_false''
```

```text
'F4.or_false'' depends on axioms: [propext]
'F4.or_false''' depends on axioms: [propext]
```

Entrambe le dimostrazioni usano `propext`: la prima per nome, la seconda dentro il lemma `or_false` del insieme di simp, che è un'uguaglianza di proposizioni.
:::

::: solution exr:sfq-mod-add
Le definizioni della Sezione 8.6 vengono prima.

```lean
def F4.modRel (n : ℤ) : Setoid ℤ where
  r a b := a % n = b % n
  iseqv := ⟨fun _ => rfl, fun h => h.symm, fun h1 h2 => h1.trans h2⟩

def F4.Mod (n : ℤ) : Type := Quotient (F4.modRel n)

def F4.Mod.mk (n : ℤ) (a : ℤ) : F4.Mod n := Quotient.mk (F4.modRel n) a

def F4.Mod.add {n : ℤ} : F4.Mod n → F4.Mod n → F4.Mod n :=
  Quotient.lift₂ (fun a b => F4.Mod.mk n (a + b)) (by
    intro a₁ b₁ a₂ b₂ ha hb
    apply Quotient.sound
    exact Int.ModEq.add ha hb)

def F4.Mod.mul {n : ℤ} : F4.Mod n → F4.Mod n → F4.Mod n :=
  Quotient.lift₂ (fun a b => F4.Mod.mk n (a * b)) (by
    intro a₁ b₁ a₂ b₂ ha hb
    apply Quotient.sound
    exact Int.ModEq.mul ha hb)

example : F4.Mod.add (F4.Mod.mk 5 3) (F4.Mod.mk 5 4) = F4.Mod.mk 5 2 :=
  Quotient.sound rfl
example : F4.Mod.mul (F4.Mod.mk 5 3) (F4.Mod.mk 5 4) = F4.Mod.mk 5 2 :=
  Quotient.sound rfl
```

L'ipotesi di `Quotient.lift₂` prende due coppie di elementi correlati, `a₁ ≈ a₂` e `b₁ ≈ b₂`. Negli esempi, `Quotient.sound` richiede `7 % 5 = 2 % 5` e `12 % 5 = 2 % 5`, e `rfl` calcola entrambi.
:::

::: solution exr:sfq-frac-add
```lean
structure F4.Frac where
  num : ℤ
  den : ℤ
  den_ne : den ≠ 0

def F4.fracRel : Setoid F4.Frac where
  r p q := p.num * q.den = q.num * p.den
  iseqv := by
    refine ⟨fun p => rfl, fun h => h.symm, ?_⟩
    intro p q r h1 h2
    have hq := q.den_ne
    have : (p.num * r.den) * q.den = (r.num * p.den) * q.den := by
      linear_combination r.den * h1 + p.den * h2
    exact mul_right_cancel₀ hq this

def F4.Q : Type := Quotient F4.fracRel

def F4.Q.add : F4.Q → F4.Q → F4.Q :=
  Quotient.lift₂
    (fun p q => Quotient.mk F4.fracRel
      ⟨p.num * q.den + q.num * p.den, p.den * q.den, mul_ne_zero p.den_ne q.den_ne⟩)
    (by
      intro p₁ q₁ p₂ q₂ hp hq
      apply Quotient.sound
      change (p₁.num * q₁.den + q₁.num * p₁.den) * (p₂.den * q₂.den)
        = (p₂.num * q₂.den + q₂.num * p₂.den) * (p₁.den * q₁.den)
      have hp' : p₁.num * p₂.den = p₂.num * p₁.den := hp
      have hq' : q₁.num * q₂.den = q₂.num * q₁.den := hq
      linear_combination (q₁.den * q₂.den) * hp' + (p₁.den * p₂.den) * hq')
```

F1 cambia una coppia alla volta, mentre `Quotient.lift₂` richiede entrambe le modifiche insieme. La riga `change` enuncia l'obiettivo come un'uguaglianza di interi. Le due ipotesi, moltiplicate per i prodotti giusti dei denominatori, si sommano a quell'uguaglianza, e `linear_combination` lo verifica con `ring`.
:::

::: solution exr:sfq-pigeonhole
```lean
open Finset in
example (s : Finset ℕ) (hs : s.card = 6) :
    ∃ x ∈ s, ∃ y ∈ s, x ≠ y ∧ (5 : ℤ) ∣ (x : ℤ) - y := by
  have hc : (range 5).card < s.card := by simp [hs]
  have hmap : ∀ a ∈ s, a % 5 ∈ range 5 := by
    intro a _
    exact mem_range.2 (Nat.mod_lt a (by norm_num))
  obtain ⟨x, hx, y, hy, hne, hxy⟩ := exists_ne_map_eq_of_card_lt_of_maps_to hc hmap
  have h' : x % 5 = y % 5 := hxy
  exact ⟨x, hx, y, hy, hne, by omega⟩

example : ¬ ∃ x ∈ Finset.range 5, ∃ y ∈ Finset.range 5, x ≠ y ∧ x % 5 = y % 5 := by
  decide
```

I cassetti sono i cinque resti. `omega` trasforma l'equazione dei resti nella divisibilità, poiché conosce `%` e `∣` per un numerale. In (b), ogni numero minore di 5 è il proprio resto, e `decide` controlla le 25 coppie.
:::

::: solution exr:sfq-parity-equiv
Questa usa le definizioni dalla soluzione dell'@exr:sfq-mod-add.

```lean
def F4.parity : F4.Mod 2 ≃ Bool where
  toFun := Quotient.lift (fun a => decide (a % 2 = 1)) (by
    intro a b h
    have h' : a % 2 = b % 2 := h
    simp only [h'])
  invFun b := F4.Mod.mk 2 (if b then 1 else 0)
  left_inv q := by
    induction q using Quotient.ind with
    | _ a =>
      apply Quotient.sound
      show (if decide (a % 2 = 1) then (1 : ℤ) else 0) % 2 = a % 2
      rcases Int.emod_two_eq_zero_or_one a with h | h <;> simp [h]
  right_inv b := by
    cases b <;> rfl
```

Per `left_inv`, la classe di `a` deve tornare indietro. `Quotient.sound` riduce questo a un'equazione di resti, e i due casi di `a % 2` la dimostrano. Per `right_inv`, il sollevamento calcola sulle classi di `0` e `1`.
:::

::: solution exr:sfq-multiset-sum
```lean
def F4.mlen : Multiset ℕ → ℕ :=
  Quotient.lift (fun l : List ℕ => l.length) (by
    intro l₁ l₂ h
    exact List.Perm.length_eq h)

example : F4.mlen ([3, 1, 4] : Multiset ℕ) = 3 := rfl

example : ¬ ∀ l₁ l₂ : List ℕ, l₁.Perm l₂ → l₁.head? = l₂.head? := by
  intro h
  have := h [1, 2] [2, 1] (List.Perm.swap 2 1 [])
  simp at this
```

Le liste `[1, 2]` e `[2, 1]` danno lo stesso multinsieme, e i loro primi elementi sono `1` e `2`. Quindi non esiste una dimostrazione per `Quotient.lift`, e Mathlib non ha una funzione «primo elemento» sui multinsiemi.
:::

::: solution exr:sfq-funext
```lean
theorem F4.funext' {α : Type} {β : α → Type} {f g : (x : α) → β x}
    (h : ∀ x, f x = g x) : f = g := by
  let r : ((x : α) → β x) → ((x : α) → β x) → Prop := fun f g => ∀ x, f x = g x
  let app (q : Quot r) (x : α) : β x := Quot.lift (fun f => f x) (fun _ _ h => h x) q
  show app (Quot.mk r f) = app (Quot.mk r g)
  exact congrArg app (Quot.sound h)

#print axioms F4.funext'
```

```text
'F4.funext'' depends on axioms: [Quot.sound]
```

La riga `show` viene accettata poiché `app (Quot.mk r f)` si calcola in `fun x => f x`, che è `f`. La dimostrazione è quella di `funext` nel kernel di Lean, riportata nella Sezione 8.7, e il capitolo sui quozienti di *Theorem Proving in Lean 4* la spiega.
:::

::: solution exr:sfq-cantor
```lean
theorem F4.cantor {α : Type} (f : α → Set α) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨a, ha⟩ := hf {x | x ∉ f x}
  have h1 : a ∈ f a ↔ a ∉ f a := by
    constructor
    · intro h
      rw [ha] at h
      exact h
    · intro h
      rw [ha]
      exact h
  by_cases h : a ∈ f a
  · exact (h1.1 h) h
  · exact h (h1.2 h)

#check @Function.cantor_surjective
```

```text
@Function.cantor_surjective : ∀ {α : Type u_1} (f : α → Set α), ¬Function.Surjective f
```

L'insieme `{x | x ∉ f x}` è l'insieme $D$ di F1. Se `f a` è quell'insieme, allora `a ∈ f a` è equivalente alla sua negazione, ed entrambi i casi portano a una contraddizione. L'enunciato in Mathlib è lo stesso, per un tipo in qualsiasi universo.
:::
