---
title: "Teoremi della convergenza monotona e dominata"
source: content/N6-measure/06-convergence-theorems/index.md
source_hash: "9046ab56"
translator: agent
reviewed_by: ""
---

Il Capitolo 5 ha costruito l'integrale. Questo capitolo si chiede quando l'integrale di un limite è il limite degli integrali. Guarda tre successioni di funzioni su $[0, \infty)$, disegnate nella @fig:mct-opening. Il gradino $\mathbf{1}_{[n, n + 1]}$ scivola verso destra. Il picco $n \mathbf{1}_{(0, 1/n)}$ diventa più alto e più sottile. L'altopiano $\frac1n \mathbf{1}_{[0, n]}$ diventa più largo e più basso. In ogni punto ogni successione tende a $0$, ma ogni funzione ha integrale $1$. Quindi nel limite tutta la massa va perduta.

::: figure fig:mct-opening {fig=n6-mct-opening width=0.95}
Tre modi di perdere massa, ciascuno disegnato per $n = 1, 2, 4$. A sinistra: i gradini che scivolano $\mathbf{1}_{[n, n + 1]}$. Al centro: i picchi $n \mathbf{1}_{(0, 1/n)}$. A destra: gli altopiani che si allargano $\frac1n \mathbf{1}_{[0, n]}$. Ogni funzione ha area $1$, e ogni successione tende a $0$ in ogni punto.
:::

I teoremi di questo capitolo dicono quando questo non può accadere. Se le funzioni crescono, non si perde massa (@sec:mct-monotone). Per funzioni $f_n \ge 0$, la massa può solo perdersi, mai guadagnarsi (@sec:mct-fatou). Se tutte le funzioni stanno sotto una funzione integrabile, non si perde massa (@sec:mct-dominated). Questi tre teoremi ci permettono di derivare sotto il segno di integrale (@sec:mct-parameter), di sostituire la funzione dominante con una condizione più debole su uno spazio di misura finita (@sec:mct-uniform-integrability) e di integrare serie termine a termine (@sec:mct-series). L'ultima sezione li usa per i valori attesi di P1 (@sec:mct-link-p1).

## Obiettivi

Dopo questo capitolo potrai:

- dire quale dei tre modi di perdere massa ciascun teorema esclude, e trovare l'inviluppo più piccolo di una successione;
- dimostrare il teorema della convergenza monotona, il lemma di Fatou e il teorema della convergenza dominata, e usarli con condizioni che valgono quasi ovunque;
- integrare una serie di funzioni termine a termine, e costruire una misura da una densità;
- derivare un integrale rispetto a un parametro, con una funzione dominante per la derivata;
- verificare se una famiglia di funzioni è uniformemente integrabile, e usare il teorema di convergenza di Vitali;
- dimostrare il primo lemma di Borel-Cantelli integrando una somma di indicatrici.

## Prerequisiti

Dal Capitolo 2 servono le misure (@def:salg-measure). Dal Capitolo 4 servono le funzioni misurabili, i loro limiti e le loro scale (@def:mfn-measurable, @thm:mfn-limits, @thm:mfn-simple-approx). Dal Capitolo 5 servono l'integrale di una funzione $f \ge 0$, il suo lemma principale e la sua additività (@def:lint-nonnegative, @thm:lint-simple-increasing, @thm:lint-additive). Servono le funzioni integrabili (@def:lint-integrable, @def:lint-integral) e il fatto che un insieme di misura nulla non cambia un integrale e che una funzione integrabile è finita quasi ovunque (@prop:lint-zero-ae, @prop:lint-finite-ae). Si usano anche la @prop:lint-markov, il @thm:lint-absolute-continuity, la @prop:lint-counting, il @thm:lint-improper e la @prop:lint-sinc. Da N1 servono la funzione gamma (@def:gamma-function) e il teorema di Lagrange (@thm:mean-value).
