---
title: Gli interi e la divisione
source: content/F1-proofs/08-integers/index.md
source_hash: "aae9163b"
translator: agent
reviewed_by: ""
---

Dividi 23 caramelle tra 5 bambini, dando a ciascuno lo stesso numero. Ogni bambino riceve 4 caramelle e ne avanzano 3. L'hai imparato a scuola come «23 diviso 5 fa 4 resto 3» e lo hai scritto come $23 = 4 \cdot 5 + 3$. Il resto 3 è minore di 5, perché con 5 caramelle in più ogni bambino potrebbe riceverne un'altra. Questo piccolo fatto, la divisione con resto, è lo strumento di questo capitolo. Con questo strumento troviamo il più grande numero che divide due numeri dati, risolviamo equazioni come $3x + 5y = 1$ negli interi e scriviamo numeri in base 2 o in qualsiasi altra base. La @fig:division-line mostra la divisione con resto sulla retta dei numeri.

::: figure fig:division-line {fig=f1-division-line width=0.85}
Divisione per 5 con resto. Gli archi sono passi di 5 da 0 al più grande multiplo di 5 minore o uguale ad $a$. Il pezzo spesso da quel multiplo a $a$ è il resto $r$, con $0 \leq r < 5$. (a) $a = 23$. (b) $a = -7$: il resto è 3, non $-2$.
:::

Hai usato la divisione con resto nel Capitolo 3 e nel Capitolo 6 come un fatto di scuola. Qui la dimostriamo. Una dimostrazione ha bisogno di un punto di partenza, così il capitolo inizia con un elenco delle regole degli interi che il libro dà per note. Da queste regole e dal principio del buon ordinamento del Capitolo 7 dimostriamo tutto il resto: l'algoritmo della divisione, l'algoritmo di Euclide per il massimo comun divisore, l'identità di Bézout e la rappresentazione dei numeri in una base. Due algoritmi di questo capitolo hanno più di duemila anni e sono tuttora in uso in ogni computer che controlla una pagina web sicura.

## Obiettivi

Dopo questo capitolo saprai:

- enunciare le regole dell'aritmetica e dell'ordine degli interi e dimostrarne semplici conseguenze;
- dimostrare fatti sulla divisibilità a partire dalla definizione;
- enunciare e dimostrare l'algoritmo della divisione, con un resto che non è mai negativo;
- calcolare il massimo comun divisore di due interi con l'algoritmo di Euclide e spiegare perché l'algoritmo si ferma e dà la risposta giusta;
- trovare interi $x$ e $y$ con $ax + by = \gcd(a, b)$ con l'algoritmo esteso, e stabilire quando $ax + by = c$ ha soluzioni intere;
- calcolare minimi comuni multipli e usare $\gcd(a, b) \operatorname{lcm}(a, b) = ab$;
- scrivere un numero naturale in qualsiasi base $b \geq 2$ e dimostrare che le sue cifre sono uniche.

## Prerequisiti

Ti servono la logica e i metodi di dimostrazione dei Capitoli da 1 a 3, e il significato di «$a$ divide $b$» usato nel Capitolo 3. Dal Capitolo 6 ti servono gli insiemi parzialmente ordinati e i loro diagrammi di Hasse (@def:hasse-diagram), per una figura e alcuni esercizi. Dal Capitolo 7 ti servono le dimostrazioni per induzione (@thm:induction), l'induzione forte (@thm:strong-induction), il principio del buon ordinamento (@thm:well-ordering) e i numeri di Fibonacci (@def:fibonacci).
