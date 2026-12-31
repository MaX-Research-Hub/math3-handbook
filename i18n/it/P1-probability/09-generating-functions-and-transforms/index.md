---
title: Funzioni generatrici e trasformate
source: content/P1-probability/09-generating-functions-and-transforms/index.md
source_hash: "e01668ad"
translator: agent
reviewed_by: ""
---

Nel 1873 Francis Galton fece una domanda sui cognomi [@watson1875]. Un uomo ha un numero casuale di figli maschi, e ogni figlio trasmette il nome. I figli a loro volta hanno figli, con la stessa legge e in modo indipendente gli uni dagli altri. Qual è la probabilità che il nome si estingua? La @fig:gf-branching-tree mostra cinque generazioni di una famiglia di questo tipo. Alcune linee si interrompono dopo una o due generazioni, e il nome sopravvive solo se almeno una linea continua per sempre.

::: figure fig:gf-branching-tree {fig=p1-branching-tree width=1}
Un albero genealogico di un processo di ramificazione con legge $p_0 = \frac14$, $p_1 = \frac14$, $p_2 = \frac12$ per il numero di figli maschi. Ogni punto rappresenta un uomo, e gli archi collegano un uomo ai suoi figli. Le generazioni $Z_0, Z_1, \ldots, Z_5$ hanno dimensioni 1, 2, 3, 3, 4 e 6. Le linee che si interrompono sono grigie; le linee che raggiungono la generazione 5 sono in colore.
:::

La dimensione di una generazione è una somma di un numero casuale di termini casuali, e la sua legge è difficile da scrivere. Henry William Watson trovò uno strumento migliore. Mise la legge del numero di figli in una sola funzione, $G(s) = p_0 + p_1 s + p_2 s^2 + \cdots$. Allora la legge della generazione $n$ è contenuta nell'$n$-esima iterata $G(G(\cdots G(s)))$, e la probabilità di estinzione è un punto fisso di $G$. Questo capitolo dimostra tutti e due i fatti e dà la risposta completa. Il nome si estingue con probabilità 1 esattamente quando un uomo ha in media al più un figlio maschio, tranne nel caso in cui ogni uomo abbia esattamente un figlio maschio.

Una funzione di questo tipo si chiama funzione generatrice. Trasforma una legge in una serie di potenze, somme di variabili indipendenti in prodotti e momenti in derivate. Per variabili a valori in $\{0, 1, 2, \ldots\}$ usiamo la funzione generatrice delle probabilità $\mathbb{E}[s^X]$. Per variabili reali qualsiasi usiamo la funzione generatrice dei momenti $\mathbb{E}[e^{tX}]$. Quando è finita in un intorno di 0, determina la legge, e questo dà le dimostrazioni più brevi che le somme di variabili normali indipendenti sono normali e che le somme di variabili di Poisson indipendenti sono di Poisson.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare le funzioni generatrici delle probabilità delle leggi discrete classiche, e ricavarne probabilità, media e varianza;
- determinare la legge di una somma di variabili indipendenti, e di una somma con un numero casuale di termini, con prodotti e composizioni di funzioni generatrici;
- definire un processo di ramificazione e determinarne la probabilità di estinzione come il più piccolo punto fisso di una funzione generatrice;
- calcolare funzioni generatrici dei momenti e ricavarne i momenti dalle derivate in 0;
- usare l'unicità della funzione generatrice dei momenti per identificare la legge di una somma, e riconoscere le leggi per cui la funzione generatrice dei momenti è infinita.

## Prerequisiti

Dal Capitolo 1 serve la continuità della probabilità (il @thm:continuity-of-probability). Dai Capitoli 3 e 4 servono le funzioni di massa, le densità, il valore atteso, i momenti e la varianza (la @def:pmf, la @def:density, la @def:expectation-general, la @def:moment, la @prop:variance-formula). Dal Capitolo 5 servono le leggi discrete classiche (la @sec:dl-table). Dal Capitolo 6 servono le leggi esponenziale, normale e gamma, e dal Capitolo 7 servono le variabili aleatorie indipendenti e il valore atteso di un prodotto (la @def:independent-random-variables, il @thm:expectation-product-independent). Dal Capitolo 8 serve l'identità di Wald (il @thm:wald-identity). Da N1 servono le serie di potenze, il loro raggio di convergenza e le loro derivate (la @def:power-series, la @def:radius-of-convergence, il @thm:power-series-differentiable), il prodotto di serie di potenze (la @prop:ps-product), il teorema dei valori intermedi (il @thm:intermediate-value) e il teorema del valore medio (il @thm:mean-value).
