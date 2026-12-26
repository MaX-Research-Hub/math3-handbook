---
title: La formula integrale di Cauchy e le sue conseguenze
source: content/N5-complex-analysis/04-integral-formula/index.md
source_hash: "e7d25829"
translator: agent
reviewed_by: ""
---

Sia $f$ olomorfa in un intorno del disco unitario chiuso e sia $z$ un punto interno alla circonferenza unitaria. Il teorema di Cauchy, applicato al quoziente $f(\zeta)/(\zeta - z)$, dà il valore $f(z)$ come integrale lungo la circonferenza. L'integrale è una media dei valori di $f$ sulla circonferenza con pesi $1/(\zeta - z)$, e la @fig:cif-opening mostra tali pesi. Al centro tutti i punti della circonferenza contano allo stesso modo. Vicino alla circonferenza i valori più vicini contano di più.

::: figure fig:cif-opening {fig=n5-cif-opening width=1}
(a) La circonferenza unitaria e tre punti $z = 0$, $0.5$ e $0.8$ al suo interno. (b) Per $\zeta = e^{it}$, la formula moltiplica $f(\zeta) \, d\zeta$ per $1/(\zeta - z)$, il cui modulo è indicato per i tre punti. Per $z = 0$ tutti i punti della circonferenza contano allo stesso modo. Quando $z$ si avvicina alla circonferenza, i valori di $f$ vicini a $z$ contano di più, fino a $1/(1 - z)$, mentre quelli sul lato opposto contano di meno.
:::

Questa sola formula trasforma la teoria. La variabile $z$ compare solo nel fattore $1/(\zeta - z)$, e tale fattore è una serie geometrica in $z$. Una funzione olomorfa quindi ha derivate di ogni ordine e una serie di Taylor su ogni disco del suo dominio. La stima dell'integrale dà maggiorazioni per tutte le derivate. Da ciò seguono il teorema di Liouville, una dimostrazione del teorema fondamentale dell'algebra, l'isolamento degli zeri, il teorema d'identità e il principio del modulo massimo. Il capitolo si conclude con la dimostrazione di Dixon del teorema di Cauchy per cicli e con un programma che calcola i coefficienti di Taylor a partire da valori su una circonferenza.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare integrali della forma $\oint f(\zeta) (\zeta - z)^{-n-1} \, d\zeta$ mediante la formula di Cauchy per $f$ e le sue derivate;
- dimostrare che una funzione olomorfa è analitica e determinare il raggio della sua serie di Taylor dalla distanza dal punto singolare più vicino;
- usare le stime di Cauchy per dimostrare il teorema di Liouville e la sua forma polinomiale, e dimostrare il teorema fondamentale dell'algebra;
- dimostrare che una funzione è olomorfa con il teorema di Morera, e che un limite localmente uniforme di funzioni olomorfe è olomorfo;
- determinare l'ordine di uno zero e usare il teorema d'identità per estendere identità dalla retta reale al piano;
- individuare il massimo e il minimo di $|f|$ su un insieme compatto con il principio del modulo massimo;
- enunciare e dimostrare il teorema e la formula di Cauchy per cicli con il ragionamento di Dixon;
- calcolare coefficienti di Taylor con la formula di Cauchy discreta, e scegliere il raggio e il numero di punti in base all'aliasing e all'errore di arrotondamento.

## Prerequisiti

Dal Capitolo 3 servono gli integrali lungo curve e la loro stima, il teorema di Cauchy su un disco con un punto eccezionale, il teorema di Goursat e l'indice di una curva (@thm:cint-estimate, @thm:cint-cauchy-disc, @thm:cint-goursat, @def:cint-index, @thm:cint-index-integer, @thm:cint-general). Dal Capitolo 2 servono le serie di potenze e le loro derivate (@thm:cps-holomorphic, @prop:cps-m-test). Dal Capitolo 1 servono le funzioni olomorfe e le equazioni di Cauchy-Riemann (@def:hol-holomorphic, @thm:hol-cauchy-riemann). Da N3 servono compattezza, connessione e convergenza uniforme (@thm:cpt-heine-borel, @def:mcon-connected, @thm:mcont-heine-cantor, @def:nsp-uniform-convergence, @thm:nsp-uniform-limit).
