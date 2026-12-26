---
title: Estremi
source: content/N2-multivariable-calculus/07-extrema/index.md
source_hash: "fc8f9d0a"
translator: agent
reviewed_by: ""
---

Dove una funzione di più variabili assume il suo valore massimo e il suo valore minimo? In una variabile si cercano i punti dove $f' = 0$, e il segno di $f''$ distingue un minimo da un massimo. In più variabili il gradiente prende il posto di $f'$, e la matrice hessiana del Capitolo 6 prende il posto di $f''$. La novità è il punto di sella: un punto dove il terreno è piatto, ma dove la funzione cresce in alcune direzioni e decresce in altre. La @fig:ext-critical-points mostra un minimo, un massimo e due punti di sella su un'unica superficie.

::: figure fig:ext-critical-points {fig=n2-critical-points width=0.95}
La funzione $x^3 - 3x + y^3 - 3y$ su $[-2, 2]^2$. (a) Il grafico, con l'altezza ridotta del fattore $1/4$, con i quattro punti critici. (b) Le curve di livello. Intorno al minimo $(1, 1)$ e al massimo $(-1, -1)$ sono curve chiuse attorno al punto. Per gli altri due punti critici passa la curva di livello $f = 0$, che lì incrocia se stessa.
:::

Il capitolo prima individua i candidati: in un estremo interno il gradiente è nullo. La forma quadratica della matrice hessiana, la cui definibilità è un argomento di A1, poi nella maggior parte dei casi decide tra minimo, massimo e punto di sella, e trattiamo a mano i casi degeneri. Su un insieme compatto troviamo il valore massimo e il valore minimo tra i punti critici e sul bordo. Due applicazioni concludono il capitolo: i minimi quadrati, dove l'analisi restituisce le equazioni normali, e le funzioni convesse, che la discesa del gradiente minimizza passo dopo passo.

## Obiettivi

Dopo questo capitolo sai:

- trovare i punti critici di una funzione di più variabili;
- stabilire se una matrice simmetrica è definita positiva, definita negativa, indefinita o semidefinita;
- classificare i punti critici con il criterio della derivata seconda e con il criterio del determinante in due variabili;
- riconoscere i punti di sella e i punti critici degeneri, e studiare a mano quelli degeneri;
- trovare il massimo e il minimo globale di una funzione continua su un insieme compatto;
- ricavare dall'analisi le equazioni normali dei minimi quadrati;
- riconoscere le funzioni convesse e minimizzarle con la discesa del gradiente.

## Prerequisiti

Dal Capitolo 2 ti servono gli insiemi compatti e il teorema di Weierstrass (@def:compact-rn, @thm:extreme-value-rn) e gli insiemi convessi (@sec:top-connected). Dal Capitolo 4 ti servono il gradiente e la sua direzione di massimo incremento (@def:gradient, @thm:gradient-steepest). Dal Capitolo 6 ti servono la matrice hessiana e la formula di Taylor del secondo ordine (@def:hessian, @thm:taylor-second-order-rn). Da N1 ti servono gli estremi locali e la regola di Fermat (@def:local-maximum, @thm:fermat-extremum), il criterio della derivata seconda (@thm:second-derivative-test) e le funzioni convesse (@def:convex-function). Da A1 ti servono le matrici definite positive (@def:positive-definite, @thm:positive-definite-tests) e le equazioni normali (@thm:normal-equations).
