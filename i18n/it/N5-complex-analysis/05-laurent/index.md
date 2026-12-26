---
title: Serie di Laurent e singolarità isolate
source: content/N5-complex-analysis/05-laurent/index.md
source_hash: "db707a40"
translator: agent
reviewed_by: ""
---

La funzione $f(z) = 1/(z(z - 1))$ è olomorfa sul piano privato dei due punti $0$ e $1$. Nessuna serie di potenze centrata in $0$ può rappresentarla, poiché non è limitata in un intorno di $0$. Una serie con potenze negative può invece farlo. Per $0 < |z| < 1$ si ha $f(z) = -z^{-1} - 1 - z - z^2 - \cdots$, e per $|z| > 1$ si ha $f(z) = z^{-2} + z^{-3} + \cdots$. Ogni serie converge su una corona circolare centrata in $0$, che termina in un punto dove $f$ non è definita. La @fig:laur-opening mostra le corone circolari.

::: figure fig:laur-opening {fig=n5-laur-opening width=0.9}
Tre corone circolari in cui $f(z) = 1/(z(z - 1))$ è somma di potenze di $z - c$. (a) Con centro in $c = 0$: il disco privato del centro $0 < |z| < 1$ e l'esterno $|z| > 1$ della circonferenza unitaria, che passa per il punto $1$. (b) Con centro in $c = 1$: il disco privato del centro $0 < |z - 1| < 1$. Ogni corona circolare termina nei punti $0$ e $1$, dove $f$ non è definita.
:::

Una serie di questo tipo è una serie di Laurent. La prima sezione mostra che ogni funzione olomorfa su una corona circolare è la somma di una serie di Laurent, con coefficienti dati da integrali su circonferenze. La seconda sezione calcola serie di Laurent a partire da serie di potenze note. Determina così i numeri di Bernoulli come coefficienti di $z/(e^z - 1)$.

Un punto in cui una funzione non è definita, attorno al quale però è olomorfa su un piccolo disco privato del centro, è una singolarità isolata. La serie di Laurent sul disco privato del centro classifica questi punti in tre tipi. In una singolarità eliminabile la funzione si estende a una funzione olomorfa. In un polo tende a $\infty$ come una potenza di $1/(z - a)$. In una singolarità essenziale i suoi valori si avvicinano a ogni numero complesso. Il punto $\infty$ rientra nello stesso schema. Di conseguenza, una funzione meromorfa sull'intera sfera di Riemann è una funzione razionale, e la dimostrazione ne fornisce la decomposizione in fratti semplici.

## Obiettivi

Dopo questo capitolo potrai:

- determinare la serie di Laurent di una funzione su ciascuna corona circolare in cui è olomorfa, e determinarne i coefficienti come integrali;
- stabilire se una singolarità isolata è eliminabile, un polo o essenziale, e determinare l'ordine di un polo;
- usare i teoremi di Riemann e di Casorati-Weierstrass per determinare il comportamento di una funzione vicino a una singolarità;
- determinare la singolarità di una funzione in $\infty$, e scrivere una funzione razionale come polinomio più le sue parti principali;
- calcolare i coefficienti di Laurent da valori su una circonferenza con il metodo dei trapezi.

## Prerequisiti

Da N1 servono le serie geometriche e la decomposizione in fratti semplici (@thm:partial-fractions). Dal Capitolo 2 servono le serie di potenze e i loro dischi di convergenza (@thm:cps-cauchy-hadamard, @thm:cps-holomorphic), l'esponenziale e il seno (@thm:cps-exp-periodic). Dal Capitolo 3 servono gli integrali su circonferenze (@prop:cint-circle-powers), la stima con la lunghezza (@thm:cint-estimate) e il limite degli integrali di un limite uniforme (@prop:cint-uniform-limit). Dal Capitolo 4 serve la [[cauchy-integral-formula|formula integrale di Cauchy]] su una corona circolare (@eq:cif-annulus), la serie di Taylor di una funzione olomorfa (@thm:cif-analytic), l'[[order-of-zero|ordine di uno zero]] (@def:cif-order-of-zero, @prop:cif-factor) e il [[liouville-theorem|teorema di Liouville]] (@thm:cif-liouville).
