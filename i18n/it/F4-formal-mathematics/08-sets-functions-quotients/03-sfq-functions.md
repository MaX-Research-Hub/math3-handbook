---
title: Iniezioni, suriezioni ed equivalenze
source: content/F4-formal-mathematics/08-sets-functions-quotients/03-sfq-functions.md
source_hash: "03177d63"
translator: agent
reviewed_by: ""
---

Una funzione in Lean è un termine di un tipo `α → β`, come nel Capitolo 1. Questa sezione scrive le proprietà della Sezione 5.4 di F1 in Lean, e poi incontra la struttura `Equiv`, che la Sezione 10.9 di F1 usava per dare le biiezioni come dati. Il punto nuovo è il passo da una funzione biiettiva a un'`Equiv`: richiede l'assioma della scelta.

## Tre proprietà

Mathlib definisce le tre proprietà nel namespace `Function`:

```lean
#print Function.Injective
#print Function.Surjective
#print Function.Bijective
```

```text
def Function.Injective.{u_1, u_2} : {α : Sort u_1} → {β : Sort u_2} → (α → β) → Prop :=
fun {α} {β} f => ∀ ⦃a₁ a₂ : α⦄, f a₁ = f a₂ → a₁ = a₂
def Function.Surjective.{u_1, u_2} : {α : Sort u_1} → {β : Sort u_2} → (α → β) → Prop :=
fun {α} {β} f => ∀ (b : β), ∃ a, f a = b
def Function.Bijective.{u₁, u₂} : {α : Sort u₁} → {β : Sort u₂} → (α → β) → Prop :=
fun {α} {β} f => Function.Injective f ∧ Function.Surjective f
```

Sono la @def:injective, la @def:surjective e la @def:bijective. Le graffe `⦃a₁ a₂⦄` rendono i due argomenti strettamente impliciti: Lean li ricava solo quando segue la dimostrazione dell'equazione `f a₁ = f a₂`. Così per `hf : Function.Injective f` e `h : f x = f y`, il termine `hf h` dimostra `x = y`.

Ecco la @prop:comp-injective, secondo cui una composizione di iniezioni è iniettiva:

```lean
example (α β γ : Type) (f : β → γ) (g : α → β)
    (hf : Function.Injective f) (hg : Function.Injective g) :
    Function.Injective (f ∘ g) := by
  intro a₁ a₂ h
  exact hg (hf h)
```

L'ipotesi `h : (f ∘ g) a₁ = (f ∘ g) a₂` è `f (g a₁) = f (g a₂)` per definizione. Poi `hf h : g a₁ = g a₂`, e `hg` applicato a questa dà `a₁ = a₂`. Mathlib chiama questo lemma `Function.Injective.comp`.

Per dimostrare l'iniettività di un'applicazione concreta, si suppone l'equazione e la si risolve. Per dimostrare la suriettività, si indica l'elemento di partenza, come fece F1 nell'@ex:fun-surjective-linear:

```lean
example : Function.Injective (fun x : ℤ => x + 1) := by
  intro a b h
  simpa using h

example : Function.Surjective (fun x : ℤ => x + 1) := by
  intro b
  exact ⟨b - 1, by simp⟩

example : ¬ Function.Surjective (fun n : ℕ => n + 1) := by
  intro h
  obtain ⟨n, hn⟩ := h 0
  simp at hn
```

Nell'ultima dimostrazione, `h 0` dà un `n` con `n + 1 = 0`, e `simp` sa che questa equazione è falsa in `ℕ`. La stessa applicazione è suriettiva su `ℤ` e non su `ℕ`: il tipo dell'applicazione fa parte dell'enunciato, come nell'@pit:fun-domain-codomain-matter.

## Equivalenze

Una dimostrazione di `Function.Bijective f` dice che ogni `b` è immagine di qualche elemento, ma non dà questi elementi come funzione. Mathlib conserva una biiezione come struttura che contiene entrambe le direzioni.

::: definition def:sfq-equiv (Biiezione incapsulata) {lean="none: the structure Equiv of Mathlib, printed below"}
Per tipi `α` e `β`, una **biiezione incapsulata** `e : α ≃ β` è un termine della struttura `Equiv α β`. Contiene un'applicazione `e.toFun : α → β`, un'applicazione `e.invFun : β → α`, e le dimostrazioni `left_inv` e `right_inv` che ogni applicazione annulla l'altra.
:::

```lean
#print Equiv
```

```text
structure Equiv.{u_1, u_2} (α : Sort u_1) (β : Sort u_2) : Sort (max (max 1 u_1) u_2)
number of parameters: 2
fields:
  Equiv.toFun : α → β
  Equiv.invFun : β → α
  Equiv.left_inv : Function.LeftInverse self.invFun self.toFun := by
    intro;
      first
      | rfl
      | ext <;> rfl
  Equiv.right_inv : Function.RightInverse self.invFun self.toFun := by
    intro;
      first
      | rfl
      | ext <;> rfl
constructor:
  Equiv.mk.{u_1, u_2} {α : Sort u_1} {β : Sort u_2} (toFun : α → β) (invFun : β → α)
    (left_inv : Function.LeftInverse invFun toFun := by intro;
      first
      | rfl
      | ext <;> rfl)
    (right_inv : Function.RightInverse invFun toFun := by intro;
      first
      | rfl
      | ext <;> rfl) :
    α ≃ β
```

I campi dopo `:=` hanno dimostrazioni predefinite: quando li ometti, Lean prova `rfl`. Ecco lo spostamento degli interi di uno, con la sua inversa:

```lean
def F4.shift : ℤ ≃ ℤ where
  toFun x := x + 1
  invFun x := x - 1
  left_inv x := by simp
  right_inv x := by simp

#eval F4.shift 5
#eval F4.shift.symm 5
#eval (F4.shift.trans F4.shift) 5
```

```text
6
4
7
```

Un'`Equiv` viene convertita in una funzione, quindi `F4.shift 5` applica `toFun`. L'inversa è `F4.shift.symm`, e `F4.shift.trans F4.shift` è la composizione. La @fig:sfq-equiv disegna le due applicazioni e le due dimostrazioni.

::: figure fig:sfq-equiv {fig=f4-sfq-equiv width=1.0}
L'equivalenza `F4.shift : ℤ ≃ ℤ`. Le frecce piene sono `toFun`, che aggiunge 1, e le frecce tratteggiate sono `invFun`, che sottrae 1. Il campo `left_inv` dice che un viaggio a destra e poi indietro riporta al punto di partenza, e `right_inv` dice lo stesso per un viaggio a sinistra e poi a destra.
:::

Un'`Equiv` è un dato e non una proposizione. Due termini di `α ≃ β` possono essere diversi: `ℤ ≃ ℤ` contiene l'identità, lo spostamento e la negazione, e tutti sono equivalenze diverse. Il lemma `Equiv.ext` dice che due equivalenze sono uguali quando le loro applicazioni `toFun` sono uguali in ogni punto.

## Da una biiezione a un'equivalenza

F1 dimostrò il @thm:bijective-iff-inverse: una funzione è biiettiva esattamente quando ha un'inversa. In Lean il verso dall'inversa alla biiezione è una dimostrazione sulle applicazioni date. L'altro verso deve costruire l'applicazione inversa.

::: theorem thm:sfq-bijective-equiv (Una biiezione dà un'equivalenza)
Sia `f : α → β` biiettiva. Esiste un'`e : α ≃ β` con `e a = f a` per ogni `a`.
:::

::: proof
Per ogni `b`, la suriettività dà una dimostrazione di `∃ a, f a = b`. L'assioma della scelta, come `Classical.choose`, prende un tale `a` da questa dimostrazione. Sia `invFun b` quell'elemento. Allora `f (invFun b) = b` per `Classical.choose_spec`, che è `right_inv`. Per `left_inv`, l'elemento `invFun (f a)` ha la stessa immagine di `a`, quindi è `a` per iniettività. ∎
:::

In Lean la dimostrazione è la definizione:

```lean
noncomputable def F4.ofBij {α β : Type} (f : α → β) (hf : Function.Bijective f) :
    α ≃ β where
  toFun := f
  invFun b := Classical.choose (hf.2 b)
  left_inv a := hf.1 (Classical.choose_spec (hf.2 (f a)))
  right_inv b := Classical.choose_spec (hf.2 b)

example {α β : Type} (f : α → β) (hf : Function.Bijective f) (a : α) :
    F4.ofBij f hf a = f a := rfl

#print axioms F4.ofBij
```

```text
'F4.ofBij' depends on axioms: [Classical.choice]
```

La parola `noncomputable` è necessaria. Senza di essa, Lean rifiuta la definizione:

```text
error(lean.dependsOnNoncomputable): failed to compile definition, consider marking it as 'noncomputable' because it depends on 'Classical.choose', which is 'noncomputable'
```

L'enunciato `∃ a, f a = b` è una proposizione, e per irrilevanza delle dimostrazioni (Sezione 3.7) tutte le sue dimostrazioni sono uguali. Quindi nessun programma può estrarre il testimone da essa, e `Classical.choose` non ha codice che `#eval` possa eseguire. Mathlib ha questa costruzione come `Equiv.ofBijective`. Quando puoi scrivere l'inversa come formula, come per `F4.shift`, scrivi l'`Equiv` a mano: allora calcola, e `#eval` funziona.

Mathlib ha anche l'inversa di un'applicazione iniettiva sulla sua immagine, `Function.invFun`, di nuovo per scelta. Per un `α` non vuoto e un'`f` iniettiva, il lemma `Function.leftInverse_invFun` dice `Function.invFun f (f a) = a`.

I tipi `Fin 2 × Fin 3` e `Fin 6` hanno entrambi sei termini. Un'equivalenza esplicita scrive una coppia `(a, b)` come il numero `3a + b`, e un numero `k` come la coppia del suo quoziente e del suo resto per 3:

```lean
def F4.e : Fin 2 × Fin 3 ≃ Fin 6 where
  toFun p := ⟨3 * p.1.val + p.2.val, by omega⟩
  invFun k := (⟨k.val / 3, by omega⟩, ⟨k.val % 3, by omega⟩)
  left_inv p := by
    obtain ⟨⟨a, ha⟩, ⟨b, hb⟩⟩ := p
    ext <;> simp <;> omega
  right_inv k := by
    obtain ⟨k, hk⟩ := k
    ext
    simp
    omega

#eval F4.e (1, 2)
#eval F4.e.symm 4
```

```text
5
(1, 1)
```

Ogni `by omega` dimostra un limite, come `3 * a + b < 6` da `a < 2` e `b < 3`. Mathlib ha la stessa equivalenza per tutte le dimensioni come `finProdFinEquiv`.

::: check chk:sfq-functions
1. Per `hf : Function.Injective f` e `h : f 2 = f 5`, che cosa dimostra `hf h`?
2. Perché `F4.ofBij` deve essere `noncomputable`, mentre `F4.shift` no?
3. L'applicazione `fun n : ℕ => 2 * n` è iniettiva? È suriettiva? Da' l'elemento di partenza che una dimostrazione di suriettività richiederebbe, oppure il valore che non è immagine di nulla.
:::
