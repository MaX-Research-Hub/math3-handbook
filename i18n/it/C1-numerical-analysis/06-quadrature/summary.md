---
title: Riepilogo
source: content/C1-numerical-analysis/06-quadrature/summary.md
source_hash: "32079464"
translator: agent
reviewed_by: ""
---

- La differenza in avanti ha errore $O(h)$ e quella centrale $O(h^{2})$ (@prop:qdr-central-error). L'arrotondamento aggiunge un errore dell'ordine di $\varepsilon/h$, quindi il passo ottimale è circa $u^{1/3}$ per la differenza centrale, il che dà circa 10 cifre significative (@prop:qdr-best-step). Il passo complesso non sottrae nulla e fornisce la precisione piena (@def:qdr-complex-step).
- Una regola $Q_n(f) = \sum_j w_j f(x_j)$ ha grado di esattezza $d$ se è esatta per tutti i polinomi di grado al più $d$ (@def:qdr-degree-exactness). Con $n$ nodi fissati, la regola interpolatoria ha grado almeno $n - 1$ e pesi $\int \omega \ell_j$ (@prop:qdr-interpolatory).
- Le formule chiuse di Newton-Cotes usano nodi equispaziati (@def:qdr-newton-cotes). Da $n = 8$ alcuni pesi sono negativi, quindi le regole di ordine elevato amplificano gli errori e possono divergere.
- Il nucleo di Peano $K(t)$ esprime l'errore di una regola di grado $m$ come $\int K f^{(m + 1)}$ (@thm:qdr-peano). Se $K$ non cambia segno, l'errore è $E(x^{m + 1}) f^{(m + 1)}(\xi)/(m + 1)!$, il che fornisce le costanti esatte delle regole del trapezoide e di Simpson.
- La formula di Eulero-Maclaurin sviluppa l'errore della regola composta dei trapezi in potenze pari di $h$, con i numeri di Bernoulli come coefficienti e le derivate agli estremi (@thm:qdr-euler-maclaurin). Spiega il metodo di Romberg e la rapida convergenza per funzioni periodiche su un periodo completo.
- La regola di Gauss con $n$ nodi negli zeri del polinomio ortogonale è esatta fino al grado $2n - 1$ (@thm:qdr-gauss-exact), che è il massimo possibile. I suoi pesi sono positivi (@prop:qdr-gauss-weights-positive), il suo errore è $f^{(2n)}(\xi)/(2n)! \int \omega \ell^{2}$, dove $\ell$ è il polinomio nodale monico (@thm:qdr-gauss-error), e converge per ogni $f$ continua (@thm:qdr-gauss-convergence). I nodi e i pesi sono gli autovalori e le componenti dell'autovettore della matrice di Jacobi (@prop:qdr-golub-welsch).
- La quadratura di Clenshaw-Curtis integra l'interpolante di Chebyshev con una sola FFT (@def:qdr-clenshaw-curtis). I suoi pesi sono positivi (@prop:qdr-clenshaw-curtis-weights) ed è quasi precisa quanto la regola di Gauss per la maggior parte delle funzioni.
- La quadratura adattiva stima l'errore su ciascun sottointervallo mediante due regole e suddivide solo dove la stima è troppo grande (@def:qdr-adaptive, @alg:qdr-adaptive-simpson). La stima può essere errata e nessuna regola che usa un numero finito di valori è al riparo da un picco stretto. In $d$ dimensioni le regole prodotto richiedono $m^{d}$ valori.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $Q_{n}(f)$ | una regola di quadratura con $n$ valori di $f$ | @sec:qdr-interpolatory |
| $K(t)$ | il nucleo di Peano dell'errore di una regola | @sec:qdr-peano |
| $B_{k}$ | il numero di Bernoulli $B_k(0)$ | @sec:qdr-euler-maclaurin |
| $B_{k}(x)$ | il polinomio di Bernoulli di grado $k$ | @sec:qdr-euler-maclaurin |
