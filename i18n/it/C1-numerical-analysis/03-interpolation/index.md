---
title: Interpolazione polinomiale e fenomeno di Runge
source: content/C1-numerical-analysis/03-interpolation/index.md
source_hash: "9235a144"
translator: agent
reviewed_by: ""
---

Per $n + 1$ punti con ascisse distinte passa esattamente un polinomio di grado al più $n$. Se i punti giacciono sul grafico di una funzione liscia, ci si aspetta che questo polinomio si avvicini alla funzione al crescere di $n$. La @fig:itp-opening mostra che questa speranza può fallire del tutto, e che a decidere è la scelta dei punti.

::: figure fig:itp-opening {fig=c1-itp-opening width=0.95}
La funzione di Runge $f(x) = 1/(1 + 25 x^2)$ (in colore) e il suo polinomio interpolatore di grado 10 (in nero) su $[-1, 1]$. Nel primo riquadro: su 11 punti equispaziati il polinomio oscilla fino a $1.96$ vicino agli estremi, dove $f$ è inferiore a $0.06$. Nel secondo: su 11 punti di Chebyshev, che si addensano verso gli estremi, l'errore massimo è $0.13$.
:::

In questo capitolo si calcolano polinomi interpolatori in tre modi e si confrontano. La base monomiale porta a una matrice mal condizionata. La formula baricentrica e la forma di Newton richiedono $O(n)$ operazioni per ogni punto dopo un avvio di costo $O(n^2)$. Il capitolo dimostra poi la formula dell'errore, misura con la costante di Lebesgue quanto l'interpolazione può amplificare un errore e mostra perché i punti di Chebyshev sono sicuri. Si conclude con l'interpolazione di Hermite e le spline cubiche.

I programmi si trovano in `examples/C1/interp/` e ogni figura è disegnata da un programma in `figs/C1/` che ne verifica i numeri.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare che il problema di interpolazione ha un'unica soluzione e spiegare perché la matrice di Vandermonde è un cattivo modo di trovarla;
- valutare un polinomio interpolatore mediante la formula baricentrica e la forma di Newton, e aggiungere un punto ai dati;
- calcolare differenze divise e metterle in relazione con derivate;
- limitare l'errore di interpolazione con la derivata di ordine $n + 1$ e il polinomio nodale;
- spiegare il fenomeno di Runge con la costante di Lebesgue e scegliere punti che lo evitino;
- costruire un interpolante di Hermite e una spline cubica naturale o vincolata, ed enunciare la proprietà di curvatura minima della spline naturale.

## Prerequisiti

Da S17 servono il polinomio interpolatore e la sua esistenza (@def:rft-interpolating, @thm:rft-interpolation). Da A2 serve la [[lagrange-basis|base di Lagrange]] (@def:dual-lagrange-basis, @prop:dual-lagrange). Da N1 servono il teorema di Rolle (@thm:rolle), il teorema di Taylor (@thm:taylor-lagrange), la [[uniform-norm|norma uniforme]] (@def:uniform-norm) e il teorema di approssimazione di Weierstrass (@thm:weierstrass-approximation). Il Capitolo 1 dà il metodo di Horner (@def:flp-horner).
