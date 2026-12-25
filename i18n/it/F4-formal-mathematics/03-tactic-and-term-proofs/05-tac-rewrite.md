---
title: Uguaglianza e riscrittura
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/05-tac-rewrite.md
source_hash: "8fbfe00b"
translator: agent
reviewed_by: ""
---

La maggior parte dei passi di un calcolo sostituisce un termine con uno uguale. In Lean questi passi sono riscritture, eseguite con `rw`. Questa sezione le apre: mostra che l'uguaglianza è un tipo induttivo del Capitolo 2 e che una riscrittura è un uso del suo eliminatore.

## Il tipo Eq

L'enunciato `a = b` è il tipo `Eq a b`. Lean lo definisce come un tipo induttivo con un unico costruttore:

```lean
#print Eq
```

```text
inductive Eq.{u_1} : {α : Sort u_1} → α → α → Prop
number of parameters: 2
constructors:
Eq.refl : ∀ {α : Sort u_1} (a : α), a = a
```

L'unico costruttore `Eq.refl a` dimostra `a = a`, e nient'altro. Quindi l'unico modo di costruire una dimostrazione di un'equazione è `rfl`, salvo il calcolo della @sec:typ-defeq: `rfl : 2 + 2 = 4` viene accettato perché `2 + 2` si calcola in `4`. Ogni altra dimostrazione di un'equazione, per lemma o con `ring`, è in fondo un termine costruito da `rfl` e dall'eliminatore.

L'eliminatore dice come usare una dimostrazione di `a = b`. A parole: se una proprietà vale per `a`, e `a = b`, allora vale per `b`. È la regola che F1 chiama sostituzione degli uguali. Lean la offre in diverse forme. Quella che usa `rw` è `Eq.mpr`, insieme a `congrArg`:

```lean
#check @Eq.mpr
#check @congrArg
```

```text
@Eq.mpr : {α β : Sort u_1} → α = β → β → α
@congrArg : ∀ {α : Sort u_1} {β : Sort u_2} {a₁ a₂ : α} (f : α → β), a₁ = a₂ → f a₁ = f a₂
```

`congrArg f h` trasforma `h : a₁ = a₂` in `f a₁ = f a₂`: argomenti uguali danno valori uguali. `Eq.mpr` prende un'equazione tra due tipi `α = β` e trasforma un termine di `β` in un termine di `α`. Con `α` e `β` enunciati, trasforma una dimostrazione del nuovo enunciato in una dimostrazione di quello vecchio.

## Che cosa costruisce rw

Prendi l'obiettivo `a + 1 = b + 1` con `h : a = b`. La tattica `rw [h]` sostituisce ogni `a` nell'obiettivo con `b`. Allora l'obiettivo è `b + 1 = b + 1`, e `rw` lo chiude con `rfl`, che prova dopo ogni riscrittura. `show_term` mostra il termine:

```lean
example (a b : ℕ) (h : a = b) : a + 1 = b + 1 := by
  show_term rw [h]
```

```text
Try this:
  [apply] exact Eq.mpr (id (congrArg (fun _a => _a + 1 = b + 1) h)) (Eq.refl (b + 1))
```

Leggi il termine dall'interno verso l'esterno. La funzione `fun _a => _a + 1 = b + 1` è l'obiettivo con un buco al posto dell'`a`; è il `motive` della riscrittura. `congrArg` gli applica `h`, e dà una dimostrazione di `(a + 1 = b + 1) = (b + 1 = b + 1)`. L'`id` non cambia nulla. Poi `Eq.mpr` trasforma la dimostrazione `Eq.refl (b + 1)` del nuovo obiettivo in una dimostrazione dell'obiettivo vecchio. La @fig:tac-rewrite mostra i passi.

::: figure fig:tac-rewrite {fig=f4-tac-rewrite width=1.0}
Che cosa fa `rw [h]` con `h : a = b`. L'obiettivo viene trasformato in un `motive` astraendo `a`, e il `motive` applicato a `b` è il nuovo obiettivo, che `rfl` chiude. Nel termine, `congrArg` del `motive` e di `h` è un'equazione tra l'obiettivo vecchio e quello nuovo. Poi `Eq.mpr` trasforma una dimostrazione del nuovo obiettivo in una dimostrazione dell'obiettivo vecchio.
:::

::: proposition prop:tac-rw-is-eq-rec (Una riscrittura è un'applicazione dell'eliminatore di Eq) {lean="none: a fact about the terms that a tactic builds; the show_term run above shows one case"}
Sia `h : a = b` e sia l'obiettivo `P a`, dove `P` è l'obiettivo con ogni `a` astratto. Allora `rw [h]` cambia l'obiettivo in `P b`, e il termine che mette al posto dell'obiettivo vecchio è `Eq.mpr (congrArg P h) ?new`, dove `?new : P b` è il nuovo obiettivo. Con `rw [← h]` i ruoli di `a` e `b` si scambiano.
:::

::: proof
`congrArg P h` ha tipo `P a = P b`, e `Eq.mpr` con questa equazione trasforma un termine di `P b` in un termine di `P a`. Quindi il termine ha il tipo dell'obiettivo vecchio, e il suo unico buco è il nuovo obiettivo. `Eq.mpr` è a sua volta definito con `▸`, e il triangolo sta per un'applicazione del ricursore `Eq.rec` del tipo induttivo `Eq`. Per `rw [← h]`, la tattica usa l'equazione `h.symm : b = a` al posto di `h`.
:::

Puoi scrivere lo stesso termine a mano. Con il `motive` `P` dato come variabile, il termine non ha bisogno di `id`:

```lean
theorem F4.rw_term (P : ℕ → Prop) (a b : ℕ) (h : a = b) (hb : P b) : P a :=
  Eq.mpr (congrArg P h) hb
```

Una lista di riscritture è una catena di questi termini, uno per ogni equazione. La freccia `←` usa un'equazione da destra a sinistra:

```lean
example (a b c : ℕ) (h1 : a = b) (h2 : c = b) : a = c := by
  rw [h1, ← h2]
```

Dopo `rw [h1]` l'obiettivo è `b = c`. Dopo `rw [← h2]` ogni `b` viene sostituito con `c`, quindi l'obiettivo è `c = c`, e `rfl` lo chiude. Una riscrittura fallisce quando il membro sinistro dell'equazione non compare nell'obiettivo. Inoltre riscrive tutti i punti in cui il membro sinistro compare, e possono essere più di quanti ne vuoi. `nth_rw` e `conv` scelgono i punti, quando serve.

## Funzioni uguali e insiemi uguali

Due funzioni sono uguali quando coincidono in ogni punto. È la regola dell'*estensionalità delle funzioni*, e la tattica `funext x` la applica: trasforma l'obiettivo `f = g` in `f x = g x` per una nuova variabile `x`.

```lean
example : (fun x : ℕ => x + 0) = (fun x => x) := by
  funext x
  rfl
```

In Lean 4 l'estensionalità delle funzioni è un teorema, `funext`. È dimostrata dall'assioma `Quot.sound` della Sezione 3.7. Nella teoria dei tipi del Capitolo 2 senza assiomi non si può dimostrare.

Per gli insiemi, la tattica `ext x` fa lo stesso: due insiemi sono uguali quando hanno gli stessi elementi. Trasforma `A = B` in `x ∈ A ↔ x ∈ B`, che è la dimostrazione di F1 con «ogni elemento dell'uno è un elemento dell'altro».

```lean
example (A B : Set ℕ) : A ∩ B = B ∩ A := by
  ext x
  constructor
  · rintro ⟨ha, hb⟩
    exact ⟨hb, ha⟩
  · rintro ⟨hb, ha⟩
    exact ⟨ha, hb⟩
```

Dopo `ext x` l'obiettivo è:

```text
A B : Set ℕ
x : ℕ
⊢ x ∈ A ∩ B ↔ x ∈ B ∩ A
```

La tattica `rintro` è `intro` seguita da `rcases` sulla nuova ipotesi: `x ∈ A ∩ B` è una coppia, quindi lo schema `⟨ha, hb⟩` dà un nome alle sue due parti. La tattica `ext` funziona per ogni tipo con un lemma di estensionalità in Mathlib: funzioni, insiemi, coppie, matrici, applicazioni lineari.

La tattica `congr` va nella direzione opposta. Trasforma l'obiettivo `f x = f y` in `x = y`, per `congrArg`. Con un numero scende di tanti livelli:

```lean
example (f : ℕ → ℕ) (a b : ℕ) (h : a = b) : f (a + 1) = f (b + 1) := by
  congr 1
  rw [h]
```

Dopo `congr 1` l'obiettivo è `a + 1 = b + 1`. Un `congr` senza numero va oltre, fino a `a = b`, e lo chiude con l'ipotesi `h`. Attenzione a `congr` quando le funzioni non sono le stesse: da `f x = g y` produce gli obiettivi `f = g` e `x = y`, e il primo può essere falso quando l'equazione è vera.

## Catene con calc

Un calcolo su carta è una catena $a = b \le c = d$, con una ragione per ogni passo. In Lean la stessa catena è un blocco `calc`. Ogni riga dà il termine successivo, la relazione e una dimostrazione del passo:

```lean
example (a b : ℝ) : 2 * a * b ≤ a ^ 2 + b ^ 2 := by
  calc 2 * a * b = 2 * a * b + 0 := by ring
    _ ≤ 2 * a * b + (a - b) ^ 2 := by gcongr; positivity
    _ = a ^ 2 + b ^ 2 := by ring
```

Il `_` all'inizio di una riga sta per il membro destro della riga precedente. Lean unisce i passi con i lemmi di transitività di ogni coppia di relazioni: `=` poi `≤` dà `≤`, `≤` poi `<` dà `<`. La @fig:tac-calc-chain mostra la catena. Il passo centrale usa `gcongr`, che riduce $2ab + 0 \le 2ab + (a - b)^2$ a $0 \le (a - b)^2$, e `positivity` dimostra che un quadrato non è negativo.

::: figure fig:tac-calc-chain {fig=f4-tac-calc-chain width=1.0}
La dimostrazione `calc` di $2ab \le a^2 + b^2$. Ogni riga ha una relazione, un termine e la sua dimostrazione. Il primo e l'ultimo passaggio sono equazioni dimostrate con `ring`, mentre il passaggio centrale è una disuguaglianza. Un solo `≤` tra le equazioni rende l'intera catena un `≤`.
:::

Un passo può anche essere un termine. Nella dimostrazione seguente i due passi sono lemmi di Mathlib, applicati alle ipotesi:

```lean
example (a b : ℝ) (hab : 0 ≤ a) (h : a ≤ b) : a * a ≤ b * b :=
  calc a * a ≤ b * a := mul_le_mul_of_nonneg_right h hab
    _ ≤ b * b := mul_le_mul_of_nonneg_left h (hab.trans h)
```

Il primo passo moltiplica `a ≤ b` a destra per `a ≥ 0`, e il secondo lo moltiplica a sinistra per `b ≥ 0`, dove `hab.trans h : 0 ≤ b` viene dalla transitività. Un blocco `calc` è un termine, quindi questa dimostrazione non ha `by`.

::: check chk:tac-rewrite
1. L'obiettivo è `f (a + a) = f (2 * a)`, e `h : a + a = 2 * a`. Qual è il `motive` di `rw [h]`, e qual è il nuovo obiettivo?
2. Perché `rw [h]` con `h : x = y` fallisce sull'obiettivo `y + 1 = 3`? Che cosa otterresti con `rw [← h]`?
3. Quale relazione dimostra la catena `a < b`, `b = c`, `c ≤ d`?
:::
