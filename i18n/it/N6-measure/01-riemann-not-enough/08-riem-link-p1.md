---
title: "Collegamento: la probabilità richiede le stesse condizioni"
source: content/N6-measure/01-riemann-not-enough/08-riem-link-p1.md
source_hash: "e81d2e7e"
translator: agent
reviewed_by: ""
---

Questa sezione confronta il capitolo con il Capitolo 1 di P1 ed elenca i risultati di P1 che questo volume dimostra. I capitoli successivi non dipendono da essa.

## La probabilità richiede le stesse condizioni {#sec:riem-probability link=P1}

P1 ha incontrato l'ostacolo della @sec:riem-vitali con una ruota della fortuna equa su $[0, 1)$. La @sec:ps-vitali mostra con un [[vitali-set|insieme di Vitali]] (@def:ps-vitali-set) che nessuna probabilità su tutti i sottoinsiemi di $[0, 1)$ possiede queste proprietà (@thm:no-uniform-all-subsets). La dimostrazione è quella del @thm:riem-vitali sulla circonferenza della @fig:riem-vitali-circle, con massa totale $1$ al posto dei limiti $1$ e $3$.

P1 ha tratto la stessa conclusione della @sec:riem-plan: la [[uniform-probability|probabilità uniforme]] è definita solo sugli insiemi di Borel, e il @thm:uniform-interval-exists afferma che lì esiste ed è unica. P1 ha preso in prestito questo risultato e diversi altri; ciascuno è dimostrato nella sezione di collegamento del capitolo che ha gli strumenti necessari.

1. Il Capitolo 3 dimostra il @thm:uniform-interval-exists: la misura di Lebesgue sugli insiemi di Borel di $[0, 1]$ è la probabilità uniforme.
2. Il Capitolo 2 dimostra che una funzione di ripartizione determina una probabilità su $\mathbb{R}$ (@thm:rv-uniqueness) e una funzione di ripartizione congiunta determina la legge congiunta (@thm:jd-joint-cdf-determines), oltre all'affermazione sui raggruppamenti di P1, Capitolo 7.
3. Il Capitolo 7 costruisce il lancio infinito di monete (@thm:cp-coin-tossing) e successioni indipendenti con leggi assegnate qualsiasi, e dimostra la formula della coda $\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > x) \, dx$, la formula a strati dell'@eq:riem-layer-cake per una probabilità.
4. I Capitoli 5 e 6 dimostrano il @thm:exp-general-agrees e la convergenza monotona per i valori attesi.
5. Il Capitolo 9 dimostra il @thm:conditional-expectation-exists mediante il teorema di Radon-Nikodym.
6. I Capitoli 7 e 8 dimostrano la legge forte dei grandi numeri (@thm:strong-law).

Una probabilità è una misura di massa totale $1$, per cui le sezioni di collegamento si limitano a tradurre: un evento è un insieme misurabile, una variabile casuale una funzione misurabile, un valore atteso un integrale.

::: check chk:riem-probability
1. Perché la dimostrazione per la circonferenza richiede solo il limite $1$, mentre la dimostrazione del @thm:riem-vitali sulla retta richiede entrambi, $1$ e $3$?
2. Scrivi la formula della coda per una variabile casuale $X$ che assume i valori $1$, $2$ e $3$ con probabilità $\frac13$ ciascuno, e verificala.
:::
