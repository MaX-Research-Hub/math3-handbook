---
title: "Dove va una successione? Limiti di successioni"
source: content/S24-precalculus/08-sequence-limits/index.md
source_hash: "6963a7bc"
translator: agent
reviewed_by: ""
---

Imposta la calcolatrice in radianti, scrivi 1 e premi il tasto coseno più volte. Il display mostra 0.5403, poi 0.8576, 0.6543, 0.7935, 0.7014, 0.7640, 0.7221, 0.7504, e così via. I numeri saltano su e giù, ma i salti si fanno sempre più piccoli. Dopo circa cinquanta pressioni il display mostra 0.739085133 e resta lì. Succede da qualunque numero si parta? Esiste un numero finale, e come potremmo conoscerlo, dato che non possiamo mai premere il tasto un numero infinito di volte?

::: figure fig:sql-opening {fig=s24-sql-opening width=0.9}
I numeri $x_0 = 1$ e $x_{n+1} = \cos x_n$ per $n = 0, 1, \dots, 24$. Saltano attorno alla linea tratteggiata all'altezza $0.739\ldots$, l'unico numero con $\cos x = x$, e gli si avvicinano.
:::

La @fig:sql-opening mostra i primi 25 numeri come punti. Con altri tasti il gioco ha un finale diverso. Premendo il tasto della radice quadrata partendo da 100 si ottengono 10, 3.162, 1.778, 1.334, e i numeri si avvicinano a 1. Premendo il tasto del quadrato partendo da 1.1 si ottengono 1.21, 1.4641, 2.1436, 4.5950, 21.114, e ben presto il display segnala un errore. In S20 abbiamo incontrato le successioni e abbiamo visto che le somme parziali di alcune serie si stabilizzano vicino a un numero. Questo capitolo pone la domanda generale: dove va una successione quando i suoi termini proseguono all'infinito? Diamo un significato preciso alla risposta, il limite, e impariamo regole per calcolare limiti senza tabelle. Con esse rispondiamo alla domanda della calcolatrice e vediamo perché il numero $e$ di S18 e il numero $\pi$ sono limiti.

::: note {for=teachers}
La @sec:sql-tables esamina le successioni come punti, le regole ricorsive con i loro diagrammi a ragnatela e il metodo di Erone per le radici quadrate. La @sec:sql-tends definisce il limite con una tolleranza $\varepsilon$ e un indice $N$, come nella somma di una serie di S20, e dimostra che un limite è unico e che una successione convergente è limitata. La @sec:sql-rules dimostra le regole per somme, prodotti e quozienti e il teorema del confronto. La @sec:sql-growth definisce l'espressione «tende a infinito», ordina per velocità le successioni $\log_2 n$, $n^k$, $b^n$, $n!$ e $n^n$ e dimostra che una successione crescente e limitata superiormente ha un limite. La dimostrazione dà per acquisita la completezza dei numeri reali, come fece in S18. La @sec:sql-e tratta $e$ e $\pi$ come limiti e dimostra che $e$ è irrazionale. Gli errori tipici sono credere che «avvicinarsi» significhi «avere il limite», applicare le regole quando un limite non esiste e fidarsi di una tabella dei primi termini. Date tempo alla definizione: è bene che gli studenti giochino con $\varepsilon$ e $N$ usando dei numeri, prima di incontrare le lettere. Una calcolatrice o un foglio di calcolo è utile in tutto il capitolo.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. leggere una successione da una formula, da una regola ricorsiva o da un diagramma a punti, e disegnare il diagramma a ragnatela di una regola ricorsiva;
2. enunciare la definizione di limite di una successione e, data una tolleranza, trovare un indice a partire dal quale tutti i termini la rispettano;
3. calcolare limiti di somme, prodotti, quozienti ed espressioni razionali in $n$ con le regole, e usare il teorema del confronto quando una successione è compresa tra altre due;
4. stabilire se una successione tende a infinito, e confrontare le velocità di $\log_2 n$, $n^k$, $b^n$, $n!$ e $n^n$;
5. usare il teorema sulle successioni crescenti e limitate, e spiegare perché $\left(1 + \frac1n\right)^n$ tende a $e$, perché $n\sin\frac{\pi}{n}$ tende a $\pi$ e perché $e$ è irrazionale.

## Che cosa ti serve

Da S12 ti serve la [[square-root|radice quadrata]]. Da S18 ti servono l'[[compound-interest|interesse composto]], il [[number-e|numero $e$]] con le sue due successioni $\left(1 + \frac1n\right)^n$ e $\left(1 + \frac1n\right)^{n+1}$ e la sua serie (@thm:enum-series), il [[logarithm|logaritmo]], la disuguaglianza di Bernoulli (@prop:dbl-bernoulli) e la completezza dei numeri reali (@rem:rexp-complete). Da S19 ti servono i [[radian|radianti]]. Da S20 ti servono le [[number-sequence|successioni]], le [[recursive-rule|regole ricorsive]], l'[[mathematical-induction|induzione]], le [[geometric-sequence|successioni geometriche]] con il @thm:gsq-size, e la [[sum-of-infinite-series|somma di una serie]] della @def:inf-sum. Da questo libro ti servono le disequazioni con il valore assoluto della @sec:ieq-absolute, la disuguaglianza triangolare (@thm:ieq-triangle) e la stima di $\frac{\sin x}{x}$ del @thm:nfo-sinc.
