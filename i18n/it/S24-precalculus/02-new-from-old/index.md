---
title: "Nuove funzioni dalle vecchie: somme, prodotti, quozienti e composizioni"
source: content/S24-precalculus/02-new-from-old/index.md
source_hash: "88f65690"
translator: agent
reviewed_by: ""
---

Disegna la retta $y = x$ e l'onda $y = \sin x$ sugli stessi assi. Ora somma le due altezze in ogni punto; poi, invece, moltiplicale. Il grafico di $y = x + \sin x$ sale come la retta e le oscilla attorno. Il grafico di $y = x \sin x$ oscilla tra le rette $y = x$ e $y = -x$, e le sue oscillazioni crescono man mano che $x$ si allontana da 0. Riesci a prevedere un grafico del genere a partire dai due grafici di partenza, prima di calcolare un solo valore?

::: figure fig:nfo-opening {fig=s24-nfo-opening width=0.95}
A sinistra: la somma $y = x + \sin x$ (linea piena) oscilla attorno alla retta $y = x$ (tratteggiata) e resta compresa tra $y = x - 1$ e $y = x + 1$. A destra: il prodotto $y = x \sin x$ (linea piena) oscilla tra le rette $y = x$ e $y = -x$ (tratteggiate) e le tocca dove $\sin x = \pm 1$.
:::

La @fig:nfo-opening mostra entrambe le risposte. La maggior parte delle funzioni che incontri nelle scienze è costruita con le dodici funzioni del Capitolo 1 in pochi modi: le sommiamo, le moltiplichiamo, le dividiamo o ne mettiamo una dentro l'altra. In questo capitolo si legge il grafico della nuova funzione a partire dai grafici delle sue parti e si trovano i valori per cui la nuova funzione è definita.

::: note {for=teachers}
La @sec:nfo-sums-products somma e moltiplica funzioni e legge il risultato dai grafici delle parti, con l'onda smorzata come esempio principale. La @sec:nfo-quotients divide funzioni: asintoti verticali, buchi, segni e il quoziente $\frac{\sin x}{x}$ vicino a 0, stretto tra $\cos x$ e 1. La @sec:nfo-compositions mette una funzione dentro l'altra, scompone una formula in una catena di passi semplici e mostra che l'ordine conta. La @sec:nfo-transformations riassume $a f(b(x - c)) + d$ in un'unica regola e confronta $|f(x)|$ con $f(|x|)$. La @sec:nfo-domain-hunt trova il dominio di una funzione composta risolvendo una condizione per ogni parte. Gli errori tipici sono leggere $f(g(x))$ come un prodotto, traslare $f(2x - 6)$ di 6 invece che di 3 e semplificare prima una formula perdendo un punto del dominio, come in $\ln (x^2) = 2 \ln x$. Chiedete agli studenti di disegnare le parti prima del tutto.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. disegnare la somma e il prodotto di due funzioni a partire dai loro grafici;
2. dire dove un quoziente ha un asintoto verticale, un buco o uno zero, e determinarne il segno su ogni intervallo;
3. spiegare perché $\frac{\sin x}{x}$ tende a 1 quando $x$ tende a 0;
4. scrivere una formula come $e^{-x^2}$ o $\sqrt{1 - x^2}$ come catena di funzioni semplici;
5. disegnare $y = a f(b(x - c)) + d$ a partire dal grafico di $f$;
6. trovare il dominio di una funzione costruita con radici, logaritmi e frazioni.

## Che cosa ti serve

Da S17 ti servono il [[function-value|valore di una funzione]], il [[natural-domain|dominio naturale]], la [[function-composition|composizione]], le [[vertical-shift|traslazioni verticali]] e le [[vertical-stretch|dilatazioni verticali]] di un grafico, le funzioni [[even-function|pari]] e [[odd-function|dispari]], gli [[vertical-asymptote|asintoti verticali]] e i [[hole-of-graph|buchi]] di una [[rational-function|funzione razionale]], e i [[sign-chart|diagrammi dei segni]]. Da S19 ti servono la [[unit-circle|circonferenza goniometrica]], i [[radian|radianti]] e i grafici del seno e del coseno. Dal Capitolo 1 ti servono i grafici delle dodici funzioni fondamentali.
