---
title: La ricorsione in Lean
source: content/F3-set-theory/04-transfinite-recursion/07-tfr-lean.md
source_hash: "5350aa36"
translator: agent
reviewed_by: ""
---

Questa sezione mostra l'induzione, la ricorsione e i punti fissi in Lean e in Mathlib. Come prima, puoi leggerla senza eseguire Lean, e il testo spiega ogni riga. Tutti i listati sono stati verificati con Lean 4 e Mathlib.

## Induzione

In Mathlib, `WellFounded r` afferma che una relazione `r : α → α → Prop` su un tipo `α` è ben fondata. La definizione dice che ogni elemento è accessibile: non si può scendere all'infinito partendo da lì. Mathlib dimostra che questo equivale alla @def:tfr-well-founded, un elemento minimale in ogni insieme non vuoto.

```lean
example {α : Type} (r : α → α → Prop) (hr : WellFounded r) (P : α → Prop)
    (h : ∀ x, (∀ y, r y x → P y) → P x) (a : α) : P a :=
  hr.induction a h

example (P : Ordinal → Prop) (h : ∀ o, (∀ o' < o, P o') → P o) (o : Ordinal) : P o :=
  WellFoundedLT.induction o h

example : WellFounded (fun x y : ZFSet => x ∈ y) :=
  ZFSet.mem_wf
```

Il primo esempio è la @prop:tfr-well-founded-induction, con una proprietà `P` al posto dell'insieme $X$. L'ipotesi `h` dice: se `P` vale in ogni predecessore `y` di `x`, allora vale in `x`. Il secondo esempio è il punto 2 del @thm:tfr-induction per gli ordinali di Mathlib. Il nome dice che `<` su `Ordinal` è ben fondata, e `WellFoundedLT.induction` è l'induzione su di essa. Il terzo esempio è il punto 1 della @prop:tfr-epsilon-well-founded: l'appartenenza negli insiemi del modello di ZFC di Mathlib è ben fondata.

## Ricorsione

Il teorema di ricorsione è `WellFounded.fix`. Prende la regola `G`, che dà il valore in `x` a partire da `x` e dai valori nei predecessori di `x`, e restituisce la funzione $F$ del @thm:tfr-recursion-wf.

```lean
example {α β : Type} (r : α → α → Prop) (hr : WellFounded r)
    (G : ∀ x, (∀ y, r y x → β) → β) (x : α) :
    WellFounded.fix (C := fun _ => β) hr G x
      = G x (fun y _ => WellFounded.fix (C := fun _ => β) hr G y) :=
  WellFounded.fix_eq hr G x
```

Il lemma `WellFounded.fix_eq` è l'equazione del teorema: il valore in `x` è `G` applicato a `x` e alla funzione che manda ogni predecessore `y` nel suo valore. I valori appartengono a un tipo `β`. Il secondo argomento di `G` prende una dimostrazione del fatto che `y` è un predecessore di `x`, quindi è la restrizione $F \restriction \operatorname{pred}_R(x)$. L'argomento `(C := fun _ => β)` dice che il tipo dei valori non dipende da `x`.

## Tre casi

Per gli ordinali, Mathlib dà la ricorsione con tre casi della @prop:tfr-three-cases come `Ordinal.limitRecOn`. Il listato definisce con essa le iterate dell'@ex:tfr-iterates, e verifica le tre regole.

```lean
noncomputable def iter (f : Ordinal → Ordinal) (a o : Ordinal) : Ordinal :=
  Ordinal.limitRecOn o a (fun _ b => f b) (fun o _ g => ⨆ x : Set.Iio o, g x.1 x.2)

example (f : Ordinal → Ordinal) (a : Ordinal) : iter f a 0 = a :=
  Ordinal.limitRecOn_zero ..

example (f : Ordinal → Ordinal) (a o : Ordinal) : iter f a (o + 1) = f (iter f a o) :=
  Ordinal.limitRecOn_add_one ..

example (f : Ordinal → Ordinal) (a o : Ordinal) (h : Order.IsSuccLimit o) :
    iter f a o = ⨆ x : Set.Iio o, iter f a x.1 :=
  Ordinal.limitRecOn_limit _ _ _ _ h
```

La definizione `iter f a o` è $F(o)$ con $F(0) = a$, $F(\beta + 1) = f(F(\beta))$ e l'estremo superiore nei limiti. I suoi tre argomenti dopo `o` sono i tre casi. Il valore in `0` è `a`. La regola per i successori prende il valore precedente `b` e lo manda in `f b`. La regola per un limite `o` prende la funzione `g`, che dà il valore in ogni ordinale minore di `o`. Restituisce l'estremo superiore `⨆` di questi valori sull'insieme `Set.Iio o` degli ordinali minori di `o`. La parola `noncomputable` dice che Lean non può eseguire questa definizione come programma, poiché gli ordinali non sono oggetti finiti. I tre esempi enunciano le tre regole della @prop:tfr-three-cases, e `Order.IsSuccLimit o` dice che `o` è un limite.

## Funzioni normali e punti fissi

```lean
example (a : Ordinal) : Order.IsNormal (a + ·) :=
  Ordinal.isNormal_add_right a

example (f : Ordinal → Ordinal) (hf : Order.IsNormal f) (a : Ordinal) :
    f (Ordinal.nfp f a) = Ordinal.nfp f a :=
  Ordinal.nfp_fp hf a

example (f : Ordinal → Ordinal) (a : Ordinal) (n : ℕ) : f^[n] a ≤ Ordinal.nfp f a :=
  Ordinal.iterate_le_nfp f a n

example : Ordinal.nfp (Ordinal.omega0 + ·) 0 = Ordinal.omega0 * Ordinal.omega0 :=
  Ordinal.nfp_add_zero Ordinal.omega0

example (f : Ordinal → Ordinal) (hf : Order.IsNormal f) (a : Ordinal) : a ≤ f a :=
  hf.strictMono.le_apply
```

`Order.IsNormal f` è la @def:tfr-normal, e il primo esempio è il punto 1 dell'@ex:tfr-normal-examples. L'`Ordinal.nfp f a` di Mathlib, il punto fisso successivo, è $\sup_n f^n(a)$, scritto con `f^[n] a` per $f^n(a)$. Il secondo e il terzo esempio sono il punto 1 del @thm:tfr-fixed-point: è un punto fisso, ed è maggiore o uguale a ogni iterata. Il quarto esempio è la @sec:tfr-normal: il primo punto fisso di $\alpha \mapsto \omega + \alpha$ è $\omega \cdot \omega = \omega^2$, dove `Ordinal.omega0` è $\omega$. L'ultimo esempio è l'@ex:tfr-increasing per una funzione normale.

## Nessun collasso di Mostowski

Mathlib non ha il collasso di Mostowski, e non diamo alcun listato per il @thm:tfr-mostowski. Ha però il caso di un buon ordinamento nell'@ex:tfr-collapse-well-order: `Ordinal.type` manda un buon ordinamento nel suo ordinale. `Ordinal.typein` manda un punto nell'ordinale del segmento sotto di esso, come nella @sec:wo-lean. Per l'appartenenza, `ZFSet.mem_wf` e la ricorsione `WellFounded.fix` danno tutte le parti che la dimostrazione usa.

::: check chk:tfr-lean
1. Nel listato per `WellFounded.fix`, qual è il tipo del secondo argomento di `G`, e a quale insieme del capitolo corrisponde?
2. Quale dei tre casi di `iter` usa l'estremo superiore, e su quale insieme?
3. Che cosa significa `f^[n] a`? Che cos'è `Ordinal.nfp f a` quando `f a = a`?
:::
