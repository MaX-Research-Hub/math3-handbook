---
title: "I teoremi di incompletezza di Gödel"
source: content/F5-computability/09-incompleteness-theorems/index.md
source_hash: "1d32c2ad"
translator: agent
reviewed_by: ""
---

F2 ha dimostrato i teoremi di incompletezza mediante il lemma diagonale, un enunciato che parla di sé stesso. In questo capitolo li dimostriamo di nuovo a partire dal problema dell'arresto. L'insieme dell'arresto $K$ è ricorsivamente enumerabile e non decidibile. Un insieme ricorsivamente enumerabile è definito da una formula $\Sigma_1$, e $\mathsf{Q}$ dimostra ogni enunciato $\Sigma_1$ vero. Quindi una teoria coerente con assiomi ricorsivamente enumerabili che decidesse ogni enunciato deciderebbe anche $K$. La @fig:ginc-opening mette le due strade a confronto.

::: figure fig:ginc-opening {fig=f5-ginc-opening width=1.0}
Due strade verso l'incompletezza. F2 passa per la funzione $\beta$, la rappresentabilità e il lemma diagonale fino a un enunciato che dice «io non sono dimostrabile». Questo capitolo passa per la definizione $\Sigma_1$ degli insiemi ricorsivamente enumerabili e per la completezza $\Sigma_1$ fino agli insiemi inseparabili del Capitolo 8. Entrambi terminano con la forma di Rosser del primo teorema.
:::

Gli stessi strumenti dimostrano il teorema di rappresentabilità enunciato in F2 e mostrano che l'aritmetica, gli interi e i razionali hanno teorie indecidibili. Forniscono inoltre il teorema di Löb sulla dimostrabilità e il teorema di Tennenbaum, secondo cui nessun modello non standard di $\mathsf{PA}$ è calcolabile.

Il pacchetto Go `examples/F5/arith` trasforma un programma a registri nella formula $\Sigma_1$ del suo grafo, costruisce e verifica un testimone a partire da un'esecuzione, cerca testimoni di piccoli enunciati $\Sigma_1$ ed esegue la corsa di Rosser.

## Obiettivi

Dopo questo capitolo saprai:

- definire le formule $\Sigma_1$ e dimostrare che $\mathsf{Q}$ dimostra ogni enunciato $\Sigma_1$ vero;
- scrivere l'esecuzione di un programma a registri come formula $\Sigma_1$ e dimostrare che gli insiemi ricorsivamente enumerabili sono esattamente gli insiemi $\Sigma_1$;
- dimostrare che ogni funzione calcolabile è rappresentabile in $\mathsf{Q}$;
- derivare il primo teorema di incompletezza nella forma di Rosser dagli insiemi ricorsivamente inseparabili e mostrare che le verità aritmetiche non sono ricorsivamente enumerabili;
- mostrare che $\mathsf{Q}$ è essenzialmente indecidibile ed estendere l'indecidibilità ad altre teorie per mezzo di interpretazioni;
- derivare il teorema di Löb e il secondo teorema dalle condizioni di derivabilità;
- dimostrare che nessun modello non standard di $\mathsf{PA}$ ha un'addizione calcolabile.

## Prerequisiti

Da F2 servono le formule limitate (@def:pa-delta-zero, @prop:pa-delta-zero-absolute), $\mathsf{Q}$ e $\mathsf{PA}$ (@def:pa-robinson, @prop:pa-numerals), l'overspill (@thm:pa-overspill), la funzione $\beta$ di Gödel (@def:inc-beta, @thm:inc-beta), la rappresentabilità in $\mathsf{Q}$ (@def:inc-representable), il lemma diagonale (@thm:inc-diagonal), il predicato di dimostrabilità (@def:inc-provability-predicate) e le interpretazioni (@def:dfn-interpretation). Dal Capitolo 6 servono $K$ (@def:halt-halting-set) e il programma universale (@alg:halt-universal). Dal Capitolo 8 servono gli insiemi ricorsivamente enumerabili (@def:cenum-ce), il teorema del complementare (@thm:cenum-complement), le teorie (@thm:cenum-theories, @prop:cenum-complete-decidable) e gli insiemi inseparabili (@thm:cenum-inseparable).
