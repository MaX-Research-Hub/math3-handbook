---
title: Riepilogo
source: content/C1-numerical-analysis/03-interpolation/summary.md
source_hash: "d6ffcc14"
translator: agent
reviewed_by: ""
---

- Per nodi distinti esiste un unico interpolante in $\mathcal{P}_n$; il determinante di Vandermonde è $\prod_{i < j} (x_j - x_i)$ (@def:itp-vandermonde, @prop:itp-vandermonde-det), ma la base monomiale è mal condizionata (@fig:itp-vandermonde).
- La formula baricentrica valuta l'interpolante con $O(n)$ operazioni a partire dai pesi $w_j = 1/\ell'(x_j)$ (@def:itp-node-polynomial, @prop:itp-barycentric). I pesi equispaziati sono $(-1)^{j} \binom{n}{j}$, i pesi di Chebyshev sono $(-1)^{j} \delta_j$ (@prop:itp-weights-equispaced, @prop:itp-weights-chebyshev).
- Le differenze divise sono simmetriche e soddisfano una ricorrenza (@prop:itp-divided-symmetric); danno la forma di Newton (@prop:itp-newton), e $f[x_0, \dots, x_n] = f^{(n)}(\xi)/n!$ (@thm:itp-divided-mean).
- L'errore è $f^{(n + 1)}(\xi) \ell(x)/(n + 1)!$ (@thm:itp-error). Per nodi equispaziati $\lvert \ell \rvert$ è circa $2^{n}$ volte più grande vicino agli estremi che al centro.
- L'errore dell'interpolazione è al più $1 + \Lambda_n$ volte quello della migliore approssimazione (@thm:itp-lebesgue). $\Lambda_n$ cresce come $2^{n}$ per punti equispaziati, il che spiega il fenomeno di Runge, e come $\log n$ per punti di Chebyshev (@prop:itp-chebyshev-log).
- L'interpolazione di Hermite di valori e pendenze ha una soluzione in $\mathcal{P}_{2n + 1}$ e l'errore $f^{(2n + 2)}(\xi) \ell(x)^2/(2n + 2)!$ (@thm:itp-hermite).
- Una spline cubica naturale deriva da un sistema tridiagonale a dominanza diagonale (@prop:itp-spline-system) e ha il minimo $\int s''^2$ tra le funzioni interpolanti (@thm:itp-holladay); la spline vincolata ha errore $\frac{5}{384} h^4 \lVert f^{(4)} \rVert_\infty$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\ell(x)$ | il polinomio nodale $(x - x_0)(x - x_1) \cdots (x - x_n)$ dei punti di interpolazione | @sec:itp-barycentric |
| $f[x_0, \dots, x_k]$ | la differenza divisa di $f$ nei nodi $x_0, \dots, x_k$ | @sec:itp-newton |
| $\Lambda_n$ | la costante di Lebesgue di $n + 1$ punti di interpolazione | @sec:itp-runge |
