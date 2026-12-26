---
title: Riepilogo
source: content/A2-advanced-linear-algebra/13-matrix-analysis/summary.md
source_hash: "6deb7c7d"
translator: agent
reviewed_by: ""
---

- Una norma su $F^n$ fornisce la norma operatore $\lVert A \rVert = \max_{\lVert x \rVert = 1} \lVert Ax \rVert$ (@def:man-operator-norm), che è submoltiplicativa (@prop:man-operator-norm-rules). La norma 1 e la norma del massimo sono rispettivamente la massima somma di colonna e la massima somma di riga, e la norma 2 è $\sigma_1$ (@prop:man-norm-formulas).
- Il raggio spettrale $\rho(A)$ è il massimo modulo di un autovalore (@def:man-spectral-radius). Non supera nessuna norma operatore (@prop:man-rho-norm), ed esiste una norma che lo approssima entro $\varepsilon$ (@lem:man-norm-near-rho).
- La formula di Gelfand $\rho(A) = \lim \lVert A^k \rVert^{1/k}$ (@thm:man-gelfand) mostra che $A^k \to 0$ se e solo se $\rho(A) < 1$. Allora $I - A$ è invertibile con la serie di Neumann come inversa (@prop:man-neumann).
- Se $\kappa(A) \lVert E \rVert / \lVert A \rVert < 1$, una variazione dei dati nelle quantità relative $\lVert E \rVert / \lVert A \rVert$ e $\lVert e \rVert / \lVert b \rVert$ altera la soluzione di al massimo circa $\kappa(A)$ volte la loro somma (@thm:man-perturbation).
- Un vettore $y$ calcolato risolve esattamente un sistema con una perturbazione di $A$ di grandezza $\lVert r \rVert_2 / \lVert y \rVert_2$ (@prop:man-backward-error), e l'errore è al massimo $\kappa(A) \lVert r \rVert / \lVert b \rVert$ in termini relativi (@eq:man-residual-bound).
- Gli autovalori stanno nell'unione dei dischi di Gershgorin, e un gruppo di $k$ dischi separati dagli altri contiene $k$ di essi (@thm:man-gershgorin). Una matrice a diagonale strettamente dominante è invertibile (@cor:man-diagonally-dominant).
- Per $A = V \Lambda V^{-1}$, gli autovalori di $A + E$ si trovano entro $\kappa(V) \lVert E \rVert$ da quelli di $A$ (@prop:man-bauer-fike). Una matrice normale ha $\kappa_2(V) = 1$.
- Per una matrice hermitiana, $\lambda_k$ è un max-min del quoziente di Rayleigh (@thm:man-courant-fischer). Perciò ogni autovalore si sposta di al massimo $\lVert E \rVert_2$ (@cor:man-weyl), e gli autovalori di una sottomatrice principale si interlacciano con quelli di $A$ (@cor:man-interlacing).
- Una matrice irriducibile a elementi non negativi ha un autovalore semplice $r = \rho(A) > 0$, la radice di Perron, con un autovettore positivo, e per una matrice primitiva ogni altro autovalore ha modulo minore (@thm:man-perron-frobenius). Le maggiorazioni di Collatz e Wielandt collocano $r$ tra la minima e la massima somma di riga (@cor:man-collatz-wielandt).
- Una catena di Markov primitiva tende al suo stato stazionario come $\gamma^k$, dove $\gamma$ è il secondo modulo più grande tra gli autovalori (@thm:man-markov-rate).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\lVert x \rVert_{p}$ | una norma di un vettore di $F^n$ oppure la norma operatore di una matrice indicata dall'indice $1$, $2$ o $\infty$ | @sec:man-norms |
| $\rho(A)$ | il raggio spettrale di una matrice quadrata, il massimo modulo dei suoi autovalori | @sec:man-spectral-radius |
