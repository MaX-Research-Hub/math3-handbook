---
title: "Soluzioni in serie, punti singolari regolari ed equazione di Bessel"
source: content/N4-ordinary-differential-equations/06-series-solutions/index.md
source_hash: "93cc3437"
translator: agent
reviewed_by: ""
---

Percuoti un tamburo e una corda: suonano in modo diverso anche alla stessa altezza. La corda ha armonici a due, tre e quattro volte la sua frequenza fondamentale. Il tamburo ha armonici a $1.593$, $2.136$ e $2.295$ volte la sua frequenza fondamentale, e questi numeri sono rapporti tra zeri delle funzioni della @fig:frob-opening. Sono le funzioni di Bessel, soluzioni di un'equazione a coefficienti variabili che nessuna funzione elementare risolve.

::: figure fig:frob-opening {fig=n4-frob-opening width=1.0}
Tre modi di un tamburo circolare, visti dall'alto: il modo fondamentale $J_0(j_{0,1} r)$ (a sinistra), il modo $J_1(j_{1,1} r) \cos\theta$ (al centro) e il modo $J_0(j_{0,2} r)$ (a destra), sul disco unità. Le due tinte indicano dove la membrana si trova sopra e sotto la posizione di riposo in un dato istante, e le linee sono le linee nodali, dove resta ferma. La circonferenza nodale interna del modo di destra ha raggio $j_{0,1}/j_{0,2} = 0.4357$.
:::

In questo capitolo risolviamo equazioni lineari del secondo ordine mediante serie di potenze. In un punto ordinario i coefficienti sono analitici, e le soluzioni sono serie di potenze i cui coefficienti si ottengono con una relazione di ricorrenza. Le equazioni di Legendre, Hermite e Airy sono di questo tipo, e le prime due hanno soluzioni polinomiali per valori speciali di un parametro.

In un punto singolare regolare l'equazione è vicina a un'equazione di Eulero-Cauchy, e le soluzioni sono una potenza $t^r$ moltiplicata per una serie, dove $r$ è una radice dell'equazione indiciale. Questo è il metodo di Frobenius. Quando le due radici differiscono per un intero, la seconda soluzione può richiedere un logaritmo. L'equazione di Bessel è l'esempio principale: le sue soluzioni $J_\nu$ si ottengono con il metodo insieme alla funzione gamma, e le sue seconde soluzioni $Y_n$ per ordine intero contengono un logaritmo. L'ultima sezione conta gli zeri di $J_\nu$ mediante il teorema di confronto di Sturm, stabilisce l'ordine di grandezza di $J_\nu$ per $x$ grande e determina i toni del tamburo.

## Obiettivi

Dopo questo capitolo saprai:

- trovare la relazione di ricorrenza per la soluzione in serie di potenze in un punto ordinario, e dimostrare che la serie converge dove convergono i coefficienti;
- risolvere le equazioni di Legendre, Hermite e Airy mediante serie, e dedurre la formula di Rodrigues e l'ortogonalità dei polinomi di Legendre;
- classificare i punti singolari come regolari o irregolari, e trovare l'equazione indiciale e gli esponenti;
- dimostrare il teorema di Frobenius e determinare la forma della seconda soluzione quando gli esponenti differiscono per un intero;
- dedurre le serie delle funzioni di Bessel, le loro relazioni di ricorrenza e $J_{1/2}$, e calcolare $J_n$ mediante la ricorrenza discendente;
- dimostrare che $J_\nu$ ha infiniti zeri che si alternano con quelli di $J_{\nu+1}$, e calcolare i toni di un tamburo.

## Prerequisiti

Da N1 servono le serie di potenze e il loro raggio di convergenza, la serie binomiale e la funzione gamma, con $\Gamma(s + 1) = s\Gamma(s)$ e $\Gamma(\frac12) = \sqrt{\pi}$. Da A2 servono i prodotti scalari e le basi ortogonali. Il Capitolo 3 ha dato il teorema di unicità (@thm:exu-picard-lindelof), e il Capitolo 5 ha dato il wronskiano, la riduzione d'ordine e l'equazione di Eulero-Cauchy (@prop:lvar-reduction, @prop:lvar-euler-cauchy), insieme alla forma normale dell'@exr:lvar-normal-form.
