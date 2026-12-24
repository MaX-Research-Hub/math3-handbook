---
title: "Il principio del domino: dimostrazione per induzione"
source: content/S20-sequences-and-series/08-proof-by-induction/index.md
source_hash: "694b55ac"
translator: agent
reviewed_by: ""
---

Metti in piedi su un tavolo una lunga fila di domino, abbastanza vicini perché ognuno, cadendo, colpisca il successivo. Spingi il primo. Cadono tutti i domino, anche in una fila che non finisce mai? Non serve guardare ogni singolo domino. Bastano due fatti: il primo domino cade e ogni domino che cade rovescia quello dopo.

::: figure fig:dmn-opening {fig=s20-dmn-opening width=1}
Una fila di domino. Una spinta avvia il primo. Ogni domino che cade colpisce il successivo, così la caduta percorre tutta la fila.
:::

Nei capitoli precedenti abbiamo trovato molte formule a partire da una tabella: la somma dei numeri dispari, la somma di una serie geometrica, i termini di una regola. Una tabella verifica pochi casi, mentre una formula afferma qualcosa su tutti i numeri interi. Questo capitolo presenta un metodo che li verifica tutti in due passi, come i domino nella @fig:dmn-opening. Il metodo è la dimostrazione per induzione.

::: note {for=teachers}
La @sec:dmn-patterns mostra schemi che valgono per 40 casi o per 5 casi e poi falliscono, così gli studenti sentono il bisogno di una dimostrazione. La @sec:dmn-principle enuncia il principio, dà un nome al passo base, al passo induttivo e all'ipotesi induttiva, e dà una forma fissa per la dimostrazione scritta. La @sec:dmn-sums dimostra formule di somma e una formula per una regola ricorsiva. La @sec:dmn-divisibility dimostra fatti di divisibilità e disuguaglianze, alcuni a partire da un numero diverso da 1. La @sec:dmn-pitfalls mostra dimostrazioni errate e dà una forma più forte del principio. Gli errori tipici sono un passo induttivo che usa l'enunciato per $n + 1$ prima di dimostrarlo e un passo base dimenticato. Chiedi agli studenti di scrivere «Supponiamo» e «Dobbiamo dimostrare» su due righe separate in ogni passo.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. spiegare perché una tabella di casi non dimostra un enunciato su tutti i numeri interi;
2. enunciare il principio di induzione e dire quali sono i suoi due passi;
3. dimostrare formule di somma, fatti di divisibilità e disuguaglianze per induzione;
4. avviare un'induzione da un numero diverso da 1 quando l'enunciato lo richiede;
5. trovare l'errore in una dimostrazione per induzione sbagliata.

## Che cosa ti serve

Da S11 ti serve un [[counterexample|controesempio]], e da S16 l'abitudine a dimostrazioni in cui ogni riga ha una giustificazione, come in una dimostrazione a due colonne. Dal Capitolo 3 ti serve la somma $1 + 2 + \dots + n = \frac{n(n + 1)}{2}$ del @thm:gau-sum, e dal Capitolo 5 la somma di una serie geometrica del @thm:gsm-sum. Dal Capitolo 6 ti serve la [[sigma-notation|notazione di sommatoria]], e dal Capitolo 7 la [[fibonacci-sequence|successione di Fibonacci]] e la sua [[recursive-rule|regola ricorsiva]]. Da S10 ti serve la [[factorization-into-primes|scomposizione in primi]] di un numero intero.
