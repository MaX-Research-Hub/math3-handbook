---
title: Uguaglianza definizionale
source: content/F4-formal-mathematics/02-terms-and-types/08-typ-defeq.md
source_hash: "85ce4067"
translator: agent
reviewed_by: ""
---

Alcune equazioni Lean le dimostra con `rfl`, altre richiedono una dimostrazione. Il confine tra le due non coincide con la distinzione tra fatti facili e difficili: `n + 0 = n` è `rfl`, mentre `0 + n = n` non lo è. Questa sezione dice dove passa il confine e perché.

## Uguagli per calcolo

Lean calcola con i termini secondo poche regole. Un nome definito con `def` può essere sostituito dalla sua definizione. Una funzione `fun x => b` applicata a `a` diventa `b` con `a` al posto di `x`. Un ricursore applicato a un termine costruito con un costruttore diventa il caso relativo a quel costruttore. Due termini sono uguali per calcolo quando queste regole li portano allo stesso termine.

::: definition def:typ-definitional-equality (Uguaglianza definizionale) {lean="none: a relation of the kernel, not a proposition of Lean"}
Due termini sono **uguali per definizione** quando le regole del calcolo (sviluppare una definizione, applicare un `fun` al suo argomento, calcolare un ricursore su un costruttore) li portano allo stesso termine. Il kernel decide questa relazione quando controlla i tipi. Se `a` e `b` sono uguali per definizione, allora `rfl : a = b`.
:::

La @fig:typ-defeq-unfold mostra i passaggi per `2 + 2`. L'addizione su `ℕ` è definita per ricorsione sul secondo argomento, con `m + 0 = m` e `m + (n + 1) = (m + n) + 1`. Così `2 + 2` si calcola in `4`, e `rfl` dimostra `2 + 2 = 4`.

::: figure fig:typ-defeq-unfold {fig=f4-typ-defeq-unfold width=1.0}
Il termine `2 + 2` calcolato passaggio per passaggio. Il secondo argomento `2` è `succ 1`, quindi la regola per `succ` si applica e dà `succ (2 + 1)`. La stessa regola dà `succ (succ (2 + 0))`, e la regola per `0` dà `succ (succ 2)`, cioè `4`. Ogni passaggio è una delle regole del calcolo.
:::

```lean
example : 2 + 2 = 4 := rfl
example (n : ℕ) : n + 0 = n := rfl
example (n : ℕ) : n + 1 = Nat.succ n := rfl
example : (fun x : ℕ => x * x) 7 = 49 := rfl
```

Nella seconda riga `n` è una variabile, eppure la regola per `0` si applica, perché guarda solo il secondo argomento. La stessa regola non aiuta con `0 + n`: il secondo argomento è `n`, che non è né `0` né il `succ` di un termine, quindi il calcolo si ferma.

```text
example (n : ℕ) : 0 + n = n := rfl
```

Lean rifiuta questa riga con un errore.

```text
error: Type mismatch
  rfl
has type
  ?m.9 = ?m.9
but is expected to have type
  0 + n = n
```

Il termine `?m.9` è un buco che Lean non è riuscito a riempire: nessun singolo termine `a` rende `a = a` uguale a `0 + n = n` per calcolo.

## Una dimostrazione per induzione

L'enunciato `0 + n = n` è vero per ogni `n`, ma la sua dimostrazione richiede induzione: i due membri sono uguali per ogni valore di `n`, ma non per calcolo con `n` incognito.

::: proposition prop:typ-zero-add (Lo zero a sinistra)
Per ogni `n : ℕ`, `0 + n = n`.
:::

::: proof
Per induzione su `n`. Per `0`, `0 + 0 = 0` per calcolo. Se `0 + k = k`, allora `0 + (k + 1)` si calcola in `(0 + k) + 1`, che per ipotesi è `k + 1`. Come termine, questa è `Nat.rec` con `motive` uguale a `fun n => 0 + n = n`, come nella @sec:typ-recursion; come dimostrazione con tattiche, è `induction`.

```lean
theorem F4.zero_add (n : ℕ) : 0 + n = n :=
  Nat.rec (motive := fun n => 0 + n = n) rfl
    (fun _ ih => congrArg (· + 1) ih) n

theorem F4.zero_add' (n : ℕ) : 0 + n = n := by
  induction n with
  | zero => rfl
  | succ k ih => rw [Nat.add_succ, ih]
```
:::

Nel passo della dimostrazione come termine, `congrArg (· + 1) ih` ha tipo `0 + k + 1 = k + 1`, mentre l'obiettivo è `0 + (k + 1) = k + 1`. I due tipi differiscono, ma sono uguali per definizione, quindi il kernel accetta il termine. Buona parte del lavoro di un assistente di dimostrazione consiste in questi controlli.

## Due tipi di uguaglianza

Lean ha quindi due uguaglianze. L'uguaglianza definizionale è una relazione che il kernel decide per calcolo, e non la si dimostra mai: la si usa, spesso senza vederla. L'uguaglianza `a = b` è una proposizione, un tipo in `Prop`, con le sue dimostrazioni: `rfl` quando i due membri sono uguali per definizione, e una dimostrazione più lunga negli altri casi. Ogni uguaglianza definizionale dà una dimostrazione della proposizione, ma non ogni dimostrazione della proposizione nasce da un'uguaglianza definizionale.

La scelta di una definizione sposta il confine. Se l'addizione fosse stata definita per ricorsione sul primo argomento, `0 + n = n` sarebbe `rfl` e `n + 0 = n` richiederebbe induzione. Mathlib enuncia come lemmi le equazioni di cui ha bisogno, come `Nat.zero_add` e `Nat.add_zero`, così che una dimostrazione non dipenda da questa scelta. Usa `rfl` per i calcoli e i lemmi per i fatti.

## Decidere per calcolo

Il comando `#reduce` mostra il risultato del calcolo, e la tattica `decide` dimostra un enunciato la cui verità si può calcolare. La tattica trova un algoritmo per l'enunciato, lo esegue nel kernel e controlla che la risposta sia «vero».

```lean
#reduce (fun x : ℕ => x + 1) 2
#reduce fun n : ℕ => n + 0
example : 10 ∣ 100 := by decide
example : ∀ k < 5, k * k < 30 := by decide
```

```text
3
fun n => n
```

Un enunciato su tutti i numeri naturali non ha un algoritmo di questo tipo, e `decide` non lo dimostra: è il lavoro dell'induzione. Un calcolo può anche essere troppo lungo per il kernel. Il kernel di Lean calcola con i numerali in binario, quindi `2 ^ 64` è rapido, ma `decide` su un enunciato con mille casi può comunque superare il tempo massimo. Il Capitolo 7 mostra tattiche che fanno questo lavoro in modi migliori.

::: check chk:typ-defeq
1. Quali di queste dimostra `rfl`: `3 * 1 = 3`, `1 * n = n` con `n : ℕ`, `n * 1 = n` con `n : ℕ`? La moltiplicazione su `ℕ` è definita per ricorsione sul secondo argomento, con `m * 0 = 0` e `m * (n + 1) = m * n + m`.
2. Perché `rfl` non dimostra `0 + n = n`, benché l'enunciato sia vero per ogni valore di `n`?
3. `decide` dimostra `∀ n : ℕ, n + 0 = n`? Perché?
:::
