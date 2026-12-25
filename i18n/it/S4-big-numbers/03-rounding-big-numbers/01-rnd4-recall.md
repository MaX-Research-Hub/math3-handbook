---
title: La decina più vicina e il centinaio più vicino
source: content/S4-big-numbers/03-rounding-big-numbers/01-rnd4-recall.md
source_hash: "64c998ef"
translator: agent
reviewed_by: ""
---

In S2, Capitolo 7, hai imparato ad [[round|arrotondare]] un numero alla decina più vicina e al centinaio più vicino. Qui lo facciamo di nuovo con i numeri a quattro cifre.

## Arrotonda 4372

Guarda 4372 sulle due linee dei numeri della @fig:s4-rnd4-recall.

::: figure fig:s4-rnd4-recall {fig=s4-rnd4-recall width=1}
(a) 4372 è tra 4370 e 4380. Dista 2 da 4370 e 8 da 4380. (b) 4372 è tra 4300 e 4400. Dista 72 da 4300 e 28 da 4400. Le linee tratteggiate indicano i punti medi.
:::

Per arrotondare alla decina più vicina, trova le due decine tra cui si trova 4372: 4370 e 4380. 4372 dista 2 da 4370 e 8 da 4380, come nella figura (a). Quindi 4370 è la decina più vicina, e 4372 arrotondato dà 4370.

Per arrotondare al centinaio più vicino, trova le due centinaia tra cui si trova 4372: 4300 e 4400. 4372 dista 72 da 4300 e 28 da 4400, come nella figura (b). Quindi 4400 è il centinaio più vicino. Al cento più vicino, 4372 arrotondato dà 4400. Puoi vederlo anche dal punto medio: il punto medio tra 4300 e 4400 è 4350, e 72 è più di 50, quindi 4372 è oltre il punto medio.

## Il punto medio si arrotonda per eccesso

E 4350? È esattamente nel mezzo, dista 50 da 4300 e 50 da 4400. Le due centinaia sono ugualmente vicine. Come in S2, ci mettiamo d'accordo su una regola: un numero che sta nel punto medio si arrotonda per eccesso. Quindi 4350 arrotondato dà 4400. Allo stesso modo, 4375 arrotondato alla decina più vicina dà 4380.

::: example ex:rnd4-four-digits (Arrotonda alcuni numeri)
Arrotonda 6819 e 2350 alla decina più vicina e al centinaio più vicino.

*Risposta.* 6819 è tra 6810 e 6820. Dista 9 da 6810 e 1 da 6820, quindi alla decina più vicina dà 6820. È tra 6800 e 6900, e dista solo 19 da 6800, quindi al centinaio più vicino dà 6800. 2350 è già una decina, quindi alla decina più vicina resta 2350. È il punto medio tra 2300 e 2400, quindi al centinaio più vicino si arrotonda per eccesso a 2400.
:::

::: pitfall pit:rnd4-cut-off (Arrotondare non significa tagliare)
Ben arrotonda 4372 al centinaio più vicino. Tiene 43 e scrive 4300. Ma 4372 dista 72 da 4300 e solo 28 da 4400. Arrotondare non significa tagliare le cifre. Significa trovare quale delle due centinaia è più vicina.
:::

::: check chk:rnd4-recall
1. Arrotonda 3846 alla decina più vicina e al centinaio più vicino.
2. Arrotonda 7250 al centinaio più vicino.
3. Tra quali due centinaia si trova 1608? Quale delle due è più vicina?
:::
