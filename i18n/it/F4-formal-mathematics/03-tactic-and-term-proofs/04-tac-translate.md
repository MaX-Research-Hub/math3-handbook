---
title: Da una forma all'altra
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/04-tac-translate.md
source_hash: "30612211"
translator: agent
reviewed_by: ""
---

Questa sezione usa due strumenti: `show_term` trasforma le tattiche in un termine, e `exact?` cerca in Mathlib un termine che chiuda un obiettivo.

## Il termine di un blocco di tattiche

La tattica `show_term tac` esegue `tac` e poi stampa il termine che `tac` ha costruito, come suggerimento «Try this». Il blocco può essere una sola tattica o diverse righe, rientrate sotto `show_term`.

```lean
example (p q r : Prop) (hpq : p → q) (hqr : q → r) : p → r := by
  show_term
    intro hp
    apply hqr
    apply hpq
    exact hp
example (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  show_term constructor <;> assumption
```

```text
Try this:
  [apply] exact fun hp => hqr (hpq hp)
Try this:
  [apply] exact ⟨hp, hq⟩
```

Il primo termine è quello della @fig:tac-opening. La seconda riga usa il combinatore `<;>` della Sezione 3.6: esegue `assumption` su ciascun obiettivo prodotto da `constructor`. La ricerca che `assumption` fa non lascia traccia nel termine, che è la coppia `⟨hp, hq⟩`. Nell'editor, un clic sul suggerimento mette `exact ⟨hp, hq⟩` al posto della riga `show_term`.

Quindi il termine di una dimostrazione con tattiche può essere molto più breve della sua ricerca e molto più lungo del sorgente. Il termine di `rw` usa `Eq.mpr` e `congrArg`, che la Sezione 3.5 spiega. Leggi termini come questi per capire cosa fa una tattica, ma non incollarli in un file: la tattica è il sorgente più chiaro.

## Cercare nella libreria

La maggior parte dei piccoli obiettivi in una dimostrazione sono fatti che Mathlib ha già. La tattica `exact?` cerca nella libreria un termine che chiuda l'obiettivo: un lemma, applicato alle ipotesi e alle variabili dell'obiettivo. La tattica `apply?` restituisce anche lemmi la cui conclusione corrisponde all'obiettivo e che lasciano nuovi obiettivi.

```lean
example (n : ℕ) : n ≤ n + 1 := by
  exact?
example (a b : ℕ) : a + b = b + a := by
  exact?
example (x : ℝ) : 0 ≤ x ^ 2 := by
  apply?
```

```text
Try this:
  [apply] exact Nat.le_add_right n 1
Try this:
  [apply] exact Nat.add_comm a b
Try this:
  [apply] exact sq_nonneg x
```

Ogni suggerimento indica il nome di un lemma, e quel nome è il risultato utile. `Nat.le_add_right` afferma che $n \le n + k$ per ogni $n$ e $k$. `sq_nonneg` afferma che un quadrato in un anello ordinato non è negativo. Metti il suggerimento nel file al posto di `exact?`. Una ricerca richiede tempo, e Lean la rifarebbe ogni volta che controlla il file.

Quando la ricerca non trova nulla, `exact?` riporta un errore. Questo può significare che il fatto non è in Mathlib in questa forma, oppure che l'obiettivo è falso, oppure che richiede un'ipotesi che il contesto non ha. La @sec:finding-lemmas dà gli altri modi per trovare un lemma: il nome tramite le regole di denominazione, e le pagine di ricerca di Mathlib.

## Un termine nel mezzo di una dimostrazione con tattiche

Le due forme si mescolano a ogni passo, tramite `exact`, `refine` e `have`. Quindi la scelta tra termini e tattiche si fa riga per riga, non una volta sola per un'intera dimostrazione.

```lean
example (p q r : Prop) (hp : p) (hqr : q ∧ r) : (p ∧ q) ∧ r := by
  refine ⟨⟨hp, ?_⟩, ?_⟩
  · exact hqr.1
  · exact hqr.2
```

Qui il termine `⟨⟨hp, ?_⟩, ?_⟩` fissa la forma della dimostrazione e dà la parte già nota. I due buchi sono gli obiettivi `q` e `r`, in quest'ordine, e ciascuno è chiuso da una proiezione. Una buona dimostrazione spesso ha questa forma: un termine dà la struttura, e le tattiche riempiono i buchi che richiedono lavoro.

::: check chk:tac-translate
1. `show_term` stampa `exact ⟨hp, hq⟩` per `constructor <;> assumption`. Dov'è, nel termine, la ricerca fatta da `assumption`?
2. Perché metti il suggerimento di `exact?` nel file al posto di `exact?`?
3. L'obiettivo è `p ∧ q ∧ r`, e `hq : q` è un'ipotesi. Dopo `refine ⟨?_, hq, ?_⟩`, quali obiettivi restano?
:::
