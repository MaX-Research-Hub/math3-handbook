---
title: Dal libro a Lean e ritorno
source: content/F4-formal-mathematics/11-math3-lean/05-m3l-book.md
source_hash: "e6bf831a"
translator: agent
reviewed_by: ""
---

Questa sezione segue i legami in entrambe le direzioni: da un enunciato del libro alla sua forma in Lean e da `book.json` al PDF che leggi.

## Un enunciato e il suo legame

Nel Markdown di A1 il teorema rango-nullità per le applicazioni lineari è un blocco con un'etichetta, e nient'altro:

```markdown
::: theorem thm:rank-nullity-maps (Rank-nullity theorem)
Let $V$ be a vector space of finite dimension, and let $T \colon V \to W$ be linear. ...
:::
```

In `book.json` al pin, l'etichetta `thm:rank-nullity-maps` appartiene al teorema `Math3.A1.finrank_eq_finrank_ker_add_finrank_range`, righe 164-172 di `Math3/A1/Ch06LinearMaps.lean`, con stato `proved`. Quando il libro viene compilato, il PDF stampa un piccolo segno e questo nome dopo il teorema, e l'appendice degli enunciati formali lo elenca.

Lo strumento `mhb check` del manuale controlla i legami dal lato del testo. Ogni definizione, teorema, proposizione, lemma e corollario richiede un legame in `book.json` oppure una ragione `lean="none: ..."`. Un legame mancante è un avviso, poiché il codice Lean segue il testo e potrebbe arrivare più tardi. Un legame la cui dichiarazione contiene `sorry` o un altro assioma è un errore per i volumi di scuola e del primo livello universitario. Molti enunciati di questo volume riguardano Lean stesso, quindi portano una ragione, come fa la @def:m3l-tie.

## Un esercizio dal libro a Lean

Un esercizio con il segno `lean=true` ha tre forme, e un'etichetta le unisce. La @fig:m3l-exercise-flow segue l'esercizio `exr:eig-commuting` di A1.

::: figure fig:m3l-exercise-flow {fig=f4-m3l-exercise-flow width=1.0}
Un esercizio in tre luoghi. Il libro lo enuncia a parole. La libreria `Exercises` lo enuncia come un `def` di tipo `Prop` con l'etichetta, accanto a uno scheletro con `sorry`. La libreria `Solutions` lo dimostra, con la stessa etichetta. `book.json` ha due voci per l'etichetta: un esercizio con stato `stated` e una soluzione con stato `proved`.
:::

Ecco lo stesso schema per un piccolo esercizio, in un file controllato al pin. L'enunciato porta l'etichetta. Lo scheletro, che non la porta, contiene `sorry`.

```lean
import Mathlib.Algebra.BigOperators.Intervals
import Mathlib.Tactic.Ring
import Math3.Core

namespace Math3.Exercises.F4

/-- **Exercise (sum of odd numbers).** The first `n` odd numbers add up to `n ^ 2`. -/
@[book "exr:m3l-odd-sum"]
def OddSum : Prop :=
  ∀ n : ℕ, ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2

end Math3.Exercises.F4
```

```text
/-- Replace `sorry` by your proof. -/
theorem oddSum : OddSum := by
  sorry
```

La soluzione si trova in un'altra libreria e in un altro namespace, e porta l'etichetta dell'esercizio.

```lean
namespace Math3.Solutions.F4

@[book "exr:m3l-odd-sum"]
theorem oddSum : Math3.Exercises.F4.OddSum := by
  intro n
  induction n with
  | zero => simp
  | succ k ih => rw [Finset.sum_range_succ, ih]; ring

end Math3.Solutions.F4
```

`checkaxioms` accetta lo scheletro, poiché si trova in `Exercises` e non ha etichetta. Rifiuterebbe l'enunciato o la soluzione se uno dei due usasse `sorry`.

## Lavorare sugli esercizi

Per fare gli esercizi di un volume in Lean, clona math3-lean, esegui `lake exe cache get` per scaricare Mathlib già compilato ed esegui `lake build` una volta. Poi apri il file del capitolo in `Math3/Exercises/`, sostituisci un `sorry` con la tua dimostrazione e controllala con `#print axioms`. Le soluzioni si trovano in `Math3/Solutions/`. Leggine una solo dopo aver provato.

## Fino a dove arrivano i legami

La @fig:m3l-coverage conta, per ogni volume con una libreria, gli enunciati formali del testo e i loro legami al pin.

::: figure fig:m3l-coverage {fig=f4-m3l-coverage width=1.0}
Gli enunciati formali di ogni volume con una libreria al pin, ripartiti per stato: legati in `book.json`, con una ragione `lean="none: ..."`, o ancora nessuno dei due. Ogni enunciato di F1, A1, N1, S1, S11 e S23 ha un legame o una ragione. A2, N2 e D1 hanno librerie ma nessun legame ancora, e P1 è legato fino al Capitolo 8. I conteggi provengono dal Markdown del manuale e dalla sua copia di `book.json`.
:::

I volumi del primo anno sono legati, o lo saranno, un capitolo alla volta, da un agente che scrive il codice Lean dopo il testo. Questo volume avrà la sua libreria nello stesso modo.

::: check chk:m3l-book
1. Quale dichiarazione Lean e quale file appartengono a `thm:rank-nullity-maps`?
2. Perché `checkaxioms` accetta lo scheletro ma non una soluzione con `sorry`?
3. Quali volumi nella @fig:m3l-coverage hanno enunciati che non sono né legati né accompagnati da una ragione?
:::
