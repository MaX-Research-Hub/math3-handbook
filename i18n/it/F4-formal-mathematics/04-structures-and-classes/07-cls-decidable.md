---
title: Proposizioni decidibili
source: content/F4-formal-mathematics/04-structures-and-classes/07-cls-decidable.md
source_hash: "cb8a91ab"
translator: agent
reviewed_by: ""
---

Un programma può scegliere tra due strade in base a un booleano, ma non in base a una proposizione. In Lean, `Prop` e `Bool` sono tipi diversi: una proposizione è un tipo di dimostrazioni, e un booleano è uno di due valori. Eppure scrivi `if n % 2 = 0 then ... else ...`, con una proposizione dopo `if`. Questa sezione mostra la classe che rende possibile questo, e cosa succede quando non esiste un'istanza.

## La classe Decidable

```lean
#check @ite
#print Decidable
```

```text
@ite : {α : Sort u_1} → (c : Prop) → [h : Decidable c] → α → α → α
class Decidable (p : Prop) : Type
number of parameters: 1
fields:
  Decidable.decide : Bool
  Decidable.reflects_decide : (decide p).Reflects p
constructor:
  Decidable.intro {p : Prop} (decide : Bool) (reflects_decide : decide.Reflects p) : Decidable p
```

La funzione `ite` è l'`if` di Lean. La sua condizione `c` è una proposizione, e prende un'istanza di `Decidable c`. Quella istanza contiene un booleano `decide`, e una dimostrazione che il booleano riflette `p`: è `true` quando `p` vale e `false` quando `p` non vale. L'`if` sceglie in base al booleano.

::: definition def:cls-decidable (Proposizione decidibile) {lean="none: the class Decidable of the core library"}
Una proposizione $p$ è **decidibile** quando esiste un'istanza di `Decidable p`: un booleano, con una dimostrazione che il booleano è `true` esattamente quando $p$ vale. Un predicato è decidibile quando ogni suo valore lo è.
:::

La libreria base e Mathlib hanno istanze per le proposizioni che un programma può verificare. L'uguaglianza e l'ordine tra numeri naturali sono decidibili, così come i connettivi di proposizioni decidibili:

```lean
#synth DecidableEq ℕ
#print instDecidableEqNat
#check @instDecidableAnd
#synth Decidable (3 < 5 ∧ 2 ∣ 8)
#synth Decidable (Nat.Prime 97)
```

```text
instDecidableEqNat
@[instance_reducible] def instDecidableEqNat : DecidableEq ℕ :=
Nat.decEq
@instDecidableAnd : {p q : Prop} → [dp : Decidable p] → [dq : Decidable q] → Decidable (p ∧ q)
instDecidableAnd
Nat.decidablePrime 97
```

`Nat.decEq` è la funzione che confronta due numeri naturali, e `instDecidableAnd` costruisce una decisione di $p \land q$ a partire da decisioni di $p$ e $q$. La ricerca di istanze costruisce la decisione di una proposizione composta tramite queste regole, come ha costruito il modulo della Sezione 4.4. La @fig:cls-decidable mostra il percorso dalla proposizione al booleano.

::: figure fig:cls-decidable {fig=f4-cls-decidable width=1.0}
Dalla proposizione al booleano. La ricerca di istanze dà un'istanza di `Decidable p`, il cui campo `decide` è un booleano, e il cui secondo campo collega il booleano a `p`. Un `if` sceglie in base al booleano; la tattica `decide` verifica che sia `true` e ottiene una dimostrazione di `p`. Per `∀ x : ℝ, x = x` la ricerca fallisce, e nessuno dei due passaggi è possibile.
:::

La funzione `decide` trasforma una proposizione decidibile in un booleano, e `#eval` lo fa direttamente:

```lean
#eval (10 : ℕ) ∣ 30
#eval decide ((7 : ℕ) < 3)
#eval decide (∃ n, n < 5 ∧ n * n = 9)
#eval decide (∀ n < 20, n * n ≠ 50)
def F4.parity (n : ℕ) : String := if n % 2 = 0 then "even" else "odd"
#eval F4.parity 7
```

```text
true
false
true
true
"odd"
```

La terza e la quarta riga contengono quantificatori. Un quantificatore su tutti i numeri naturali non è decidibile in generale, ma uno con un limite lo è: l'istanza verifica ogni $n$ sotto il limite.

## La tattica decide

La tattica `decide` dimostra una proposizione decidibile mediante calcolo. Valuta il booleano dell'istanza, e se il booleano è `true`, il campo `reflects_decide` dà una dimostrazione. Con `show_term`, Lean stampa il termine che la tattica ha prodotto:

```lean
example : Nat.Prime 97 := by show_term decide
```

```text
Try this:
  [apply] exact of_decide_eq_true (id (Eq.refl true))
```

La dimostrazione è `Eq.refl true`, una dimostrazione che `true = true`. Il kernel la accetta come dimostrazione di `decide (Nat.Prime 97) = true`, poiché i due membri sono uguali per calcolo. Il lemma `of_decide_eq_true` dà poi `Nat.Prime 97`. Quindi il kernel stesso esegue il test di primalità, con le divisioni per tentativi di `Nat.decidablePrime`. Questo è sicuro, poiché il kernel controlla ogni passaggio. È lento per numeri grandi; il Capitolo 3 ha incontrato `native_decide`, che esegue codice compilato al posto del kernel e aggiunge un assioma.

## Nessuna decisione

L'uguaglianza tra numeri reali non è decidibile da un programma. In Mathlib un numero reale è una classe di successioni di Cauchy di numeri razionali. Nessun programma può verificare se due di queste successioni hanno lo stesso limite, poiché dovrebbe esaminare infiniti termini. Quindi la ricerca di un'istanza fallisce:

```text
#eval ∀ x : ℝ, x = x
```

```text
error: failed to synthesize
  Decidable (∀ (x : ℝ), x = x)

Hint: Additional diagnostic information may be available using the `set_option diagnostics true` command.
```

Ciononostante, Mathlib afferma che ogni proposizione è decidibile, mediante la logica classica:

```lean
#check @Classical.propDecidable
```

```text
Classical.propDecidable : (a : Prop) → Decidable a
```

Questa istanza usa l'assioma della scelta. Dà un valore di `Decidable p` senza alcun programma al suo interno: il booleano esiste, ma nulla lo calcola. Mathlib ne deriva `Real.decidableEq`, quindi una definizione per casi su numeri reali passa il controllo di tipo, ma non può essere eseguita:

```text
def F4.f (x : ℝ) : ℕ := if x = 0 then 0 else 1
```

```text
error: failed to compile definition, consider marking it as 'noncomputable' because it depends on 'Real.decidableEq', which is 'noncomputable'
```

```lean
noncomputable def F4.g (x : ℝ) : ℕ := if x = 0 then 0 else 1
#check F4.g
```

```text
F4.g (x : ℝ) : ℕ
```

La parola `noncomputable` dice a Lean di non generare codice per `F4.g`. La definizione è comunque una funzione, e puoi dimostrare fatti su di essa, come `F4.g 0 = 0`. Gran parte dell'analisi di Mathlib è non calcolabile in questo modo. Le proposizioni decidibili sono la parte della matematica dove dimostrazione e calcolo si incontrano, e la tattica `decide` vi opera.

::: check chk:cls-decidable
1. Quali sono i due campi di un'istanza di `Decidable p`?
2. Perché `#eval decide (∀ n < 20, n * n ≠ 50)` funziona, mentre un quantificatore su tutto `ℕ` no?
3. Perché `def F4.f (x : ℝ) : ℕ := if x = 0 then 0 else 1` fallisce, e cosa cambia con `noncomputable`?
:::
