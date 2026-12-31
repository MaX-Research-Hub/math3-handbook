---
title: Frazioni continue
source: content/T1-elementary-number-theory/07-continued-fractions/index.md
source_hash: "2e466b81"
translator: agent
reviewed_by: ""
---

Taglia un rettangolo di 67 per 29 in quadrati, il più grandi possibile. Entrano due quadrati di lato 29, poi tre di lato 9 nella striscia che resta, poi quattro di lato 2, poi due di lato 1, come nella @fig:cfr-opening. I numeri 2, 3, 4, 2 sono i quozienti dell'algoritmo di Euclide applicato a 67 e 29, e danno
$$
\frac{67}{29} = 2 + \cfrac{1}{3 + \cfrac{1}{4 + \cfrac{1}{2}}} .
$$

::: figure fig:cfr-opening {fig=t1-cfr-opening width=0.95}
Un rettangolo di 67 per 29 tagliato in quadrati con il metodo goloso: 2 quadrati di lato 29, 3 di lato 9, 4 di lato 2 e 2 di lato 1. I numeri sono i quozienti parziali di $67/29 = [2; 3, 4, 2]$.
:::

Questo capitolo studia questi sviluppi. Per un numero razionale sono l'algoritmo di Euclide in una nuova forma. Per un numero irrazionale $x$ non si fermano mai, e le frazioni che producono sono le migliori approssimazioni di $x$: danno $22/7$ e $355/113$ per $\pi$, e gli anni bisestili del calendario. Lo sviluppo è periodico esattamente per le radici irrazionali di equazioni di secondo grado, come $\sqrt 2 = [1; 2, 2, 2, \dots]$. Il Capitolo 8 usa i periodi di $\sqrt d$ per risolvere l'equazione di Pell $x^2 - d y^2 = 1$.

## Obiettivi

Dopo questo capitolo potrai:

- sviluppare un numero razionale e una radice quadrata come frazione continua, usando solo conti tra interi;
- calcolare le convergenti $p_n/q_n$ con la loro ricorrenza, e usarle per risolvere $ax - by = 1$;
- stimare l'errore $|x - p_n/q_n|$, e decidere con il criterio di Legendre se una frazione è una convergente;
- trovare la migliore frazione con denominatore limitato, come per $\pi$ e per il calendario;
- dimostrare che gli sviluppi periodici sono esattamente gli sviluppi degli irrazionali quadratici.

## Prerequisiti

Da F1 ti servono [[euclidean-algorithm|l'algoritmo di Euclide]] (@alg:euclid), [[bezout-identity|l'identità di Bézout]], [[irrational-number|i numeri irrazionali]] (@def:pf-rational), [[fibonacci-number|i numeri di Fibonacci]] e il [[pigeonhole-principle|principio dei cassetti]] (@cor:card-pigeonhole). La @sec:cfr-infinite usa il limite di una successione come si studia a scuola, e la @sec:cfr-periodic usa il coniugato $a - b\sqrt d$ di $a + b \sqrt d$.
