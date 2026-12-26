---
title: Derivate di ordine superiore e formula di Taylor
source: content/N2-multivariable-calculus/06-higher-derivatives/index.md
source_hash: "f85cd463"
translator: agent
reviewed_by: ""
---

In un punto il terreno è piatto: è il fondo di una valle, la cima di un colle o un valico di montagna? Il gradiente è nullo in tutti e tre i casi, quindi la derivata prima non riesce a distinguerli. In una variabile la derivata seconda stabilisce se si tratta di un minimo o di un massimo. In due variabili ci sono tre forme, mostrate nella @fig:hder-hessian-shapes, e la derivata seconda è una matrice: la matrice hessiana delle derivate parziali seconde.

::: figure fig:hder-hessian-shapes {fig=n2-hessian-shapes width=0.95}
Le tre forme di una funzione quadratica vicino a un punto critico. (a) Una coppa, $x^2 + y^2$, con matrice hessiana $\operatorname{diag}(2, 2)$. (b) Un cappello, $-x^2 - y^2$, con $\operatorname{diag}(-2, -2)$. (c) Una sella, $x^2 - y^2$, con $\operatorname{diag}(2, -2)$: cresce lungo l'asse $x$ e decresce lungo l'asse $y$.
:::

In questo capitolo studiamo le derivate parziali di ordine superiore. Il teorema di Schwarz mostra che l'ordine di due derivate parziali non conta quando sono continue, quindi la matrice hessiana è simmetrica, e un esempio di Peano mostra che la condizione è necessaria. La formula di Taylor di N1 si estende quindi a più variabili, per restrizione a un segmento: prima all'ordine due, con la matrice hessiana, e poi a ogni ordine, con i multi-indici. Il capitolo si conclude con il laplaciano, la traccia della matrice hessiana, e con le funzioni armoniche, i cui valori sono medie dei loro vicini.

## Obiettivi

Dopo questo capitolo sai:

- calcolare le derivate parziali seconde e la matrice hessiana, e sapere quando le derivate parziali miste coincidono;
- lavorare con le classi $C^k$ e $C^\infty$ di funzioni di più variabili;
- scrivere la formula di Taylor dell'ordine due con la matrice hessiana e stimarne l'errore;
- scrivere la formula di Taylor di ordine superiore con multi-indici;
- calcolare laplaciani, verificare se una funzione è armonica e approssimare il laplaciano su una griglia.

## Prerequisiti

Dal Capitolo 4 servono le derivate parziali e il gradiente (@def:partial-derivative, @def:gradient), la matrice jacobiana (@def:jacobian-matrix) e la classe $C^1$ (@def:class-c1-rn, @thm:c1-implies-differentiable). Dal Capitolo 5 servono la regola della catena lungo una curva (@eq:chain-along-curve) e il metodo del segmento della @sec:chain-mvt. Da N1 servono il teorema di Taylor con il resto di Lagrange (@thm:taylor-lagrange), le classi $C^k$ in una variabile (@def:class-ck) e il criterio della derivata seconda (@thm:second-derivative-test). Da A1 servono le forme quadratiche (@def:quadratic-form) e le matrici simmetriche (@def:symmetric-matrix).
