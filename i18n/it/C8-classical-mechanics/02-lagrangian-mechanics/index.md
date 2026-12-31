---
title: Meccanica lagrangiana
source: content/C8-classical-mechanics/02-lagrangian-mechanics/index.md
source_hash: "de36b7fa"
translator: agent
reviewed_by: ""
---

Quali coordinate descrivono un pendolo? La pallina ha due coordinate nel suo piano, ma l'asta le lega insieme, e basta un angolo. Un pendolo doppio ha bisogno di due angoli. Un angolo non ha inizio né fine, quindi i due angoli sono un punto di un toro, e un moto è una curva su di esso, come nella @fig:lagm-opening. Questo capitolo sviluppa la meccanica su spazi di questo tipo.

::: figure fig:lagm-opening {fig=c8-lagm-opening width=0.8}
Lo spazio delle posizioni di un pendolo doppio è un toro. L'angolo $\theta_1$ dell'asta superiore percorre l'asse, e l'angolo $\theta_2$ dell'asta inferiore percorre il tubo. La curva è il moto che parte da fermo in $\theta_1 = 2.5$, $\theta_2 = 2$ (punto), per $0 \le t \le 12$. Le sue parti nascoste sono tratteggiate.
:::

Le equazioni di Newton contengono la forza ignota dell'asta. Il principio di d'Alembert la elimina: l'asta non compie lavoro sugli spostamenti che consente. Ciò che resta è un'equazione per ogni coordinata, e tutte derivano da un'unica funzione $L = T - U$ sul fibrato tangente. La forma di queste equazioni è la stessa in ogni carta. Così $L$ fornisce l'energia, le forze in un sistema rotante e la forza di un campo magnetico. Alla fine calcoliamo il pendolo doppio, e incontriamo un moto che nessun calcolatore può seguire a lungo.

## Obiettivi

Dopo questo capitolo potrai:

- trovare lo spazio delle configurazioni di un sistema con vincoli, e scegliere coordinate su di esso;
- dire quando un vincolo è ideale, e calcolare la sua forza con i moltiplicatori;
- scrivere le equazioni di Lagrange di un sistema a partire dalla sua energia cinetica e potenziale;
- spiegare perché le equazioni non dipendono dalla carta, e quando sono un campo vettoriale su $TQ$;
- usare la funzione energia, e dire quando è $T + U$;
- trovare le forze in un sistema rotante, e gli equilibri di una perlina su un anello rotante;
- scrivere la lagrangiana di una carica in un campo elettromagnetico;
- calcolare un moto, e verificarlo con l'energia e con il residuo delle equazioni.

## Prerequisiti

Da G4 servono [[regular-level-set|insiemi di livello regolari]] (@thm:sie-regular-level-set), il [[tangent-bundle|fibrato tangente]] con le sue carte naturali (@def:tgt-tangent-bundle, @eq:tgt-natural-chart), la regola della catena (@thm:tgt-chain-rule), le curve integrali (@thm:vff-integral-curves) e la [[riemannian-metric|metrica riemanniana]] (@def:tlie-riemannian-metric). Un esercizio usa il teorema di Frobenius (@thm:frb-frobenius). Da N2 servono i [[lagrange-multiplier|moltiplicatori di Lagrange]] (@thm:lagrange-several-constraints) e il [[curl|rotore]] (@def:curl). Da N4 servono le [[first-integral|primi integrali]] (@def:exu-first-integral), i sistemi conservativi (@thm:phpl-energy), il teorema di Ljapunov (@thm:lyap-stability) e il metodo di Runge-Kutta (@alg:foe-rk4). Dal Capitolo 1 di questo volume servono le equazioni di Newton, l'energia cinetica e potenziale, e il pendolo.
