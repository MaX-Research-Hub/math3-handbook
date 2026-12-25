---
title: Dove chiedere aiuto
source: content/F4-formal-mathematics/01-lean-and-the-editor/06-ide-help.md
source_hash: "cd1d699c"
translator: agent
reviewed_by: ""
---

Prima o poi ti blocchi: non conosci il nome di un lemma, una tattica non fa quello che ti aspetti, oppure un messaggio di errore non ha senso per te. Questa sezione elenca i posti dove cercare, dal più vicino al più lontano. Le note in fondo al capitolo indicano libri e corsi. Il Capitolo 6 tratta a fondo la ricerca dei lemmi.

## Nell'editor

Il primo aiuto è nel file. Il riquadro del mouse e l'infoview della @sec:ide-infoview dicono cosa è ciascun nome. Un clic su un nome con Ctrl (Cmd su Mac) ne apre il sorgente. Tre comandi danno di più.

- `#check` con un nome ipotizzato verifica l'ipotesi. Se il nome è sbagliato, l'errore è breve e immediato.
- `#help tactic` con il nome di una tattica stampa la sua documentazione.
- `exact?` cerca in Mathlib un lemma che chiuda l'obiettivo.

Le prime righe di `#help tactic omega` sono qui sotto. La risposta completa prosegue indicando quali ipotesi la tattica usa, ed elenca le sue opzioni.

```lean
#help tactic omega
```

```text
syntax "omega"... [Lean.Parser.Tactic.omega]
  The `omega` tactic, for resolving integer and natural linear arithmetic problems.
```

La tattica `exact?` si sostituisce con una dimostrazione, se ne trova una. Qui sotto, l'obiettivo è $a < b + 1$ per numeri naturali con $a \leq b$.

```lean
example (a b : ℕ) (h : a ≤ b) : a < b + 1 := by
  exact?
```

```text
Try this:
  [apply] exact Order.lt_add_one_iff.mpr h
```

Il lemma che ha trovato riguarda un ordine qualsiasi con un successore, non solo `ℕ`: `Order.lt_add_one_iff` dice che `x < y + 1 ↔ x ≤ y`, e `.mpr` lo usa da destra a sinistra. Un clic sulla proposta nell'infoview la mette nel file al posto di `exact?`. Tieni la proposta, non la ricerca: la ricerca può richiedere secondi, mentre la riga che ha trovato è rapida da verificare. Quando `exact?` non trova nulla, il lemma forse non esiste in questa forma. Allora dividi l'obiettivo in passi più piccoli e cerca per ciascuno.

## La documentazione

La documentazione di Mathlib è un sito web all'indirizzo `leanprover-community.github.io/mathlib4_docs`. Ha una pagina per ogni file di Mathlib. In una pagina, ogni dichiarazione ha il suo enunciato completo, la sua docstring e un link «source» alla sua riga nel sorgente. Una casella di ricerca in cima trova le dichiarazioni per nome, o per parti del nome.

Due fatti ti aiutano a usare bene il sito. Primo, il sito mostra la versione più recente di Mathlib, che può essere più recente della versione del tuo progetto. Se un nome del sito è sconosciuto nel tuo progetto, il nome può essere nuovo, oppure può essere un vecchio nome che è stato spostato (l'@ex:ide-renamed). Secondo, quasi ogni file di Mathlib inizia con una docstring che dice di cosa tratta il file, le sue definizioni principali e i suoi teoremi principali. Leggi questa parte per prima quando entri in una nuova area della libreria.

Il sorgente stesso è nel tuo progetto, nella cartella `.lake/packages/mathlib`. I lemmi vicini a un lemma sono spesso quello che ti serve dopo. Per esempio, un lemma su `≤` ha spesso un gemello per `<` poche righe più avanti.

## La chat Zulip

La comunità Lean discute in una chat di nome Zulip, all'indirizzo `leanprover.zulipchat.com`. Puoi leggerla senza un account. Per scrivere, crei un account, e la comunità ti chiede di usare il tuo nome reale. Il canale «new members» è il posto per una prima domanda. Le persone lì non si aspettano che tu sappia molto di Lean. Prima di chiedere, cerca nella chat: molte domande hanno già una risposta lì.

Una domanda riceve una buona risposta rapidamente se ha un esempio minimo funzionante. Il sito web della comunità lo definisce come un frammento di codice che puoi copiare in un file Lean vuoto, e che mostra il problema [@leancommunity2026]. Contiene tutti gli import, tutte le definizioni che gli servono, e nient'altro.

::: example ex:ide-mwe (Un esempio minimo funzionante)
Lavori su un file di 300 righe su successioni. Alla riga 280, la tattica `rw [h2]` fallisce. Il tuo primo tentativo di fare una domanda è il file intero con le parole «rw non funziona». Nessuno può eseguire quella domanda senza il tuo progetto, e nessuno può vedere il fallimento in 300 righe.

Quindi riduci il file. Tieni `import Mathlib`. Tieni solo il teorema che fallisce, e metti `sorry` al posto di ogni parte della sua dimostrazione che non riguarda il fallimento. Rendi gli oggetti più semplici mentre l'errore resta: una successione diventa un numero, un'ipotesi lunga diventa breve. Dopo alcuni tagli, hai il file qui sotto, che mostra lo stesso errore nell'editor web.

```text
import Mathlib

example (a b : ℕ) (h : a = b) (h2 : b = 3) : a = 3 := by
  rw [h2]
```

Sotto il codice, scrivi il messaggio di errore e quello che ti aspettavi. Per esempio: «Mi aspettavo che `rw [h2]` mettesse `3` al posto di `b`.» Spesso trovi la risposta mentre tagli, come qui: l'obiettivo non ha `b`. Se non è così, ora la domanda è una di quelle a cui chiunque può rispondere.
:::

::: check chk:ide-help
1. La documentazione mostra un lemma il cui nome è sconosciuto nel tuo progetto. Da' due motivi possibili.
2. Quale comando ti dice che cosa fa la tattica `linarith`?
3. Il tuo esempio minimo funzionante usa una definizione del tuo progetto. Che cosa devi fare con essa prima di pubblicare l'esempio?
:::
