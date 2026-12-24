---
title: Quali frazioni possono essere radici?
source: content/S17-functions-and-graphs/09-rational-roots/index.md
source_hash: "9da1e6f8"
translator: agent
reviewed_by: ""
---

Risolvi l'equazione
$$ 2x^3 + 3x^2 - 8x + 3 = 0. $$
Il teorema di Ruffini del Capitolo 8 ci dice che cosa fare dopo aver trovato una radice: dividere per $x - a$ e continuare con un polinomio di secondo grado. Ma dove si trova la prima radice? Non possiamo provare ogni numero. In questo capitolo dimostriamo che una frazione $\frac{p}{q}$ ridotta ai minimi termini può essere una radice solo se $p$ divide il termine noto 3 e $q$ divide il coefficiente direttore 2. Quindi le uniche frazioni da provare sono $\pm 1$, $\pm 3$, $\pm \frac{1}{2}$ e $\pm \frac{3}{2}$. Con otto prove troviamo le tre radici $-3$, $\frac{1}{2}$ e 1, come nella @fig:rrt-opening.

::: figure fig:rrt-opening {fig=s17-rrt-opening width=0.8}
Il grafico di $y = 2x^3 + 3x^2 - 8x + 3$. Solo otto frazioni possono essere radici e sono segnate sull'asse $x$. Il grafico attraversa l'asse in tre di loro, $-3$, $\frac{1}{2}$ e 1, segnate con un punto pieno.
:::

Lo stesso criterio ci dice anche quando non esiste alcuna radice razionale. Allora le radici sono irrazionali e otteniamo un nuovo modo per dimostrare che numeri come $\sqrt{2}$, $\sqrt[3]{5}$ e $\sqrt{2} + \sqrt{3}$ sono irrazionali. Alla fine del capitolo consideriamo equazioni cubiche le cui radici non sono razionali. Per queste, una formula del Cinquecento esprime una radice con radici cubiche e radici quadrate.

::: note {for=teachers}
Il capitolo ha un risultato principale, il teorema delle radici razionali (@thm:rrt-rational-root). La Sezione 1 dimostra il caso delle radici intere e la Sezione 2 dimostra il teorema completo a partire da un lemma sui numeri coprimi (@lem:rrt-coprime). La Sezione 3 trasforma il teorema in una ricerca con il teorema di Ruffini e la regola di Ruffini. La Sezione 4 usa il teorema per dimostrare l'irrazionalità (@thm:rrt-roots). La Sezione 5 è un'anticipazione: deriva la formula di Cardano per una cubica ridotta (@thm:rrt-cardano) e mostra quando non lascia vedere una radice razionale. Gli errori tipici sono dimenticare i candidati negativi (@pit:rrt-negative), prendere un candidato per una radice (@pit:rrt-candidates-not-roots) e interrompere la ricerca dopo una sola radice (@pit:rrt-repeated).
:::

## Obiettivi

Dopo questo capitolo saprai:

1. elencare gli interi e le frazioni che possono essere radici di un polinomio a coefficienti interi;
2. enunciare e dimostrare il teorema delle radici razionali e spiegare perché un polinomio monico a coefficienti interi non ha radici frazionarie che non siano intere;
3. trovare tutte le radici razionali di un polinomio e scomporlo con il teorema di Ruffini e la regola di Ruffini;
4. dimostrare che un numero come $\sqrt[m]{n}$ o $\sqrt{2} + \sqrt{3}$ è irrazionale, tramite un polinomio che lo ha come radice;
5. trasformare un'equazione cubica in una cubica ridotta e risolvere alcune cubiche ridotte con la formula di Cardano.

## Che cosa ti serve

Ti servono le [[root-of-polynomial|radici]] di un polinomio e il teorema di Ruffini del Capitolo 8 (@thm:rft-factor), con la regola di Ruffini del Capitolo 7 (@thm:pdiv-synthetic) e i polinomi [[monic-polynomial|monici]]. Da S10 ti servono la divisibilità, i numeri coprimi e la proprietà di un primo che divide un prodotto (@prop:prm-euclid). Ti servono i numeri razionali e irrazionali e la riduzione di una frazione ai minimi termini (@prop:gcl-simplest). F1 dimostra che $\sqrt{2}$ è irrazionale (@thm:no-rational-square-two); in questo capitolo ritrovi quel fatto con un metodo generale.
