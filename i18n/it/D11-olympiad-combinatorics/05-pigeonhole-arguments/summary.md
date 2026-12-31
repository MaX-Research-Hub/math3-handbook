---
title: Riepilogo
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/summary.md
source_hash: "13692a62"
translator: agent
reviewed_by: ""
---

- Un ragionamento basato sul principio dei cassetti richiede tre scelte: gli oggetti, i cassetti e un conteggio che mostri che gli oggetti superano i cassetti. Dieci numeri di due cifre hanno $1023$ sottoinsiemi non vuoti, ma le loro somme assumono al massimo 936 valori, quindi due sottoinsiemi hanno la stessa somma, e togliendo la parte comune li si rende disgiunti (@prop:php-equal-sums).
- Un numero è almeno la media. Scrivi la quantità che vuoi rendere grande come uno tra più numeri, e calcola la loro somma totale, spesso contando in due modi. Su una scacchiera numerata da 1 a 64, due vicini differiscono di almeno 5 (@ex:php-board). Nell'IMO 2001, Problema 3, una tabella con un problema comune per ogni ragazza e ogni ragazzo ha 441 caselle, e i conteggi delle sue righe e delle sue colonne richiederebbero 462 (@prop:php-common-problem).
- Interi disposti lungo una circonferenza con somma 1 hanno esattamente un punto di partenza da cui tutte le somme parziali sono positive: il punto dopo la minima somma parziale (@lem:php-cycle).
- Un'area è un cassetto che contiene un continuo di punti. Una regione limitata con area maggiore di 1 contiene due punti la cui differenza è un punto a coordinate intere (@thm:php-blichfeldt). Una regione convessa limitata, simmetrica rispetto all'origine, con area maggiore di 4 contiene un punto a coordinate intere diverso dall'origine (@thm:php-minkowski).
- Tra $2n - 1$ interi qualsiasi, ce ne sono $n$ la cui somma è divisibile per $n$, e $2n - 2$ interi non bastano (@thm:php-egz). Il teorema per $m$ e $n$ lo dà per $mn$, quindi i primi sono il caso difficile.
- Vettori di esponenti modulo 2 sono cassetti per quadrati. Due usi del principio dei cassetti con 512 cassetti trovano quattro numeri il cui prodotto è una quarta potenza (@prop:php-fourth-power).
- Colora l'arco $\{i, j\}$ di un grafo completo con il colore di $\lvert i - j \rvert$. Un triangolo di un colore dà $x + y = z$ in un colore. Ogni passo della stima per $R_r(3)$ è un uso del principio dei cassetti, e una società di sei paesi con 1978 membri non può evitare un membro come quello del problema (@prop:php-society).
- Ogni insieme di $\binom{k + l - 4}{k - 2} + 1$ punti in posizione generale contiene una $k$-coppa o un $l$-cappuccio (@thm:php-cups-caps). Quindi abbastanza punti, a tre a tre non allineati contengono i vertici di un $n$-gono convesso (@cor:php-convex-polygon), e cinque punti contengono un quadrilatero convesso (@prop:php-klein).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $R_r(3)$ | il più piccolo $n$ tale che ogni colorazione degli archi di $K_n$ con $r$ colori ha un triangolo con tre archi dello stesso colore | @sec:php-schur |
