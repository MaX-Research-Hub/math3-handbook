---
title: "L'equazione delle onde: le formule di d'Alembert, Kirchhoff e Poisson"
source: content/N9-partial-differential-equations/06-wave-equation/index.md
source_hash: "07d57278"
translator: agent
reviewed_by: ""
---

Tira una corda di chitarra in un punto e lasciala andare. Quale forma ha la corda un istante dopo? Molti disegnano un arco liscio che oscilla su e giù. La risposta è nella @fig:pwv-opening: la corda è fatta di tratti retti a ogni istante, e un nuovo tratto retto cresce tra due punti angolosi che si allontanano.

::: figure fig:pwv-opening {fig=n9-pwv-opening width=0.9}
Una corda su $[0, 1]$ con estremi fissi e velocità d'onda $c = 1$. Per $t = 0$ viene sollevata all'altezza $1$ in $x = \frac14$ e parte da ferma. Le altezze sono disegnate in modo esagerato, e la linea tratteggiata è la forma per $t = 0$. Le forme ai quattro istanti vengono dalla @prop:pwv-reflection.
:::

Questo capitolo risolve l'[[wave-equation|equazione delle onde]] $u_{tt} = c^2 \Delta u$ con formule. Su una retta la soluzione è la somma di due onde che corrono a sinistra e a destra. In $\mathbb{R}^3$ le medie di $u$ su sfere, moltiplicate per il raggio, soddisfano l'equazione della corda, e questo dà il valore di $u$ in ogni punto. La formula per $\mathbb{R}^2$ viene da quella per $\mathbb{R}^3$.

Due fatti non hanno un analogo per il calore. I segnali hanno una velocità finita: il valore in $(x, t)$ dipende solo dai dati a distanza al più $ct$ da $x$. E le onde in tre dimensioni passano e lasciano dietro di sé il silenzio. Batti le mani, e una persona lontana sente un suono breve. In un mondo a due dimensioni il suono non avrebbe fine.

## Obiettivi

Dopo questo capitolo potrai:

- risolvere l'equazione delle onde su una retta, su una semiretta e su un intervallo;
- determinare i dati da cui dipende il valore in un punto, e i punti che una perturbazione può raggiungere;
- ridurre l'equazione delle onde in $\mathbb{R}^3$ all'equazione della corda con medie sferiche;
- risolvere l'equazione delle onde in $\mathbb{R}^3$ e in $\mathbb{R}^2$ per dati regolari, e dimostrare che la soluzione è unica;
- spiegare perché un suono in $\mathbb{R}^3$ ha una fine netta e un'onda in $\mathbb{R}^2$ ha una coda;
- mostrare come un'onda può crescere in un fuoco, e dimostrare che decade come $\frac1t$ in $\mathbb{R}^3$;
- aggiungere una sorgente all'equazione;
- calcolare onde con lo schema leapfrog, e dire quando è stabile.

## Prerequisiti

Dai Capitoli 1 e 2 ti servono l'equazione della corda (@eq:pcl-wave) e l'equazione di trasporto (@prop:pfo-source). Dal Capitolo 3 ti servono le medie sferiche (@def:plp-spherical-mean, @lem:plp-mean-derivative), e dal Capitolo 5 il principio di Duhamel (@def:pht-duhamel). La sezione sullo schema leapfrog usa il numero di Courant (@def:pfo-upwind). Da N6 ti servono le coordinate polari, la convergenza dominata e gli integrali con un parametro (@thm:cvar-polar, @thm:mct-dominated, @thm:mct-parameter-continuity, @thm:mct-parameter-derivative), e da N8 l'identità di Parseval (@thm:ltwo-parseval-fejer).

$x$ è un punto di $\mathbb{R}^n$, $t$ è il tempo, e $\Delta$ e $\nabla$ agiscono solo su $x$. In questo capitolo $g$ è il valore iniziale e $h$ la velocità iniziale, quindi $u(x, 0) = g(x)$ e $u_t(x, 0) = h(x)$. N8 li indica con $f$ e $g$. La velocità delle onde è $c > 0$. «Di classe $C^2$ su $\mathbb{R}^n \times [0, \infty)$» significa che tutte le derivate di $u$ fino all'ordine $2$ esistono per $t > 0$ e si prolungano a funzioni continue per $t \ge 0$. $B(x, r)$ è la palla aperta, $\partial B(x, r)$ la sua sfera, e $M_u(x, r)$ la media di $u$ su questa sfera. Le funzioni sono reali.
