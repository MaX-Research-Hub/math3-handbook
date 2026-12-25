---
title: Universi
source: content/F4-formal-mathematics/02-terms-and-types/04-typ-universes.md
source_hash: "615eed08"
translator: agent
reviewed_by: ""
---

Ogni termine ha un tipo, e un tipo è un termine. Quindi un tipo ha a sua volta un tipo. Questa sezione dice quali sono i tipi dei tipi e perché non esiste un tipo che contenga tutti i tipi.

## Tipi dei tipi

La risposta di `#check ℕ` nella @sec:typ-terms era `ℕ : Type`. Il tipo `Type` contiene i tipi degli oggetti di uso quotidiano: `ℕ`, `ℝ`, `Bool`, `List ℕ`, `ℕ → ℝ`. Ma anche `Type` è un termine.

```lean
#check Type
#check Type 1
#check Prop
#check Type → Type
#check List
```

```text
Type : Type 1
Type 1 : Type 2
Prop : Type
Type → Type : Type 1
List.{u} (α : Type u) : Type u
```

::: definition def:typ-universe (Universo) {lean="none: the universes Sort u are primitives of the type theory"}
Un **universo** è un tipo i cui termini sono tipi. Lean ha gli universi `Sort u`, uno per ogni livello $u = 0, 1, 2, \dots$, con `Sort u : Sort (u + 1)`. L'universo `Sort 0` si scrive `Prop`, e `Sort (u + 1)` si scrive `Type u`, quindi `Type` è `Type 0`, cioè `Sort 1`.
:::

La @fig:typ-universe-ladder disegna gli universi come una pila. Ogni universo è un termine dell'universo superiore. Il tipo funzione `Type → Type` vive un livello sopra `Type`, perché è un tipo di funzioni che prendono tipi come argomenti. La definizione di `List` prende un tipo `α` in un universo qualsiasi `Type u` e restituisce un tipo nello stesso universo; il nome `u` è una *variabile di universo*, e `List.{u}` la mostra.

::: figure fig:typ-universe-ladder {fig=f4-typ-universe-ladder width=1.0}
Gli universi di Lean come una pila di fasce. Ogni fascia è un universo, con il nome a sinistra: `Prop` è `Sort 0`, `Type` è `Sort 1`, e così via. La fascia `Prop` contiene gli enunciati `2 + 2 = 4` e `∀ n : ℕ, n + 0 = n`, con le loro dimostrazioni sotto. La fascia `Type` contiene `ℕ`, `ℝ` e `ℕ → ℝ`, con i termini `3` e `2.5` sotto. Una linea tratteggiata unisce il nome di ogni fascia alla fascia superiore, che contiene quel nome come termine.
:::

## Prop

L'universo in fondo, `Prop`, è il **tipo delle proposizioni**. I suoi termini sono enunciati, come `2 + 2 = 4`, `∀ n : ℕ, n + 0 = n` e `False`. Un enunciato è un tipo, e i suoi termini sono le sue dimostrazioni. Quindi ci sono tre livelli: una dimostrazione `h`, l'enunciato `p` che essa dimostra, e `Prop`.

```lean
example : Prop := 2 + 2 = 4
example : 2 + 2 = 4 := rfl
#check (rfl : 2 + 2 = 4)
```

```text
rfl : 2 + 2 = 2 + 2
```

La prima riga dà un termine di `Prop`, l'enunciato. La seconda riga dà un termine dell'enunciato, una dimostrazione. La terza riga stampa il tipo di `rfl` come `2 + 2 = 2 + 2`, poiché `rfl` dimostra `a = a`; Lean lo accetta per `2 + 2 = 4` perché `4` e `2 + 2` danno lo stesso valore nel calcolo (la @sec:typ-defeq). La sezione successiva legge in questo modo ogni connettivo logico. `Prop` differisce da `Type` in due regole. Un tipo funzione i cui valori stanno in `Prop` sta di nuovo in `Prop`, da qualunque parte venga l'argomento: `∀ α : Type, α = α` è un enunciato, benché quantifichi su tutti i tipi. E due dimostrazioni di uno stesso enunciato sono uguali (la @prop:typ-proof-irrelevance).

## Nessun tipo di tutti i tipi

Perché non un singolo universo `Type` con `Type : Type`? Allora ogni tipo ci starebbe dentro e la pila avrebbe un solo livello. La prima teoria dei tipi di Martin-Löf, del 1971, aveva questa regola. Girard dimostrò nel 1972 che la teoria è allora incoerente: esiste un termine di tipo `False`. L'argomento segue il paradosso di Burali-Forti sulla collezione di tutti i buoni ordinamenti, un cugino del paradosso di Russell sull'insieme di tutti gli insiemi che non sono elementi di sé stessi.

::: proposition prop:typ-no-type-in-type (Nessun tipo di tutti i tipi) {lean="none: a fact about type theories, not a statement inside Lean"}
Una teoria dei tipi con tipi funzione dipendenti e un universo `U` con `U : U` è incoerente: ha un termine chiuso del tipo vuoto.
:::

::: proof
F7 dà la dimostrazione. L'idea, di Girard e nella forma breve di Hurkens [@hurkens1995], è la seguente. Con `U : U`, si può formare il tipo di tutti gli ordini ben fondati, ordinarlo mediante la relazione «è una parte iniziale di», e dimostrare che quest'ordine è esso stesso ben fondato. Allora è una parte propria di sé stesso, il che è impossibile in un ordine ben fondato. Ogni passo è un termine, e l'ultimo passo è un termine di `False`.
:::

Lean mantiene la pila di livelli, e Lean non ha il termine `Type : Type`. Prova `example : Type := Type` e ottieni un errore di tipo: `Type` ha tipo `Type 1`, non `Type`. Russell incontrò lo stesso problema nel 1908, e la sua risposta fu anch'essa una gerarchia di tipi [@russell1908].

I livelli costano poco in pratica. La maggior parte delle definizioni di Mathlib prende i propri tipi in `Type u` per una variabile di universo `u`, come fa `List.{u}`, così funzionano a ogni livello. Raramente scrivi tu un livello.

::: check chk:typ-universes
1. Quali sono i tipi di `ℕ → Prop`, di `Prop → Prop` e di `Type → Prop`?
2. `∀ α : Type, α → α` è un termine di `Prop` o di `Type 1`? E `(α : Type) → α → α`?
3. Perché Lean rifiuta `example : Type := Type`?
:::
