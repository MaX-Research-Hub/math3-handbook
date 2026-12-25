---
title: Tentativo e verifica
source: content/F4-formal-mathematics/06-lemma-search/01-srch-guess.md
source_hash: "5afd3af5"
translator: agent
reviewed_by: ""
---

La ricerca più veloce è un buon tentativo. Le convenzioni di denominazione della Sezione 5.5 fanno un nome a partire da un enunciato, così puoi scrivere un nome, chiedere a Lean se esiste e correggerlo in base alla risposta. Ogni test costa un secondo.

## Un tentativo, sbagliato e poi giusto

Supponi che una dimostrazione richieda la disuguaglianza $\ln x \le x - 1$ per $x > 0$, che è la parte 4 della @prop:log-rules. In Lean il logaritmo è `Real.log`, quindi il lemma sta nel namespace `Real`. La conclusione è `Real.log x ≤ x - 1` e le sue parole sono `log`, `le`, `sub` e `one`. Quindi il primo tentativo è `Real.log_le_sub_one`.

```text
#check Real.log_le_sub_one
```

```text
error: Unknown constant `Real.log_le_sub_one`
```

Il tentativo ha omesso l'ipotesi $0 < x$. In Lean, `Real.log x` ha un valore per ogni numero reale $x$: è $\ln |x|$ per $x \ne 0$ e $0$ per $x = 0$. Per $x = -1$ il membro sinistro è $0$ e quello destro è $-2$, quindi la disuguaglianza è falsa senza l'ipotesi. Secondo le convenzioni, il nome del lemma finisce allora con `_of_pos`.

```lean
#check Real.log_le_sub_one_of_pos
#check @Real.log_le_sub_one_of_pos
```

```text
Real.log_le_sub_one_of_pos {x : ℝ} (hx : 0 < x) : Real.log x ≤ x - 1
@Real.log_le_sub_one_of_pos : ∀ {x : ℝ}, 0 < x → Real.log x ≤ x - 1
```

La prima forma stampa l'enunciato con i nomi delle ipotesi. La seconda, con `@`, stampa il tipo della costante con tutti i suoi argomenti, anche l'argomento implicito `x` tra graffe. Ti serve la seconda forma quando vuoi dare a mano gli argomenti impliciti, come in `Real.log_le_sub_one_of_pos (x := 3) three_pos`.

## I nomi vengono in famiglie

Quando un nome esiste, spesso esistono anche i suoi vicini, con una parola cambiata. La disuguaglianza stretta $\ln x < x - 1$ vale per $x > 0$ e $x \ne 1$, e il nome segue la regola: `lt` al posto di `le`, e un'ipotesi in più.

```lean
#check Real.log_lt_sub_one_of_pos
```

```text
Real.log_lt_sub_one_of_pos {x : ℝ} (hx1 : 0 < x) (hx2 : x ≠ 1) : Real.log x < x - 1
```

Le ipotesi vengono nell'ordine dell'enunciato, quindi il nome si legge `_of_pos` e si ferma lì: la seconda ipotesi $x \ne 1$ non compare nel nome. Molti nomi omettono le ipotesi che sono chiare dal contesto, come dice la Sezione 5.5. Quindi un tentativo che fallisce può essere giusto tranne per la sua coda. Prova il nome senza la parte finale `_of_` e con essa.

## L'editor aiuta

L'editor offre altri tre modi di verificare, ognuno più veloce di una riga `#check`.

- **Completamento automatico.** Scrivi l'inizio di un nome, per esempio `Real.log_le`, e l'editor mostra un elenco dei nomi che contengono quelle lettere, ciascuno con il suo tipo. Usa le frecce su e giù per leggere l'elenco. L'elenco deriva dalle importazioni del file, quindi mostra esattamente i nomi che puoi usare.
- **Il suggerimento al passaggio.** Metti il mouse su un nome nel file. Una casella mostra il suo tipo e la sua docstring, il commento che gli autori di Mathlib hanno scritto sopra.
- **Vai alla definizione.** Premi F12 su un nome, oppure cliccalo tenendo premuto Ctrl. L'editor apre il file di Mathlib che lo dichiara, alla riga della dichiarazione. I lemmi accanto sono spesso quelli che ti servono dopo.

Il terzo controllo ti dice anche il modulo. La funzione `F4.moduleOf` della Sezione 5.2 dà la stessa risposta nel file: `Mathlib.Analysis.SpecialFunctions.Log.Basic`. Il file `Mathlib/Analysis/SpecialFunctions/Log/Basic.lean` contiene i fatti di base sul logaritmo. Leggerlo una volta dall'inizio alla fine è un buon investimento se lavori con i logaritmi.

## Quando smettere di tentare

Tenta due o tre volte, non di più. Un quarto tentativo è più lento di `exact?`, che prova tutti i nomi della libreria. Inoltre controlla che cosa dice un tentativo, non solo che esista: il tipo delle variabili, le ipotesi e il verso della disuguaglianza. Leggi l'enunciato ogni volta.

::: check chk:srch-guess
1. Tenta il nome del lemma $e^{\ln x} = x$ per $x > 0$ e verificalo con `#check`.
2. Dai a mano l'argomento implicito di `Real.log_le_sub_one_of_pos` per dimostrare $\ln 3 \le 2$, con `(x := 3)`.
3. Un tentativo dà `Unknown constant`. Indica due modifiche al tentativo che provi subito dopo.
:::
