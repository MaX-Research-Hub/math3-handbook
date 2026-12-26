---
title: Il teorema di Baire e le funzioni non derivabili in nessun punto
source: content/N3-real-analysis/09-baire/index.md
source_hash: "2e8750d0"
translator: agent
reviewed_by: ""
---

Nel 1872 Weierstrass presentò all'Accademia di Berlino una funzione continua senza derivata in nessun punto. La @fig:baire-opening mostra la sua funzione vicino al suo valore massimo, in tre finestre, ciascuna larga un terzo e alta la metà della precedente. Funzioni di questo tipo sembravano strane all'epoca. Questo capitolo mostra che sono la regola. Nello spazio completo $C[0, 1]$, le funzioni con una derivata in qualche punto formano un insieme piccolo.

::: figure fig:baire-opening {fig=n3-baire-opening width=1}
La funzione di Weierstrass $W(x) = \sum_{k \ge 0} 2^{-k} \cos(3^k \pi x)$ vicino al suo valore massimo $W(0) = 2$. (a) La finestra $|x| \le \tfrac13$. (b) Il rettangolo tratteggiato di (a), largo un terzo e alto la metà. (c) Il rettangolo tratteggiato di (b). Poiché $W(x) = \cos \pi x + \tfrac12 W(3x)$, ogni finestra contiene una copia più piccola della precedente, e il grafico ha angoli a ogni scala.
:::

La parola «piccolo» ha bisogno di un significato. Un insieme è raro quando ogni palla contiene una palla più piccola che non lo incontra, ed è magro quando è un'unione numerabile di insiemi rari. Il teorema di Baire dice che uno spazio metrico completo non vuoto non è magro: un'intersezione numerabile di aperti densi è denso. La dimostrazione usa le palle chiuse incapsulate del Capitolo 3.

Il teorema ha molte applicazioni, e il capitolo ne dà le prime. Uno spazio completo non vuoto senza punti isolati è non numerabile. I razionali non sono un'intersezione numerabile di aperti, quindi nessuna funzione è continua esattamente nei razionali. La dimostrazione di Weierstrass per la sua funzione, e un ragionamento di Banach con i denti di sega per la funzione tipica, mostrano che le funzioni non derivabili in nessun punto esistono e sono dense. Un limite puntuale di funzioni continue, come una derivata, è continuo nella maggior parte dei punti. L'ultima sezione dimostra il principio di limitatezza uniforme di Banach e Steinhaus e lo usa per trovare una funzione continua la cui serie di Fourier diverge in un punto.

## Obiettivi

Dopo questo capitolo saprai:

- decidere se un insieme è raro, magro o residuale, e scrivere insiemi come insiemi $G_\delta$ o $F_\sigma$;
- dimostrare il teorema di Baire con palle incapsulate, e usare le sue forme con aperti densi e con ricoprimenti chiusi;
- dimostrare che uno spazio completo non vuoto senza punti isolati è non numerabile, e che i razionali non sono un insieme $G_\delta$;
- dimostrare che i punti di continuità di una funzione formano un insieme $G_\delta$, e che un limite puntuale di funzioni continue è continuo su un insieme residuale;
- dimostrare che la funzione di Weierstrass non ha derivata, e che le funzioni non derivabili in nessun punto formano un insieme residuale di $C[0, 1]$;
- calcolare i rapporti incrementali delle funzioni di Weierstrass e di Takagi a molte scale con un programma;
- dimostrare il principio di limitatezza uniforme e usarlo per le serie di Fourier.

## Prerequisiti

Dal Capitolo 2 servono l'interno, la chiusura, gli insiemi densi e i punti isolati (@def:mtop-interior, @def:mtop-closure, @def:mtop-dense, @def:mtop-isolated-point). Dai Capitoli 3 e 4 servono il teorema dell'intersezione di Cantor, la completezza di $C[a, b]$ e l'insieme di Cantor (@thm:cmpl-cantor-intersection, @cor:cmpl-continuous-functions, @def:cpt-cantor-set). Dal Capitolo 7 servono gli spazi di Banach e le applicazioni lineari limitate (@def:nsp-banach-space, @def:nsp-bounded-operator). Da N1 servono le funzioni di Thomae e di Takagi, il criterio di Weierstrass e il teorema di approssimazione di Weierstrass (@prop:cont-thomae, @thm:fs-takagi-nowhere, @thm:weierstrass-m-test, @thm:weierstrass-approximation).
