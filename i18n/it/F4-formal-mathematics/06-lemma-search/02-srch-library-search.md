---
title: exact?, apply? e rw?
source: content/F4-formal-mathematics/06-lemma-search/02-srch-library-search.md
source_hash: "4fec6d65"
translator: agent
reviewed_by: ""
---

Quando un tentativo non riesce, lascia che Lean cerchi. Le tattiche `exact?`, `apply?` e `rw?` provano le dichiarazioni della libreria, una dopo l'altra, sull'obiettivo. Questa sezione dice che cosa cercano, che cosa stampano e quanto costano.

## Che cosa stampa exact?

Scrivi `exact?` al posto di un passo di una dimostrazione. Ecco quattro obiettivi. I primi tre danno queste risposte sul server di questo libro.

```lean
example (a b c : ℝ) (h : a ≤ b) : a + c ≤ b + c := by exact?
example (p : ℕ) (hp : p.Prime) (h2 : p ≠ 2) : Odd p := by exact?
example (x : ℝ) (hx : 0 < x) (h1 : x ≠ 1) : Real.log x < x - 1 := by exact?
```

```text
Try this:
  [apply] exact add_le_add_left h c
Try this:
  [apply] exact Nat.Prime.odd_of_ne_two hp h2
Try this:
  [apply] exact Real.log_lt_sub_one_of_pos hx h1
```

Il quarto obiettivo dà una risposta e un avviso:

```text
example (n : ℕ) (h : 2 ≤ n) : n < 2 ^ n := by exact?
```

```text
Try this:
  [apply] exact Nat.lt_two_pow_self
warning: Variable name `h` is not explicitly referenced.
```

La @fig:srch-exact-output mostra la prima risposta così come la mostra l'editor. Ogni risposta è una riga della dimostrazione. Cliccala, oppure copiala, al posto di `exact?`. L'ultima risposta non usa l'ipotesi `h`: la ricerca ha trovato un lemma più forte, $n < 2^n$ per ogni $n$, e il verificatore delle variabili non usate avvisa allora che `h` non serve.

::: figure fig:srch-exact-output {fig=f4-srch-exact-output width=0.9}
L'editor e l'infoview dopo `exact?`. L'obiettivo è nell'infoview sotto il cursore. Il messaggio `Try this:` è seguito dalla riga della dimostrazione che la ricerca ha trovato, e un clic su `[apply]` mette questa riga nel file al posto di `exact?`.
:::

::: definition def:srch-library-search (Ricerca nella libreria) {lean="none: a procedure of the elaborator, not a declaration"}
Una **ricerca nella libreria** per un obiettivo $G$ con le ipotesi $\Gamma$ prova ogni dichiarazione $c$ disponibile con un tipo della forma $\forall x_1 \ldots x_n, C$. Sostituisce le variabili $x_i$ con delle incognite e cerca di unificare $C$ con $G$. Quando questo riesce, cerca di chiudere ogni ipotesi rimasta di $c$ a partire da $\Gamma$. La tattica `exact?` riesce quando una dichiarazione le chiude tutte, e `apply?` elenca le dichiarazioni la cui conclusione si unifica con $G$.
:::

## Come funziona la ricerca

Provare uno a uno tutti i 270 000 teoremi di Mathlib, con un'unificazione completa ogni volta, richiederebbe ore. La ricerca nel codice sorgente di Lean [@lean2026librarysearch] lo fa in tre passi.

1. **L'indice.** Alla prima chiamata in un processo, la ricerca legge la conclusione di ogni dichiarazione importata e la mette in un albero indicizzato dai simboli di testa della conclusione, un albero di discriminazione. Un lemma con un `↔` entra tre volte: una volta così com'è, e una volta per ogni direzione. I nomi deprecati vengono esclusi.
2. **I candidati.** I simboli di testa dell'obiettivo selezionano dall'albero le dichiarazioni la cui conclusione può corrispondere. Per `a + c ≤ b + c` questi sono i lemmi con una conclusione della forma `_ + _ ≤ _ + _`, `_ ≤ _`, e ancora qualche altro. Sono centinaia, non centinaia di migliaia.
3. **La dimostrazione.** Per ogni candidato, la ricerca unifica la conclusione con l'obiettivo, come nella @fig:srch-unify. I nuovi obiettivi sono le ipotesi del lemma. La ricerca li chiude dal contesto, applicando di nuovo i lemmi fino a una profondità di 6. Prova anche l'obiettivo con i due membri scambiati.

::: figure fig:srch-unify {fig=f4-srch-unify width=1.0}
La conclusione di `add_le_add_left` unificata con l'obiettivo `a + c ≤ b + c`. Le incognite `?b`, `?c` e `?a` del lemma prendono i valori `a`, `b` e `c` dell'obiettivo. L'ipotesi del lemma diventa il nuovo obiettivo `a ≤ b`, che l'ipotesi `h` chiude.
:::

I passi spiegano che cosa `exact?` può fare e che cosa non può fare. Trova un lemma la cui conclusione è l'obiettivo a meno dei valori delle incognite. Non combina due lemmi di pari importanza, non riscrive l'obiettivo e non lo suddivide. Perciò non riesce su un obiettivo che richiede due passi:

```text
example (a b : ℕ) (h : a < b) : a ^ 2 + 1 < b ^ 2 + 1 := by exact?
```

```text
error: `exact?` could not close the goal. Try `apply?` to see partial suggestions.
```

Con `exact? using h`, la ricerca tiene solo le risposte che usano `h`. Questo è utile quando un lemma più forte chiude l'obiettivo in un modo che non ti interessa.

## apply? e rw?

La tattica `apply?` stampa i candidati del passo 3 che si unificano con l'obiettivo, anche quando le loro ipotesi restano aperte. Sull'obiettivo di sopra ha stampato 388 suggerimenti sul server. I primi due erano questi:

```text
Try this:
  [apply] refine Nat.add_lt_add ?_ ?_
  -- Remaining subgoals:
  -- ⊢ a ^ 2 < b ^ 2
  -- ⊢ 1 < 1
Try this:
  [apply] refine Nat.add_lt_add_right ?_ 1
  -- Remaining subgoals:
  -- ⊢ a ^ 2 < b ^ 2
```

Il primo suggerimento lascia l'obiettivo `1 < 1`, che è falso. La ricerca non controlla se i nuovi obiettivi si possono dimostrare. Leggi gli obiettivi rimasti di ogni suggerimento e prendine uno i cui obiettivi sono veri e più facili. Il secondo è buono, e `Nat.pow_lt_pow_left h two_ne_zero` chiude allora `a ^ 2 < b ^ 2`.

La tattica `rw?` cerca un'equazione o un `↔` il cui membro sinistro o destro compare nell'obiettivo, e stampa le riscritture con l'obiettivo dopo ciascuna.

```lean
example (a b : ℕ) : a * (b + 1) = a * b + a := by rw?
```

```text
Try this:
  [apply] rw [Nat.mul_add_one]
  -- no goals
```

Ma `rw?` prova ogni sottotermine dell'obiettivo, anche uno piccolo come il numero `1`. Sull'obiettivo `Real.log (1 + x) = Real.log (x + 1)` le prime risposte sono state `rw [Real.ext_cauchy_iff]`, che trasforma entrambi i membri in successioni di Cauchy, e `rw [MonCat.one_of]`, che riscrive l'`1` con una costante della teoria delle categorie. Il passo che ti serve, `rw [add_comm]`, è più corto di tutti e due. Una ricerca prova tutti i nomi. Non sa quale sia quello naturale.

## Perché la risposta è sicura

La ricerca funziona come un programma esterno al kernel, e usa delle euristiche e un limite di tempo. Questo non rende la dimostrazione meno sicura.

::: proposition prop:srch-exact-question (Una ricerca non aggiunge fiducia) {lean="none: a statement about the tactic, not about a mathematical object"}
Se `exact?` chiude un obiettivo, il termine di dimostrazione che costruisce è un termine del tipo dell'obiettivo, e il kernel lo controlla come controlla qualsiasi altro termine. Una risposta sbagliata della ricerca viene rifiutata dal kernel.
:::

::: proof
La ricerca costruisce un termine $c\,t_1 \ldots t_n$ da una dichiarazione $c$ e dei termini $t_i$ per i suoi argomenti, e poi lo assegna all'obiettivo, come fa la tattica `exact`. Alla fine della dichiarazione, il kernel controlla l'intero termine rispetto al tipo dichiarato (la @def:tac-proof-kernel). La ricerca è un programma che propone un termine. Non può cambiare il controllo del termine.
:::

Perciò un errore nella ricerca può solo farla fallire o rallentarla. Per questo la riga stampata è la cosa giusta da tenere: è una dimostrazione che non dipende affatto dalla ricerca.

## Quanto costa una ricerca

Il primo `exact?` in un processo costruisce l'indice del passo 1, e il suo tempo cresce con il numero di dichiarazioni importate. La @fig:srch-cost dà il tempo sul server per l'obiettivo `a + c ≤ b + c` su `ℕ`, con import di sei dimensioni.

::: figure fig:srch-cost {fig=f4-srch-cost width=0.85}
Il tempo per controllare un file sul server, in funzione del numero di moduli che importa. Punti vuoti: il file con l'import soltanto. Punti pieni: lo stesso file con un `exact?` su `a + c ≤ b + c`. Ogni punto è il più veloce di due esecuzioni.
:::

Con `import Mathlib.Order.Basic`, 1509 moduli, la ricerca ha aggiunto 5 secondi a un file che ne richiedeva 6. Con `import Mathlib`, 11 125 moduli, ne ha aggiunti 73 a 25. Il server eseguiva altri lavori nello stesso momento, così due esecuzioni dello stesso file possono differire di un fattore due, ma la tendenza è chiara. Una ricerca successiva nello stesso file usa l'albero della prima. Nelle nostre esecuzioni ha richiesto tra 0,08 e 2,6 secondi (l'@exr:srch-time-imports).

Tieni `exact?` fuori da un file finito. La riga che stampa non costa nulla da controllare, e non cambia quando la libreria cresce.

::: check chk:srch-library-search
1. Perché `exact?` trova `Nat.lt_two_pow_self` per l'obiettivo `n < 2 ^ n` con l'ipotesi `2 ≤ n`?
2. `apply?` suggerisce un lemma che lascia l'obiettivo `1 < 1`. Che cosa ti dice questo su ciò che `apply?` controlla?
3. Un amico dice che `exact?` usa delle euristiche, quindi le sue dimostrazioni sono meno affidabili. Rispondi con la @prop:srch-exact-question.
:::
