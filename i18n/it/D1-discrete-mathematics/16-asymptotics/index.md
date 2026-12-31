---
title: Asintotica e algoritmi
source: content/D1-discrete-mathematics/16-asymptotics/index.md
source_hash: "24cdf43e"
translator: agent
reviewed_by: ""
---

Sul server dove abbiamo provato i programmi di questo capitolo, l'ordinamento per fusione ha messo in ordine una lista di un milione di numeri casuali in meno di mezzo secondo. L'ordinamento per inserimento ha impiegato quasi sette minuti per la stessa lista. La differenza sta in come cresce il numero di passi con la lunghezza della lista: come $n \log_2 n$ per l'ordinamento per fusione e come $n^2$ per l'ordinamento per inserimento. Questo capitolo misura questo tipo di crescita. La @fig:growth-curves mostra le funzioni che si incontrano più spesso.

::: figure fig:growth-curves {fig=d1-growth-curves width=1.0}
Le funzioni $\log_2 n$, $n$, $n \log_2 n$, $n^2$ e $2^n$. (a) Scale lineari, per $n$ fino a 8; $2^n$ è ancora più piccola di $n^2$ per $n = 3$. (b) Scala verticale logaritmica, per $n$ fino a 40: ogni passo della scala moltiplica per 1000. Lì $2^n$ è una retta e lascia indietro tutte le altre.
:::

La prima sezione stabilisce che cosa è un passo di un algoritmo e definisce il tempo di esecuzione come il numero massimo di passi su input di una data dimensione. Le Sezioni 2 e 3 danno il linguaggio della crescita. La notazione $O$, $\Omega$ e $\Theta$ tiene conto della crescita di una funzione e ignora i fattori costanti. Poi confrontiamo logaritmi, potenze, esponenziali e fattoriali e stimiamo i numeri armonici del Capitolo 15.

Le ultime quattro sezioni applicano questo linguaggio agli algoritmi. La Sezione 4 dimostra che l'ordinamento per inserimento e l'ordinamento per fusione sono corretti e conta i loro confronti. La Sezione 5 risolve le ricorrenze del divide et impera, come annunciato nel Capitolo 6, con il teorema master in una forma semplice. La Sezione 6 trova i cammini minimi in un grafo con pesi con l'algoritmo di Dijkstra. La Sezione 7 dimostra che nessun metodo di ordinamento che si limita a confrontare gli elementi può battere l'ordinamento per fusione di più di un fattore costante, e introduce le classi P e NP.

## Obiettivi

Dopo questo capitolo potrai:

- contare i passi di un algoritmo semplice nel caso peggiore e dimostrare che l'algoritmo è corretto con un invariante di ciclo;
- dimostrare enunciati con $O$, $\Omega$ e $\Theta$ a partire dalle definizioni, con costanti esplicite, e con le regole per somme e prodotti;
- ordinare le funzioni più comuni secondo la loro crescita e stimare i numeri armonici con i logaritmi;
- dimostrare che l'ordinamento per inserimento e l'ordinamento per fusione sono corretti e trovare il loro numero di confronti;
- risolvere le ricorrenze del divide et impera con il teorema master;
- eseguire l'algoritmo di Dijkstra e dimostrarne la correttezza;
- dimostrare la stima dal basso $\log_2 n!$ per l'ordinamento per confronti, e dire che cosa sono P e NP.

## Prerequisiti

Da F1 ti servono le [[function|funzioni]], le [[sequence|successioni]], l'[[proof-by-induction|induzione]] e l'[[strong-induction|induzione forte]] (@thm:strong-induction). Dai capitoli precedenti ti servono le [[permutation|permutazioni]] (Capitolo 2), il teorema binomiale (@prop:bin-expansion), la ricorrenza dell'ordinamento per fusione del Capitolo 6 (@ex:rec-merge). Ti servono anche i [[graph-path|cammini]] e le [[graph-distance|distanze]] nei grafi e la visita in ampiezza (@def:graph-distance, @alg:bfs), gli [[rooted-tree|alberi con radice]] e gli alberi binari (@prop:tree-binary-height), le [[indicator-variable|variabili indicatrici]] con la linearità del valore atteso (@thm:linearity-expectation-finite). La Sezione 3 usa il logaritmo naturale e un fatto sui limiti dell'analisi; il testo contrassegna questi punti.
