---
title: "Funzioni di Green e formula di Poisson"
source: content/N9-partial-differential-equations/04-green-poisson/index.md
source_hash: "c5f95633"
translator: agent
reviewed_by: ""
---

Una palla di raggio $1$ ha la metà superiore della superficie mantenuta a temperatura $1$ e la metà inferiore a temperatura $0$. Dopo molto tempo la temperatura interna diventa stazionaria. Per simmetria è $\frac12$ nel centro. Quanto è caldo il punto sull'asse a metà strada tra il centro e il polo caldo? È $0.8292$, e una formula di una sola riga dà questo numero. La @fig:pgn-hemisphere mostra tutta la palla.

::: figure fig:pgn-hemisphere {fig=n9-pgn-hemisphere width=0.55}
Una sezione della palla per l'asse, con la metà superiore della superficie a $1$ e la metà inferiore a $0$. Le curve uniscono punti di uguale temperatura. Sull'asse all'altezza $\frac12$ la temperatura è $0.8292$.
:::

Il Capitolo 3 ha mostrato che il problema di Dirichlet ha al più una soluzione. Non ha mostrato che ne esiste una. Questo capitolo trova soluzioni. Parte da una funzione, il potenziale di una carica puntiforme. Somme di cariche puntiformi risolvono $-\Delta u = f$ in tutto lo spazio. Una seconda carica esterna a una regione, disposta con cura, rende il potenziale nullo sul bordo. Per il semispazio e per la palla il suo posto è noto, e questo dà un integrale per la soluzione.

Per una regione generale non esiste una formula. Il metodo di Perron costruisce allora la soluzione come la più grande tra tutte le funzioni subarmoniche che stanno sotto i dati. Il risultato è sempre armonico, ma può non assumere i valori al bordo assegnati. L'ultima parte del capitolo stabilisce quando lo fa.

## Obiettivi

Dopo questo capitolo potrai:

- risolvere $-\Delta u = f$ in $\mathbb{R}^n$ con il potenziale newtoniano;
- scrivere una funzione in termini del suo laplaciano e dei suoi valori e della sua derivata normale sul bordo;
- trovare la funzione di Green di un semispazio, di un quarto di piano e di una palla con il metodo delle immagini;
- risolvere il problema di Dirichlet in una palla per ogni funzione continua sul bordo;
- confrontare i valori di una funzione armonica positiva con le costanti migliori;
- trasformare un problema all'esterno di una sfera in uno al suo interno;
- dimostrare che il problema di Dirichlet ha una soluzione su ogni regione limitata con punti di bordo regolari;
- dare una regione e dei dati per cui non esiste soluzione;
- calcolare una funzione di Green con cariche poste all'esterno della regione, con una stima dell'errore.

## Prerequisiti

Dal Capitolo 3 ti servono la proprietà del valor medio, il principio del massimo e il principio di Harnack (@thm:plp-mean-value, @thm:plp-strong-maximum, @cor:plp-harnack-principle). La @sec:pgn-perron richiede inoltre le funzioni subarmoniche e i loro sollevamenti (@def:plp-subharmonic, @prop:plp-lift). Da N6 ti servono le coordinate polari, la convergenza dominata e la derivata di un integrale rispetto a un parametro (@thm:cvar-polar, @thm:mct-dominated, @thm:mct-parameter-derivative). N4 contiene le funzioni di Green per le equazioni ordinarie (@thm:bvp-green). N5 contiene l'integrale di Poisson nel disco (@thm:harm-dirichlet-disc). Servono come esempi, e nessuna dimostrazione dipende da loro.

$U$ è un insieme non vuoto e aperto in $\mathbb{R}^n$ con $n \ge 2$, $\partial U$ è il suo bordo e $\nu$ è il versore normale esterno. $\omega_n$ è il volume della palla unitaria, quindi la sfera unitaria ha area $n\omega_n$. $M_u(x, r)$ è la media di $u$ sulla sfera $\partial B(x, r)$ (@def:plp-spherical-mean). Le funzioni sono reali.
