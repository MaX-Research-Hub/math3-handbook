---
title: "L'integrale di Lebesgue"
source: content/N6-measure/05-lebesgue-integral/index.md
source_hash: "dcb3df7b"
translator: agent
reviewed_by: ""
---

Una funzione semplice assume un numero finito di valori, ciascuno su un insieme misurabile. La sua area è facile da calcolare: ogni valore moltiplicato per la misura dell'insieme su cui la funzione lo assume. Nella @fig:lint-opening la funzione semplice assume quattro valori sotto il grafico di $f$, e ogni livello ha un proprio colore. Il livello più alto ha altezza $2$ e sta sopra un insieme di misura circa $0.56$, quindi aggiunge circa $1.11$ all'area. I quattro livelli insieme danno circa $3.76$, mentre l'area sotto $f$ è circa $4.44$. Il Capitolo 4 ha mostrato che le scale di questo tipo convergono a $f$. In questo capitolo le facciamo convergere e chiamiamo integrale di $f$ il limite delle loro aree.

::: figure fig:lint-opening {fig=n6-lint-opening width=0.9}
La funzione $f(x) = 1 + \sin(3x)/2 + x/4$ su $[0, 3]$ e la funzione semplice $\varphi = \frac12 \lfloor 2f \rfloor$ sotto il suo grafico. Ogni valore di $\varphi$ ha un proprio colore e il suo insieme è un'unione di intervalli. L'area sotto $\varphi$ è la somma dei quattro valori moltiplicati per le misure dei rispettivi insiemi, circa $0.5 \cdot 0.46 + 1 \cdot 1.11 + 1.5 \cdot 0.87 + 2 \cdot 0.56 \approx 3.76$.
:::

L'integrale di una funzione semplice è una somma finita e non dipende dal modo in cui scriviamo la funzione (@sec:lint-simple). L'integrale di una funzione misurabile $f \ge 0$ è l'estremo superiore degli integrali delle funzioni semplici sotto $f$, e ogni successione crescente di funzioni semplici che tende a $f$ lo raggiunge (@sec:lint-nonnegative). Rispetto alla misura di conteggio l'integrale è una somma, e rispetto a una massa puntuale è un valore (@sec:lint-examples). Una funzione di segno misto è la differenza tra la sua parte positiva e la sua parte negativa, ed è integrabile quando $\int |f| < \infty$ (@sec:lint-integrable). Il nuovo integrale coincide con l'integrale di Riemann di N1 e con l'integrale di N3, ed è più severo con gli integrali impropri (@sec:lint-riemann). Infine, l'integrale su un insieme si comporta bene rispetto a traslazioni e dilatazioni, e gli insiemi piccoli contribuiscono con una parte piccola (@sec:lint-functional). La sezione di collegamento mostra che il valore atteso di P1 è proprio questo integrale.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare l'integrale di una funzione semplice a partire da una qualunque delle sue forme;
- definire l'integrale di una funzione misurabile $f \ge 0$ e calcolarlo a partire da una successione crescente di funzioni semplici;
- scrivere somme di serie e somme pesate come integrali rispetto alla misura di conteggio e a masse puntuali;
- stabilire se una funzione è integrabile e usare la linearità, $|\int f| \le \int |f|$ e la disuguaglianza di Markov;
- dimostrare che una funzione integrabile secondo Riemann ha lo stesso integrale di Lebesgue, e distinguere gli integrali impropri assolutamente convergenti dagli altri;
- usare l'integrale su un insieme, il suo comportamento rispetto a traslazioni e dilatazioni e la sua continuità assoluta.

## Prerequisiti

Dal Capitolo 2 servono le misure e la loro continuità (@def:salg-measure, @thm:salg-continuity) e le misure di conteggio e di Dirac (@ex:salg-measure-examples). Dal Capitolo 3 servono la misura di Lebesgue (@def:omeas-lebesgue-measure) e il suo comportamento rispetto a traslazioni e dilatazioni (@prop:omeas-translate-line, @prop:omeas-dilation). Dal Capitolo 4 servono le funzioni misurabili (@def:mfn-measurable, @thm:mfn-operations), le funzioni semplici (@def:mfn-simple) e le loro scale a gradini (@thm:mfn-simple-approx), e le modifiche su un insieme di misura nulla (@prop:mfn-ae-change). Da N1 servono l'integrale di Riemann (@def:riemann-integral) e gli integrali impropri (@def:improper-integral). Da N3 serve il criterio di Lebesgue (@thm:leb-criterion).
