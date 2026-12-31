---
title: Partizioni di insieme, partizioni di interi e numeri di Stirling
source: content/D1-discrete-mathematics/08-partitions-stirling/index.md
source_hash: "2d62687d"
translator: agent
reviewed_by: ""
---

Quattro amici, 1, 2, 3 e 4, vanno in un ristorante e si siedono ai tavoli. Conta solo chi si siede con chi, non a quale tavolo, e ogni tavolo occupato ha almeno uno di loro. In quanti modi possono sedersi? Tutti e quattro possono condividere un tavolo, oppure possono sedersi in due gruppi, come 13 e 24, oppure come 1 e 234. La figura elenca tutti i 15 modi, ordinati per numero di gruppi: sono 1, 7, 6 e 1.

::: figure fig:ptn-set-partitions {fig=d1-set-partitions width=0.95}
Le 15 partizioni di $\{1, 2, 3, 4\}$. In ogni quadrato i punti sono 1 (in alto a sinistra), 2 (in alto a destra), 3 (in basso a destra) e 4 (in basso a sinistra). I punti in un blocco sono uniti, e un blocco di tre o quattro punti è ombreggiato. La riga $k$ contiene le partizioni in $k$ blocchi: sono 1, 7, 6 e 1.
:::

Ogni modo di sedersi è una partizione dell'insieme $\{1, 2, 3, 4\}$ in blocchi, come in F1, Capitolo 6. Il numero di partizioni di un insieme di $n$ elementi in $k$ blocchi è il numero di Stirling $S(n, k)$, che il Capitolo 5 ha trovato con il principio di inclusione-esclusione e il Capitolo 7 con una serie. Questo capitolo conta direttamente queste partizioni. Una ricorrenza fornisce una tabella dei numeri con sole addizioni, e le somme delle righe sono i numeri di Bell. Una permutazione scompone un insieme in cicli, e il conteggio delle permutazioni per numero di cicli dà i numeri di Stirling di prima specie. Il capitolo poi conta le partizioni di un intero per numero di parti, e ribalta un diagramma di Ferrers. L'ultima sezione riempie le quattro caselle del metodo dei dodici modi del Capitolo 2 rimaste vuote.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare i numeri di Stirling $S(n, k)$ di seconda specie con la loro ricorrenza, e scrivere una potenza $x^n$ come somma di fattoriali decrescenti;
- calcolare i numeri di Bell con il triangolo di Bell e con una ricorrenza, e dimostrare entrambe le regole;
- scrivere una permutazione come prodotto di cicli, dimostrare che questa forma è unica, e contare le permutazioni per numero di cicli con i numeri di Stirling di prima specie;
- contare le partizioni di un intero in $k$ parti mediante una ricorrenza, e usare la coniugata di una partizione per mostrare che due conteggi sono uguali;
- risolvere ciascuno dei dodici problemi del metodo dei dodici modi;
- calcolare i numeri di Stirling e di Bell con interi grandi in Go.

## Prerequisiti

Ti servono le [[partition|partizioni]] di un insieme e le [[equivalence-relation|relazioni di equivalenza]] di F1, Capitolo 6 (@def:partition, @thm:equivalence-partition), e le dimostrazioni per induzione. Dal Capitolo 2 ti servono le [[permutation|permutazioni]] in notazione a una riga (@def:permutation), i [[falling-factorial|fattoriali decrescenti]] e il metodo dei dodici modi (@fig:twelvefold-way). Il Capitolo 5 ha trovato una formula per $S(n, k)$ (@prop:ie-stirling-formula), e il Capitolo 7 ha definito le [[integer-partition|partizioni di interi]] con i loro diagrammi di Ferrers (@def:integer-partition). Due esercizi usano le funzioni generatrici esponenziali o la serie di $e$ di N1; puoi saltarli.
