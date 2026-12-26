---
title: 'Operatori compatti e alternativa di Fredholm'
source: content/N7-functional-analysis/09-compact-fredholm/index.md
source_hash: "516e3fd5"
translator: agent
reviewed_by: ""
---

N3 ha risolto l'equazione integrale
$$ f(x) - \lambda \int_0^1 x y \, f(y) \, dy = 1 \qquad (0 \le x \le 1) $$
nell'@ex:cmap-fredholm. Per ogni $\lambda \ne 3$ ha una e una sola soluzione continua, $f(x) = 1 + 3 \lambda x / (2 (3 - \lambda))$. La serie di Neumann la trova solo per $|\lambda| < 3$. La @fig:fred-opening mostra il valore $f(1)$ al variare di $\lambda$. Ha un polo in $\lambda = 3$ ed è finito in tutti gli altri punti. Per $\lambda = 3$ l'equazione non ha soluzione.

::: figure fig:fred-opening {fig=n7-fred-opening width=0.95}
Il valore $f(1) = 1 + 3 \lambda / (2 (3 - \lambda))$ della soluzione al variare di $\lambda$. La striscia in ombra è l'intervallo $|\lambda| < 3$, dove la serie di Neumann converge. La soluzione esiste da tutte e due le parti, e solo il punto $\lambda = 3$ è escluso.
:::

Un sistema quadrato di equazioni lineari si comporta allo stesso modo. O ha una e una sola soluzione per ogni termine noto, oppure il sistema omogeneo ha una soluzione non nulla. Fredholm dimostrò nel 1903 che le equazioni integrali con nucleo continuo seguono questa regola. Riesz ne trovò la ragione nel 1918: l'operatore integrale è compatto. Questo capitolo dimostra la regola per ogni operatore compatto su uno spazio di Banach, descrive lo spettro di un operatore compatto e conta il difetto di un'equazione tramite l'indice di un operatore di Fredholm. La compattezza dà anche punti fissi di applicazioni non lineari, per il teorema di Schauder.

## Obiettivi

Dopo questo capitolo potrai:

- risolvere equazioni integrali con nucleo di rango finito, e stabilire per quali $\lambda$ hanno soluzione;
- stabilire se un operatore è compatto, con approssimazioni di rango finito, successioni o convergenza debole;
- dimostrare che un operatore compatto ha aggiunto compatto;
- dimostrare la teoria di Riesz di $z - T$ per $T$ compatto e $z \ne 0$, e l'alternativa di Fredholm;
- determinare lo spettro di un operatore compatto, e calcolarlo numericamente per un operatore integrale;
- calcolare l'indice di un operatore di Fredholm, e usare la sua stabilità sotto perturbazioni compatte;
- dimostrare il teorema del punto fisso di Schauder, e risolvere con esso equazioni integrali e differenziali non lineari.

## Prerequisiti

Da N3 ti servono gli operatori compatti (@def:asc-compact-operator, @thm:asc-integral-operator, @prop:asc-compact-limit) e il teorema di Arzelà-Ascoli (@thm:asc-arzela-ascoli). Ti servono anche il lemma di Riesz (@thm:nsp-riesz-lemma, @cor:nsp-compact-ball) e il teorema del punto fisso di Brouwer (@thm:cmap-brouwer). Da questo libro ti servono gli operatori $V$, $K$, $S$, $S^*$ e $M$ del Capitolo 3, e gli annullatori e i complementari dei Capitoli 4 e 5 (@prop:hahn-distance, @prop:hahn-finite-complemented, @thm:omap-bounded-inverse). Ti serve anche la convergenza debole del Capitolo 7, e gli aggiunti e lo spettro del Capitolo 8 (@def:sptr-banach-adjoint, @def:sptr-spectrum).

Il campo scalare $\mathbb{K}$ è $\mathbb{R}$ o $\mathbb{C}$. Nella Sezione 9.6 gli scalari sono complessi, come nel Capitolo 8. Per gli scalari complessi, i risultati del Capitolo 4 che usiamo valgono per il @thm:hahn-complex. In questo capitolo $X$ e $Y$ sono spazi di Banach, $T$ è un operatore compatto e $T'$ è il suo aggiunto. La lettera $A$ indica l'operatore con nucleo $x y$, e $K$ è l'operatore della corda, con nucleo $\min(x, y) - x y$.
