---
title: Integrali lungo le curve e teorema di Cauchy
source: content/N5-complex-analysis/03-cauchy-theorem/index.md
source_hash: "835bd3ea"
translator: agent
reviewed_by: ""
---

Una funzione di variabile complessa può essere integrata lungo una curva nel piano. L'integrale di $1/z$ lungo una circonferenza centrata in $0$ è $2\pi i$, mentre l'integrale di $z^2$ lungo la stessa circonferenza è $0$. Il teorema di Cauchy spiega la differenza. L'integrale di una funzione olomorfa lungo una curva chiusa è $0$ quando la curva può ridursi a un punto all'interno della regione in cui la funzione è olomorfa, e $1/z$ non è definita in $0$. La @fig:cint-opening mostra una curva chiusa e tre punti. L'integrale di $1/(z - a)$ lungo la curva, diviso per $2\pi i$, conta quante volte la curva avvolge $a$, con un segno che dipende dal verso.

::: figure fig:cint-opening {fig=n5-cint-opening width=0.55}
La figura a otto $\gamma(t) = \frac32 \sin t + \frac{i}{2} \sin 2t$, $0 \le t \le 2\pi$, e tre punti. Avvolge una volta $a_1 = -0.75$ in senso antiorario, una volta $a_2 = 0.75$ in senso orario, e non avvolge $a_3 = 1 + i$. I numeri $\frac{1}{2\pi i} \oint_\gamma \frac{dz}{z - a_k}$ sono $1$, $-1$ e $0$, gli indici della curva rispetto ai tre punti.
:::

Il capitolo costruisce la teoria nell'ordine delle dimostrazioni. Vengono prima le curve e l'integrale lungo di esse, che è una coppia di integrali di linea di N2, Capitolo 12. Una funzione che ammette primitiva ha integrale $0$ lungo ogni curva chiusa. Il teorema di Goursat mostra che una funzione olomorfa ha integrale $0$ lungo il bordo di ogni triangolo. Dai triangoli si passa ai dischi e alle regioni stellate, dove ogni funzione olomorfa ammette primitiva. Questa è la prima forma del teorema di Cauchy.

Due nozioni misurano poi come una curva è contenuta in una regione. L'indice di una curva chiusa rispetto a un punto è il numero di avvolgimento di N2, Capitolo 12, scritto come integrale lungo una curva. Un'omotopia deforma una curva chiusa in un'altra all'interno della regione. Curve omotope danno integrali uguali e, su una regione semplicemente connessa, ogni funzione olomorfa ammette primitiva e, se non ha zeri, un logaritmo. L'ultima sezione espone la forma generale del teorema di Cauchy per somme di curve chiuse, che il Capitolo 4 dimostra.

Due programmi accompagnano il capitolo. Uno calcola integrali su circonferenze mediante il metodo dei trapezi, e l'altro calcola l'indice di un poligono rispetto a un punto.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare integrali lungo curve dalla definizione o da una primitiva, e stimarli con la stima con la lunghezza;
- dimostrare il teorema di Goursat per i triangoli mediante suddivisione, e il teorema di Cauchy per dischi e regioni stellate;
- calcolare l'indice di una curva chiusa rispetto a un punto, e usare l'omotopia per deformare le curve di integrazione;
- trovare primitive, logaritmi e radici quadrate di funzioni olomorfe su regioni semplicemente connesse;
- calcolare integrali su circonferenze con il metodo dei trapezi, e stimarne l'errore.

## Prerequisiti

Da N2 servono le curve lisce a tratti e gli integrali di linea (@def:piecewise-smooth-curve, @def:line-integral-vector, @thm:line-integral-reparametrization), il teorema del gradiente e gli insiemi stellati (@thm:gradient-theorem, @def:star-shaped), il numero di avvolgimento (@def:winding-number, @thm:winding-integer) e il teorema di Green (@thm:green-general). Da N3 servono il teorema dell'intersezione di Cantor (@thm:cmpl-cantor-intersection), gli insiemi compatti e la continuità uniforme (@thm:mcont-extreme-value, @thm:mcont-heine-cantor), il lemma del numero di Lebesgue (@thm:cpt-lebesgue-number) e le componenti di un insieme aperto (@thm:mcon-components). Dal Capitolo 1 servono la [[complex-derivative|derivata complessa]], la [[holomorphic-function|funzione olomorfa]] e le [[cauchy-riemann-equations|equazioni di Cauchy-Riemann]] (@def:hol-holomorphic, @thm:hol-cauchy-riemann). Dal Capitolo 2 servono le serie di potenze e l'esponenziale complesso (@thm:cps-holomorphic, @thm:cps-exp-periodic), e i logaritmi (@def:cps-branch-log).
